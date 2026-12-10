# Code layout: how records are created and changed by events

What goes where when you write a request (a command) in a Deedwork application. Most examples come from the library
application in [Getting started](/getting-started); the draft → document record example is in section 7. The details are in the
[Reference](/reference).

## 1. Building blocks

| Building block | What | Example |
|---|---|---|
| Id type | The id of a record. One line; the framework's generator writes its members | `public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;` |
| Record | State stored in the database (an EF Core entity). Its key is an id type, its version is `long Version` | `Book { BookId, Title, Borrower, Version }` |
| Context | The EF context derived from `VersionedDbContext` | `LibraryDb` |
| Command | The user's request (input) | `record LendBook(BookId BookId, string Borrower) : ICommand;` |
| Rule | A named reason for rejection | `public static readonly Rule Available = new("Book is already on loan");` |
| Event | A fact that happened; **only events** change records. Its type says what it does to records | `record BookLent(BookId BookId, string Borrower) : IChanges<Book>` |
| Handler and decision | Takes the command, reads, applies the rules, emits the event(s) or rejects | `LendBookHandler` |
| Query | Reads records, changes nothing | `GetBook` |

## 2. How a record is created and changed

Records are not written directly; an event is emitted, the framework applies the event's effect, writes the event to the event log and saves
everything **in one transaction** (all or nothing).

- **A new record:** the `public X Create()` method of an `ICreates<X>` event returns the record. It takes no parameters. The framework adds it.
- **Changing an existing record:** the `public void Apply(X x, …)` method of an `IChanges<X>` (or `IChanges<X, Y>`, `IChanges<X, Y, Z>`) event.
  Its parameters are records or parts; the framework loads them by the ids in the event and passes them in. Two records of the same type are
  told apart by the parameter name: `Apply(Course from, Course to)` matches `FromCourseId` and `ToCourseId` in the event.
- An event carries at most one `ICreates` and at most one `IChanges`; `Apply` takes at most three records or parts. Both can be present
  (`Create` first, then `Apply`). An event that changes no record carries `IChangesNothing`: every concrete event declares its effect (DW074).
- A new root record comes only from `Create()` of `ICreates<T>`; `Apply` does not create a new root record.
- **The event carries the id of every record it creates or changes directly in one of its fields.** The framework tags the event with these
  ids; concurrent commands protect the record with that tag. If the id is not in the event, the framework rejects it. Ids in a list or in a
  nested object do not count, only the event's own fields.
- **An event does not carry a record's object** (DW075): an event field cannot be of a record or part type (or a list of them), because the
  event log would store the event as it is after the effects ran. Use a small data type for the event (`LineData` in section 7).
- **`Create` and `Apply` only map:** they fill fields with the values in the event. No calculation, loop, `++` or condition. A new value is
  calculated in the decision and the event carries it (`BookCount = library.BookCount + 1` in the decision; `Apply` writes
  `library.BookCount = BookCount`). A `Select` that maps the event's own list field by field is mapping. DW008 checks this (off by default;
  the application turns it on).
- An id that the event mentions but does not pass to `Apply` (for example the id of a newly created record or of a record only referred to)
  must exist **as soon as that event is applied**; otherwise the framework fails and nothing is written.

```csharp
[Label("Book added")]
public record BookAdded(BookId BookId, string Title) : ICreates<Book>
{
    public Book Create() => new() { BookId = BookId, Title = Title };
}

[Label("Book lent")]
public record BookLent(BookId BookId, string Borrower) : IChanges<Book>
{
    public void Apply(Book book) => book.Borrower = Borrower;
}
```

## 3. The decision

The handler reads and decides inside `pipeline.Execute(async db => …)`:

```csharp
public sealed class LendBookHandler(CommandPipeline<LibraryDb> pipeline) : ICommandHandler<LendBook>
{
    public Task<Outcome> Handle(LendBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        await db.Books.FindAsync([cmd.BookId], ct) is not { } book ? Decision.Reject(BookRules.Exists)
        : book.Borrower is not null ? Decision.Reject(BookRules.Available)
        : Decision.Emit(new BookLent(cmd.BookId, cmd.Borrower)), ct);
}
```

