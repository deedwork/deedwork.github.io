# Deedwork diagnostics: title, example and documentation per code

One section per code of the [table](SKILL.md#table) and of [Other codes](SKILL.md#other-codes): the title the compiler shows, a one-line
example (wrong → right) where one line can show the rule, and the pages that document it. The site's rule pages
(`https://deedwork.github.io/rules/<CODE>`, the compiler's help link) are built from the two tables and this file.

## DW001

- Title: The record's key is not an id type
- Example: `public int Id { get; set; }` → `public BookId BookId { get; set; }` with `public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;`
- Docs: [The id type in one line (short form)](https://deedwork.github.io/reference#the-id-type-in-one-line-short-form), [Records are keyed by id](https://deedwork.github.io/reference#records-are-keyed-by-id-the-framework-enforces-this)

## DW002

- Title: The event does not carry the id of the record it changes or creates
- Example: `record BookLent(string Borrower) : IChanges<Book> { public void Apply(Book book) … }` → `record BookLent(BookId BookId, string Borrower) : IChanges<Book>`
- Docs: [Writing only from events](https://deedwork.github.io/reference#writing-only-from-events), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW003

- Title: The record's id in the event can be left empty
- Example: `record BookLent(BookId? BookId, string Borrower)` → `record BookLent(BookId BookId, string Borrower)`
- Docs: [Writing only from events](https://deedwork.github.io/reference#writing-only-from-events), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW004

- Title: Business code reads an [OutsideEvents] table
- Example: a handler's rule reads `db.ImportLog.CountAsync(ct)` (an `[OutsideEvents]` table) → keep the data in a record that events change and read that record
- Docs: [`[OutsideEvents]` tables are not a business concept](https://deedwork.github.io/reference#outsideevents-tables-are-not-a-business-concept)

## DW005

- Title: Untracked read in a rule without DependsOn
- Example: `var taken = await db.Loans.CountAsync(l => l.BookId == id, ct);` → `await db.DependsOn(id, ct);` first, in the same slice
- Docs: [Concurrency](https://deedwork.github.io/reference#concurrency), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW006

- Title: EF lookup in a form that is not intercepted
- Example: `db.Books.Find(id)` → `await db.Books.FindAsync([id], ct)`
- Docs: [A record that is not found, without developer work](https://deedwork.github.io/messaging#a-record-that-is-not-found-without-developer-work), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW007

- Title: Type was not written to the catalog
- Example: `private record AddBook(string Title) : ICommand<BookId>;` nested in a class → `public record AddBook(string Title) : ICommand<BookId>;`
- Docs: [Developer tools and the catalog](https://deedwork.github.io/reference#developer-tools-and-the-catalog), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW008

- Title: Apply/Create only maps
- Example: `public void Apply(Book book) => book.Fine = Days * 2;` → compute `Fine` in the rule, carry it in the event: `public void Apply(Book book) => book.Fine = Fine;`
- Docs: [Apply and Create only map](https://deedwork.github.io/reference#apply-and-create-only-map-the-calculation-and-the-decision-are-in-the-rule-and-the-event-carries-the-result)

## DW009

- Title: The event changes or creates a part of a record on its own
- Example: `record LineAdded(InvoiceId InvoiceId) : ICreates<InvoiceLine> { public InvoiceLine Create() … }` → the event changes the invoice and carries the part's key: `record LineAdded(InvoiceId InvoiceId, int LineNo) : IChanges<Invoice> { public void Apply(Invoice invoice) … }`
- Docs: [The parts of a record](https://deedwork.github.io/reference#the-parts-of-a-record-ddd-aggregate-an-invoice-and-its-lines)

## DW010

- Title: The id contract does not name its own type
- Example: `struct CopyId : IId<BookId, Guid>` → `struct CopyId : IId<CopyId, Guid>`
- Docs: [The id type in one line (short form)](https://deedwork.github.io/reference#the-id-type-in-one-line-short-form)

## DW011

- Title: The id type cannot be completed in the short form
- Example: `public partial struct BookId : IId<BookId, Guid>` → `public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;`
- Docs: [The id type in one line (short form)](https://deedwork.github.io/reference#the-id-type-in-one-line-short-form)

## DW012

- Title: Events coming from the input are limited per command
- Example: `foreach (var copy in input.Copies) events.Add(new CopyAdded(…));` (one event per input item, no upper bound) → a batch (`Decision.Batch`) with one command per item, or follow-up work when the size comes from stored data
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers), [When follow-up work is not needed](https://deedwork.github.io/best-practices#when-follow-up-work-is-not-needed)

## DW013

- Title: Cached result depends on a person-dependent service
- Example: a cached handler that takes `ICurrentUser` → `[Cached(VaryBy = typeof(VisibleOrganizationsScope))]` and the handler takes the key value
- Docs: [Path 1: the query says what it varies by](https://deedwork.github.io/caching#path-1-the-query-says-what-it-varies-by-varyby), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW014

- Title: Cached query in a rule
- Example: `var course = await app.Query(new GetCourse(id), ct);` inside a command's slice → `var course = await db.Courses.FindAsync([id], ct);`
- Docs: [When to use it and when not](https://deedwork.github.io/caching#when-to-use-it-and-when-not), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW015

- Title: Dependency of a cached query
- Example: a cached query that reads through raw SQL → `[Cached(DependsOn = [typeof(Course)])]`, or leave the query uncached
- Docs: [Marking a query: `[Cached]`](https://deedwork.github.io/caching#marking-a-query-cached), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW016

- Title: Type entering the cache is mutable
- Example: `record CourseRow { public List<string> Tags { get; set; } }` → `record CourseRow { public IReadOnlyList<string> Tags { get; init; } }`
- Docs: [Marking a query: `[Cached]`](https://deedwork.github.io/caching#marking-a-query-cached), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW017

- Title: Cache definition does not match
- Example: `VaryBy = typeof(Course)` (not a resolver) → `VaryBy = typeof(VisibleOrganizationsScope)` (a class implementing `ICacheVary`)
- Docs: [Path 2: shared result + per-person value](https://deedwork.github.io/caching#path-2-shared-result--per-person-value-personalizer), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW018

- Title: Sorting or filtering by a field that varies by person
- Example: `.OrderBy(c => c.Price)` where the personalizer writes `Price` → put the value in the key (`VaryBy`) or in a read model
- Docs: [The partitioning rule](https://deedwork.github.io/caching#the-partitioning-rule), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW019

- Title: Unnamed rejection
- Example: `Decision.Reject("Course is full")` → `public static readonly Rule HasSeat = new("Course is full");` and `Decision.Reject(HasSeat)`
- Docs: [Rules are named](https://deedwork.github.io/reference#rules-are-named), [What the book shows](https://deedwork.github.io/book#1-what-the-book-shows)

## DW020

- Title: The rule's code is ambiguous
- Example: `var rule = new Rule("Course is full");` inside a method → `static readonly Rule HasSeat = new("Course is full");`
- Docs: [Rules are named](https://deedwork.github.io/reference#rules-are-named)

## DW021

- Title: Static check definition is invalid
- Example: `[Min(1)] string Title` → `[Min(1)] int Capacity`; `[Pattern(@"^\d+$")]` → `[Pattern("[0-9]+")]`
- Docs: [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build), [Correction](https://deedwork.github.io/ui-standard#correction-trim-digits)

## DW022

- Title: OnConfiguring base is not called
- Example: `protected override void OnConfiguring(DbContextOptionsBuilder b) { … }` → call `base.OnConfiguring(b);` in it
- Docs: [Writing only from events](https://deedwork.github.io/reference#writing-only-from-events), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW023

- Title: Sort key type is not supported
- Example: `Listing.Of(…).OrderBy(b => b.Price)` with a `decimal` key → sort by a stored, supported key (`string`, `int`, `long`, `DateTime` or a comparable id)
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW024

- Title: Stored type name is too long
- Example: a follow-up work type whose full name has more than 200 characters → `[StoredName("library.remind")]`
- Docs: [Retry when an event arrives](https://deedwork.github.io/messaging#retry-when-an-event-arrives), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW025

- Title: Same rule code twice
- Example: `Lending.Available` and `Reserving.Available` both rejecting `LendBook` → rename one field or give it `Code: "reserve-available"`
- Docs: [Rules are named](https://deedwork.github.io/reference#rules-are-named)

## DW026

- Title: Screen definition is invalid
- Example: `[Page] public record GetBook(Guid Id) : IQuery<BookDetails?>;` → `[Page] public record GetBook(BookId BookId) : IQuery<BookDetails?>;`
- Docs: [4. Attributes](https://deedwork.github.io/ui-standard#4-attributes), [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build)

## DW027

- Title: Messaging definition is invalid
- Example: `[Subscriber("deedwork.lending")]` → `[Subscriber("library.lending")]`
- Docs: [Modules do not reference each other](https://deedwork.github.io/messaging#modules-do-not-reference-each-other), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW028

- Title: Event definition is invalid
- Example: `record VisitLogged(…) : ICreates<Visit>` with `[OutsideEvents] class Visit` → write the `[OutsideEvents]` table outside events (`db.Add(visit)` in the handler)
- Docs: [Event name and tags](https://deedwork.github.io/ui-standard#event-name-and-tags), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW029

- Title: Screen definition is invalid (across all pages of the assembly)
- Example: `[Creates] public record AddBook(string Title) : ICommand;` → `[Creates] public record AddBook(string Title) : ICommand<BookId>;`
- Docs: [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build), [4. Attributes](https://deedwork.github.io/ui-standard#4-attributes)

## DW030

- Title: Same publication name
- Example: two events with `[Published("library.book-lent", Version = 1)]` → bump one to `Version = 2` or rename it
- Docs: [Modules do not reference each other](https://deedwork.github.io/messaging#modules-do-not-reference-each-other)

## DW031

- Title: Same event name
- Example: `Lending.BookReturned` and `Repairs.BookReturned` in one assembly → `[EventName("BookReturnedFromRepair")]` on one
- Docs: [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW032

- Title: Request cannot be exposed in the API
- Example: `record FindBooks(BookFilter Filter) : IListQuery<BookRow>` (a parameter the address cannot carry) → `record FindBooks(string? Author, int? Year) : IListQuery<BookRow>`
- Docs: [API (optional: Deedwork.Api)](https://deedwork.github.io/reference#api-optional-deedworkapi)

## DW033

- Title: Translation missing
- Example: a rule message with no entry in `texts.de.json` → add its translation to the file, or declare the language partial (`<DeedworkPartialLanguages>de</DeedworkPartialLanguages>`)
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages)

## DW034

- Title: Template placeholders do not match
- Example: `"{count} seats left"` translated as `"{seats} Plätze frei"` → `"{count} Plätze frei"`
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages)

## DW035

- Title: Orphan translation
- Example: a key in `texts.de.json` whose text no longer exists in the code → delete the key or restore the text
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages)

## DW036

- Title: Translation file cannot be read
- Example: `{ "texts": { "Save": "Speichern" } }` → a flat object: `{ "Save": "Speichern" }`
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages)

## DW037

- Title: Text class is invalid
- Example: `[Texts] public class LendingTexts` → `[Texts] public partial class LendingTexts`
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages)

## DW038

- Title: Message cannot be translated
- Example: `Decision.Reject($"Only {left} seats left")` → `new Rule("Only {left} seats left")` and `Decision.Reject(rule, ("left", left))`
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages), [Subscribing](https://deedwork.github.io/messaging#subscribing)

## DW039

- Title: The rule's template and the rejection's values do not match
- Example: `Decision.Reject(SeatsLeft)` for `new Rule("Only {left} seats left")` → `Decision.Reject(SeatsLeft, ("left", left))`
- Docs: [Multiple languages](https://deedwork.github.io/reference#multiple-languages), [Subscribing](https://deedwork.github.io/messaging#subscribing)

## DW040

- Title: Same stored name
- Example: `[StoredName("library.remind")]` on two classes → a different stored name on each class
- Docs: [Retry when an event arrives](https://deedwork.github.io/messaging#retry-when-an-event-arrives)

## DW041

- Title: Subscribing to Deedwork telemetry by name
- Example: `tracing.AddSource("Deedwork.*")` → `tracing.AddDeedwork()`
- Docs: [Do not subscribe by name](https://deedwork.github.io/telemetry#do-not-subscribe-by-name-dw041-warning)

## DW042

- Title: Type in a messaging registration is not a publication or notice
- Example: `RemoteRoutes.Map` from an event without `[Published]` → mark the event `[Published("…")]`, or map the publication instead
- Docs: [Sending: recipients and transport](https://deedwork.github.io/messaging#sending-recipients-and-transport)

## DW043

- Title: User flow shape is invalid
- Example: an `if` around a screen in `Define` → the screens and edges as plain statements; the branch goes on an edge (`When("condition", target)`); two buttons on a screen with the same command and target, or two `RowRuns` of the same command → they are submitted by name and cannot be told apart: keep one, or give them different targets or commands
- Docs: [6.1 User flows](https://deedwork.github.io/ui-standard#61-user-flows-experimental), [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build)

## DW044

- Title: User flow types or edges are invalid
- Example: a form field that the screen's command does not have → use the command's own field names
- Docs: [6.1 User flows](https://deedwork.github.io/ui-standard#61-user-flows-experimental)

## DW045

- Title: User flow graph or values are invalid
- Example: a screen that no edge reaches → add the edge that leads to it, or remove the screen
- Docs: [6.1 User flows](https://deedwork.github.io/ui-standard#61-user-flows-experimental)

## DW046

- Title: A secret field is carried in the user flow
- Example: a `[Secret]` password asked on the first screen and used on the third → ask for it on the screen that uses it
- Docs: [6.1 User flows](https://deedwork.github.io/ui-standard#61-user-flows-experimental)

## DW047

- Title: External source has no timeout
- Example: `[ExternalSource]` → `[ExternalSource(TimeoutSeconds = 5)]`
- Docs: [Attribute and settings](https://deedwork.github.io/external-sources#attribute-and-settings)

## DW048

- Title: No token given to an external read
- Example: `await source.Read(key, CancellationToken.None)` → `await source.Read(key, ct)`
- Docs: [Build-time checks](https://deedwork.github.io/external-sources#build-time-checks)

## DW049

- Title: External source definition is invalid
- Example: `[ExternalSource(TimeoutSeconds = 5, Retries = 3)]` → `Retries = 1` (0 or 1)
- Docs: [Attribute and settings](https://deedwork.github.io/external-sources#attribute-and-settings), [Build-time checks](https://deedwork.github.io/external-sources#build-time-checks)

## DW050

- Title: External source class is requested directly
- Example: `public CheckAddress(AddressService service)` → `public CheckAddress(IExternalSource<AddressKey, Address> service)`
- Docs: [Behavior](https://deedwork.github.io/external-sources#behavior), [Build-time checks](https://deedwork.github.io/external-sources#build-time-checks)

## DW051

- Title: Conditional lookup in a rule without DependsOn
- Example: `await db.Members.FirstOrDefaultAsync(m => m.Email == email, ct)` → `await db.DependsOn(…, ct)` first, or a unique index on `Email`
- Docs: [Concurrency](https://deedwork.github.io/reference#concurrency)

## DW052

- Title: Same external source name
- Example: two sources named `Address` → `[ExternalSource(Name = "PostalAddress", …)]` on one
- Docs: [Build-time checks](https://deedwork.github.io/external-sources#build-time-checks)

## DW053

- Title: The record has no version field
- Example: `public class Book { public BookId BookId { get; set; } }` → add `public long Version { get; set; }`
- Docs: [Every record carries a version](https://deedwork.github.io/reference#every-record-carries-a-version-the-framework-enforces-this)

## DW054

- Title: The framework's public name does not carry the Deedwork prefix
- Example: `public static IServiceCollection AddLending(…)` in a framework project → `AddDeedworkLending(…)`
- Docs: [Naming rules](https://deedwork.github.io/reference#naming-rules)

## DW055

- Title: Prefill definition is invalid
- Example: `[Prefill(typeof(ListCourses))]` (a list) → `[Prefill(typeof(GetCourse))]` (a detail query with one id parameter, its result carrying `long Version`)
- Docs: [Edit screen (`[Prefill]`)](https://deedwork.github.io/ui-standard#edit-screen-prefill), [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build)

## DW056

- Title: [Audited] only on a query
- Example: `[Audited] public record LendBook(…) : ICommand;` → `[Audited]` on the query that reads the personal data
- Docs: [Usage](https://deedwork.github.io/read-trail#usage)

## DW057

- Title: View or separate list definition is invalid
- Example: `[View("Lent", "State=Lnt")]` (no such value) → `[View("Lent", "State=Lent")]`
- Docs: [4.4 Views](https://deedwork.github.io/ui-standard#44-views-several-lists-of-the-same-record-in-the-menu), [Separate list (`[MenuList]`)](https://deedwork.github.io/ui-standard#separate-list-menulist)

## DW058

- Title: The entity of the view or separate list is not in this assembly
- Example: `[View]` on a list that no `[Page(List = …)]` names → put the view on the page's main list
- Docs: [4.4 Views](https://deedwork.github.io/ui-standard#44-views-several-lists-of-the-same-record-in-the-menu)

## DW059

- Title: Batch item is invalid
- Example: batch items typed `List<IImportItem>` → `List<ImportBook>` (one concrete record type)
- Docs: [Batch jobs](https://deedwork.github.io/reference#batch-jobs-optional-deedworkbatch)

## DW060

- Title: Cache lifetime is negative
- Example: `[Cached(Ttl = -1)]` → `[Cached(Ttl = 300)]`, or omit `Ttl` for the default lifetime
- Docs: [Invalidation: when and with what](https://deedwork.github.io/caching#invalidation-when-and-with-what), [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check)

## DW061

- Title: Handler or command pipeline used outside the gate
- Example: `public Reports(AddBookHandler handler)` → `public Reports(IApp app)` and `await app.Execute(new AddBook(title), ct)`
- Docs: [User and authorization](https://deedwork.github.io/reference#user-and-authorization), [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW062

- Title: Book chapter definition is invalid
- Example: `c.Step<BookReturnedNotice>()` (a notice) → `c.Step<ReturnBook>()` (a command or query)
- Docs: [2. Chapters](https://deedwork.github.io/book#2-chapters)

## DW063

- Title: A request is in no chapter
- Example: `ReturnBook` handled but in no chapter → `c.Step<ReturnBook>()` in the lending chapter
- Docs: [2. Chapters](https://deedwork.github.io/book#2-chapters)

## DW064

- Title: Test project has no scenarios
- Example: a test project that starts `TestApp<LibraryDb>` and has no scenarios → a `Scenarios` class for the module
- Docs: [5. The coverage check](https://deedwork.github.io/book#5-the-coverage-check-dw064-dw066), [The application's book](https://deedwork.github.io/reference#the-applications-book)

## DW065

- Title: A command's rule has no example / A subscriber's branch has no example
- Example: `LendBook` can be rejected by `Lending.Available` and no scenario shows it → `.When(member, new LendBook(book)).Rejected(Lending.Available)`
- Docs: [5. The coverage check](https://deedwork.github.io/book#5-the-coverage-check-dw064-dw066), [4. Subscriber scenarios](https://deedwork.github.io/book#4-subscriber-scenarios)

## DW066

- Title: Scenario declaration is inconsistent
- Example: `.When(member, request)` with a request typed as `ICommand` → `.When(member, new LendBook(book)).Rejected(Lending.Available)`
- Docs: [5. The coverage check](https://deedwork.github.io/book#5-the-coverage-check-dw064-dw066), [Waiver](https://deedwork.github.io/book#waiver)

## DW067

- Title: A request or event in the book has no display name
- Example: `public record LendBook(…) : ICommand;` → `[Label("Lend a book")] public record LendBook(…) : ICommand;`
- Docs: [2. Chapters](https://deedwork.github.io/book#2-chapters)

## DW068

- Title: [Title] is misplaced
- Example: `[Title]` on both `FullName` and `Email` → `[Title]` only on `FullName`
- Docs: [4. Attributes](https://deedwork.github.io/ui-standard#4-attributes), [At build time](https://deedwork.github.io/ui-standard#at-build-time-error-the-code-does-not-build)

## DW069

- Title: The record's title looks like a code
- Example: `record MemberDetails(string MemberNo, string FullName)` → `record MemberDetails(string MemberNo, [Title] string FullName)`
- Docs: [At build time (information)](https://deedwork.github.io/ui-standard#at-build-time-information-the-build-does-not-break)

## DW070

- Title: The book's rules file (deedwork-rules.json) is not current
- Example: a rule's sentence changed, `deedwork-rules.json` still has the old one → `dotnet build -p:DeedworkSummaryUpdate=true`, then commit the updated file
- Docs: [11. What changed](https://deedwork.github.io/book#11-what-changed)

## DW071

- Title: The event's effect method does not implement an effect interface
- Example: `record BookLent(BookId BookId) : IEvent { public void Apply(Book book) … }` → `record BookLent(BookId BookId) : IChanges<Book> { public void Apply(Book book) … }`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW072

- Title: The event declares more than one ICreates or more than one IChanges
- Example: `record Moved(…) : IChanges<Shelf>, IChanges<Book>` → `record Moved(…) : IChanges<Shelf, Book>`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW073

- Title: The effect interface's type argument is not a record or a part
- Example: `record Noted(…) : IChanges<string>` → `record Noted(…) : IChanges<Book>`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW074

- Title: The event does not declare its effect
- Example: `record ShelfCleared(ShelfId ShelfId) : IEvent;` → `record ShelfCleared(ShelfId ShelfId) : IChangesNothing;`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW075

- Title: The event carries a record's or a part's object
- Example: `record KitLinesSet(KitOrderId KitOrderId, List<KitLine> Lines)` → `record KitLinesSet(KitOrderId KitOrderId, List<KitLineData> Lines)`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW076

- Title: Apply creates a new root record
- Example: `public void Apply(Shelf shelf) => _ = new Book { … };` → `record BookAdded(…) : ICreates<Book> { public Book Create() => new() { … }; }` emitted before
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW077

- Title: Apply changes the content of a document record
- Example: `public void Apply(Invoice invoice) => invoice.Total = Total;` → `[DocumentState] public string State { get; set; }` and `invoice.State = State;`, or a new document record
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW078

- Title: The owner of a member record is not a root record with an id key
- Example: `[MemberOf<Address>] class Slot` (Address is a part) → `[MemberOf<Cart>] class CartLine`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW079

- Title: A member record needs a single non-nullable field for its owner's id
- Example: `[MemberOf<Cart>] class CartLine { CartId? CartId; }` → `CartId CartId { get; init; }`, or `[MemberOf<Cart>(nameof(Current))]` with two fields
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW080

- Title: [MemberOf] on a part
- Example: `[Part, MemberOf<Cart>] class Slot` → `[Part] class Slot` (a part is already inside its owner)
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW081

- Title: A member record declares more than one owner
- Example: `[MemberOf<Cart>, MemberOf<Order>] class Line` → one owner; a record that relates to both is a record of its own
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW082

- Title: The event does not carry the id of a member's owner
- Example: `record LineAdded(CartLineId CartLineId) : ICreates<CartLine>` → `record LineAdded(CartId CartId, CartLineId CartLineId) : ICreates<CartLine>`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW083

- Title: The membership chain is deeper than two levels
- Example: `[MemberOf<LineNote>] class Deep` where `LineNote` is a member of `CartLine`, a member of `Cart` → make `Deep` a record of its own or a part
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW084

- Title: Apply changes a member's owner
- Example: `public void Apply(CartLine line) => line.CartId = To;` → an event that removes the line and one that creates it in the other cart
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW085

- Title: Invalid request budget
- Example: `[RequestBudget(0)] record GetQuote(string Product) : IQuery<Quote?>` → `[RequestBudget(0.5)] record GetQuote(string Product) : IQuery<Quote?>`
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DW086

- Title: Screen-only scope in application code
- Example: `using (FreshReads.Begin()) course = await app.Query(new GetCourse(id), ct);` in a page → `course = await app.Query(new GetCourse(id), ct);` (the edit form fills itself with a fresh read)
- Docs: [Build-time checks](https://deedwork.github.io/reference#build-time-checks-analyzer-deedworkcoreanalyzers)

## DWEXP001

- Title: Remote messaging is experimental
- Example: `<NoWarn>$(NoWarn);DWEXP001</NoWarn>` in the project that uses remote messaging
- Docs: [Sending: recipients and transport](https://deedwork.github.io/messaging#sending-recipients-and-transport)

## DWEXP002

- Title: User flows are experimental
- Example: `<NoWarn>$(NoWarn);DWEXP002</NoWarn>` in the project that defines user flows
- Docs: [6.1 User flows](https://deedwork.github.io/ui-standard#61-user-flows-experimental)