- The application generates new ids: `IIdProvider<BookId>` (`await ids.Next(db, ct)`). The database generates no values.
- `Decision.Emit(e1, e2, …)` can emit several events. A command emits at most the per-command event limit (default 10, changed with
  `Deedwork:MaxEventsPerCommand`); beyond it nothing is written.
- If a record that was read was changed by a command in between, the result on save is a conflict and nothing is written.

### Input checks at the gate, rules in the decision

These are two different things:

- **Static check:** a check that looks only at the input, written as an attribute on the command's field (`[Min]`, `[Max]`, `[MinLength]`,
  `[MaxLength]`, `[Pattern]`, `[Check]` …). It runs at the single gate, before the handler; if it fails the handler is not called and the
  result is `Outcome.Invalid` (field → message). It does not look at the database.
- **Named rule:** a decision that depends on the current state of the records (`Decision.Reject(BookRules.Available)`). It is written in the
  handler's decision; the result is `Outcome.Rejected` and carries the rule's code.

Anything that can be known from the input is a static check; a rule is written only for what can be known by reading the state.

### Create if missing, change if present

There is no single "create if missing" event: you write two events and the decision chooses which one to emit. In the draft invoice
(section 7) the first save is `DraftInvoiceOpened` (`ICreates<DraftInvoice>`), later ones are `DraftInvoiceSaved` (`IChanges<DraftInvoice>`);
the decision looks the draft up by its id and emits the first if it is missing, the second if it is there. The event log then tells "opened"
from "saved".

### Events from the input and `[Max(n)]`

Creating events in a loop over the command's input (`foreach`, `for`, `Select` …) gives a build warning (DW012): the input could exceed the
per-command event limit. A loop bounded by the command's `[Max(n)]` number (`for (var i = 0; i < cmd.Count; i++)` or `Enumerable.Range(0, cmd.Count)`,
with `[Max(5)]` on `Count`) is counted by its most iterations: if the total does not exceed the threshold there is no warning. A `foreach` over an
input list still warns; work whose count comes from stored data is done piece by piece with a follow-up work.

## 4. When a command creates or changes several records

There are two ways.

**Way 1: the decision emits several events.** Each event tells its own fact.

```csharp
return Decision.Emit(
    new InvoiceIssued(invoiceId, draftId, customer, lines),
    new CustomerNotified(customerId, invoiceId));
```

- Events are applied **in the order they are emitted**. An event can use a record created by an earlier event (refer to it or change it
  with `Apply`). If the order is reversed the framework fails with a message saying that the event that creates it comes later, and nothing
  is written.
- Saving happens once, at the end of the command. When creating related records in the same command, EF orders the inserts only by the
  relationship defined in the model; if the foreign key is defined only in the database the order is not guaranteed, so define the
  relationship in the EF model.

**Way 2: one event's `Create` also returns the linked records.** EF adds them all through the navigation.

```csharp
public record BookAdded(BookId BookId, BookEntryId BookEntryId, string Title) : ICreates<Book>
{
    public Book Create() => new() { BookId = BookId, Title = Title, Entry = new BookEntry { BookEntryId = BookEntryId } };
}
```

- The id of every linked root record must be a field of the event itself; otherwise the save is rejected. So records whose count comes from
  the input (a variable number) cannot be created this way.

**Which one when:** if each record is its own fact (the invoice was issued, the customer was notified) or the count comes from the input
(up to the limit), way 1; if a single fact brings a fixed number of linked records into being together, way 2.

## 5. A single-row record (counter, number sequence)

It uses a fixed id value; the event that changes it carries that id.

```csharp
public readonly partial record struct LibraryStatsId(Guid Value) : IId<LibraryStatsId, Guid>
{
    public static readonly LibraryStatsId Only = new(Guid.Parse("0192f3a1-0000-7000-8000-000000000001"));
}
```

Since every command changes the same row, one of two concurrent commands gets a conflict.

## 6. Part, member or independent record

A record can contain parts that have no id of their own (an address, lines): an owned type (`OwnsOne`, `OwnsMany`) or a complex type in EF.

- A part is marked `[Part]`. A type that carries an EF attribute (`[Owned]`, `[ComplexType]`) or `[PartKey]` does not need it; for a part
  that comes from another assembly and cannot take an attribute, put `[Parts(typeof(T))]` on the context class. An unmarked part stops
  startup.
- A part does not appear in the event's name; the event carries the owner's id; when a part changes, the owner's version increases. A part
  is a class so that `Apply` changes it (as a value type, `Apply` would get a copy).
- Lines are numbered parts: the rule calculates the line number and the event carries it. The application gives the value of a part's key
  written on the class; if you want the database to generate it, write `ValueGeneratedOnAdd()` on the key.

A record with its own id and table that belongs to an owner is a **member record**: it is marked `[MemberOf<TOwner>]`. A line with a life of
its own is a separate root record, with an event per line.

| | Part | Member record | Independent record |
|---|---|---|---|
| Marker | `[Part]` (not needed with an EF attribute or `[PartKey]`) | `[MemberOf<TOwner>]` | none |
| Id and table | No id; inside the owner or in a table tied to the owner | Its own id and table; holds the owner's id in a field | Its own id and table |
| What the event carries | The owner's id (for a list part, the line's key too) | Its own id and the id of every owner in the membership chain | Its own id |
| The owner's version | Increases when a part is added, changed or removed | Increases when a member is added, really changed or removed | Does not change |
| When | Data that is born and changes together, in small numbers | Belongs to the owner but is read on its own or is numerous | Has a life of its own |

- A member can have members, at most two levels. A member does not change owner: moving it is two events, one removes the member, one creates
  the new one.
- A decision that looks at members also loads the owner or writes `DependsOn(owner)`; otherwise the decision is not protected against a new
  member added in between.
- Commands that change members of the same owner at the same time make each other wait or conflict (on PostgreSQL, under real parallelism one
  of them conflicts).

## 7. Draft → document record

A document record (`[Document]`) is a record whose content does not change once created: an issued invoice. Only its fields marked
`[DocumentState]` (the state) change; writing to its content or parts in `Apply` is a build error (DW077). A correction is a new document
record.

A draft is an ordinary record; the user saves it as often as they like:

1. The first save is `DraftInvoiceOpened`: it creates the draft.
2. Later saves are `DraftInvoiceSaved`: they change the draft (the lines travel in the event as a small data type, `Apply` maps them with a `Select`).
3. Issuing is `InvoiceIssued`: the decision copies the draft's lines into the event; the event's `Create()` builds the invoice, its `Apply` marks the draft "issued".
4. Payment is `InvoicePaid`: it changes only the invoice's state field.

```csharp
public readonly partial record struct DraftInvoiceId(Guid Value) : IId<DraftInvoiceId, Guid>;
public readonly partial record struct InvoiceId(Guid Value) : IId<InvoiceId, Guid>;

public enum DraftStatus { Open, Issued }
public enum InvoiceStatus { Unpaid, Paid }

public sealed class DraftInvoice
{
    public DraftInvoiceId DraftInvoiceId { get; init; }
    public string Customer { get; set; } = "";
    public List<DraftLine> Lines { get; set; } = [];
    public DraftStatus Status { get; set; }
    public long Version { get; set; }
}

[Part]
public sealed class DraftLine
{
    public int No { get; set; }
    public string Product { get; set; } = "";
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

[Document]
public sealed class Invoice
{
    public InvoiceId InvoiceId { get; init; }
    public DraftInvoiceId DraftInvoiceId { get; set; }
    public string Customer { get; set; } = "";
    public List<InvoiceLine> Lines { get; set; } = [];
    [DocumentState] public InvoiceStatus Status { get; set; }
    public long Version { get; set; }
}

[Part]
public sealed class InvoiceLine
{
    public int No { get; set; }
    public string Product { get; set; } = "";
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

public sealed record LineData(int No, string Product, int Quantity, decimal Price);

public sealed record DraftInvoiceOpened(DraftInvoiceId DraftInvoiceId, string Customer, IReadOnlyList<LineData> Lines) : ICreates<DraftInvoice>
{
    public DraftInvoice Create() => new()
    {
        DraftInvoiceId = DraftInvoiceId,
        Customer = Customer,
        Lines = [.. Lines.Select(l => new DraftLine { No = l.No, Product = l.Product, Quantity = l.Quantity, Price = l.Price })],
    };
}

public sealed record DraftInvoiceSaved(DraftInvoiceId DraftInvoiceId, string Customer, IReadOnlyList<LineData> Lines) : IChanges<DraftInvoice>
{
    public void Apply(DraftInvoice draft)
    {
        draft.Customer = Customer;
        draft.Lines = [.. Lines.Select(l => new DraftLine { No = l.No, Product = l.Product, Quantity = l.Quantity, Price = l.Price })];
    }
}

public sealed record InvoiceIssued(InvoiceId InvoiceId, DraftInvoiceId DraftInvoiceId, string Customer, IReadOnlyList<LineData> Lines)
    : ICreates<Invoice>, IChanges<DraftInvoice>
{
    public Invoice Create() => new()
    {
        InvoiceId = InvoiceId,
        DraftInvoiceId = DraftInvoiceId,
        Customer = Customer,
        Lines = [.. Lines.Select(l => new InvoiceLine { No = l.No, Product = l.Product, Quantity = l.Quantity, Price = l.Price })],
    };

    public void Apply(DraftInvoice draft) => draft.Status = DraftStatus.Issued;
}

public sealed record InvoicePaid(InvoiceId InvoiceId) : IChanges<Invoice>
{
    public void Apply(Invoice invoice) => invoice.Status = InvoiceStatus.Paid;
}
```

No new member is added to an existing document record: a document record and its members are created in the same command, so the number of
members is bounded by the per-command event limit (`Deedwork:MaxEventsPerCommand`). In a document record with many lines, the lines are
parts (the number of parts is unbounded).

## 8. The two meanings of "Rule"

- **The `Rule` type** is a named reason for rejection: `public static readonly Rule Available = new("Book is already on loan");`. The
  screen, the API and the catalog know the rejection code from it.
- **A `<Request>Rule` class** (for example `RemoveFromCartRule`) is a habit that holds the reasons for rejection and a `Decide` method
  together; the framework does not look at the class's name. In new code the reasons for rejection live in a `…Rules` class (for example
  `BookRules`) and the decision lives elsewhere (in the handler or in a separate class).

## 9. Tests: scenarios

Behaviour is written as scenarios:

```csharp
s.Scenario("A book on the shelf is lent")
    .Given(librarian, new AddBook("Dune"))
    .When(librarian, new LendBook(dune, "Alice"))
    .Then(new BookLent(dune, "Alice"));
```

`Then` checks the expected events in order, `Rejected` checks the expected rule. New ids are known in advance with `s.New<BookId>(n)`.

Scenarios and rules are also written to two files that go into the repository; when the code changes they are updated and the difference is
reviewed and committed:

- **Scenario record file** (`deedwork-scenarios/<test project>.json`): `DEEDWORK_SCENARIOS_UPDATE=1 dotnet test --filter "FullyQualifiedName~RecordIsCurrent"`.
  If all scenarios pass, the file is rewritten.
- **Rules file** (`deedwork-rules.json`, in a project with `<DeedworkSummaryFiles>true</DeedworkSummaryFiles>`): `dotnet build -p:DeedworkSummaryUpdate=true`.
  If it is stale, the build gives DW070.

## 10. What the framework rejects (short list)

- Creating or changing a record whose id is not in the event.
- Writing to a record outside events.
- An event that does not declare its effect (DW074); a public method in the shape of an effect that does not implement the interface (DW071).
- More than one `ICreates` or more than one `IChanges` on an event (DW072); an `Apply` that takes more than three records or parts (DW071).
- A new root record in `Apply` (DW076); a record's object in an event (DW075); writing to a document record's content (DW077).
- Code other than mapping in `Create`/`Apply` (when DW008 is on).
- More events than the per-command event limit.
- Changing or referring to a record that does not exist with `Apply` (the decision should reject first).
