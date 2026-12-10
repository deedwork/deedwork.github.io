# Getting started

Deedwork is an event-based application framework for .NET 10; the [Overview](/overview) explains the model. Below: the smallest working
application, then a table of where to read next. The [Reference](/reference) has the details.

**Working with an agent?** Install the Claude Code plugin and add the project instructions
([Build with AI agents](/ai#set-up-claude-code); other tools: [AGENTS.md](/ai#other-tools)), then ask the agent to build the application
below. Have it run `dotnet build` and `dotnet run` from the command line: it prints the same output as in [section 3](#3-running-it) (the ids are new on every run).

```bash
claude plugin marketplace add deedwork/deedwork.github.io
claude plugin install deedwork@deedwork --scope project
```

## 1. The project (from the packages)

The framework comes as NuGet packages (`Deedwork.*`, nuget.org; version 0.100.0). The analyzers and code generators (id members, the interceptor for `FindAsync`
calls, generated command tables, build-time checks) come with the `Deedwork.Core` package and attach themselves to every project that reaches `Deedwork.Core`
directly or through another package or project; you add nothing to the project file for them. The project file:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Deedwork.Core" Version="0.100.0" />
    <PackageReference Include="Deedwork.Core.Sqlite" Version="0.100.0" />
    <!-- Deedwork.Core.Sqlite does not bring EF's SQLite provider: the application chooses it (see the Providers page) -->
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.*" />
  </ItemGroup>
</Project>
```

Deedwork packages depend on each other with the exact version: use all of them at the same version. If you turn the analyzers off in a project
(`<DeedworkAnalyzers>false</DeedworkAnalyzers>`; see [Reference: analyzers and generators](/reference#analyzers-and-generators)), the generators stop too, and the first build fails like this:
`CS0535: 'BookId' does not implement interface member 'IId<BookId, Guid>.From(Guid)'`.

### Styles for screens

Screens use Tailwind and Basecoat classes; the application styles them. The `Deedwork.Core.Web` package carries the framework's
style layer (`deedwork.css`: it imports Basecoat and adds the screens' visual standard on top; [screen standard](/ui-standard#94-visual-standard)),
Basecoat and the list of classes its components use; before the build they are copied into the project's `obj/deedwork/styles/` folder
(the `DeedworkStyles` target). The application's Tailwind entry file (`Styles/app.css`) points at this fixed path:

```css
@import "tailwindcss";
@import "../obj/deedwork/styles/deedwork.css";
@source "../obj/deedwork/styles/deedwork-classes.txt";
/* If Deedwork.Messaging.Web is used: */
@source "../obj/deedwork/styles/deedwork-messaging-classes.txt";
```

The framework does not package Tailwind: the application runs its own compiler, the standalone Tailwind CLI 4.x (`tailwindcss`) or, with Node,
`npx @tailwindcss/cli`. The step that produces the CSS before the build (add it to the web project; it depends on the target that copies the styles):

```xml
<Target Name="BuildCss" BeforeTargets="BeforeBuild" DependsOnTargets="DeedworkStyles">
  <!-- With Node: npx @tailwindcss/cli -i Styles/app.css -o wwwroot/app.css --minify -->
  <Exec Command="tailwindcss -i Styles/app.css -o wwwroot/app.css --minify" WorkingDirectory="$(MSBuildProjectDirectory)" />
  <ItemGroup>
    <Content Remove="wwwroot/app.css" />
    <Content Include="wwwroot/app.css" />
  </ItemGroup>
</Target>
```

`wwwroot/app.css` is regenerated on every build; if the file is missing, the app logs warning 1006 at startup in development and the screens appear unstyled.

## 2. First module: id, record, context, two commands, one query

A command takes five steps:

1. A command comes in: the user's request (`record LendBook(…) : ICommand`).
2. The handler reads the records and decides: `Decision.Reject(rule)` or `Decision.Emit(events)`.
3. The framework applies each event's effect: the `Create()` of an `ICreates<T>` event gives the new record, the `Apply` of an `IChanges<…>`
   event changes the records loaded by the ids the event carries.
4. The framework writes the events to the event log and the records to their tables in one transaction (all or nothing); if someone else
   changed the same record in the meantime, the result is a conflict and nothing is written.
5. A query reads the records; the event log tells what happened.

| Concept | What | In the example |
|---|---|---|
| Record | Stored state: its key is an id type, its version is `long Version`. The record is stored | `Book` |
| Event | A business fact that happened. With `ICreates<T>` / `IChanges<…>` the event says what it does to records, and the framework calls `Create()` or `Apply` once while the event is recorded; an event that changes no record carries `IChangesNothing` | `BookAdded : ICreates<Book>`, `BookLent : IChanges<Book>` |
| Command | The user's request | `AddBook`, `LendBook` |
| Rule (`Rule`) | A named reason for rejection | `BookRules.Available` |
| Decision (`Decision`) | The handler's result: `Decision.Reject(rule)` or `Decision.Emit(events)` | `LendBookHandler` |
| Query | Reads records, changes nothing | `GetBook` |

The `[Creates]` attribute ties a command to the screen's "new" button; `ICreates<T>` declares the record an event creates. Where each thing
goes, in detail: [Code layout](/code-layout).

`Library.cs`:

```csharp
using Deedwork.Core;
using Microsoft.EntityFrameworkCore;

namespace App;

// id: one line; the framework's generator writes the From, ToString, and ordering members
public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;

// record: its key is the id type, its version is the long Version (so a concurrent change is not lost silently)
public sealed class Book
{
    public BookId BookId { get; init; }
    public string Title { get; set; } = "";
    public string? Borrower { get; set; }
    public long Version { get; set; }
}

// the module's context: maps the event log, turns on the framework's model rules
public sealed class LibraryDb(DbContextOptions<LibraryDb> options) : VersionedDbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<EventLogRow> EventLog => Set<EventLogRow>();

    protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder) =>
        configurationBuilder.UseDeedworkConventions(typeof(LibraryDb).Assembly);

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Book>().HasKey(b => b.BookId);
        modelBuilder.UseDeedworkModel(typeof(LibraryDb).Assembly);
    }
}

// rules: named (the screen, the API, and the catalog know the rejection code)
public static class BookRules
{
    public static readonly Rule Exists = new("Book not found");
    public static readonly Rule Available = new("Book is already on loan");
}

// command 1: add a book; the system generates the new id, the event's Create() builds the record
[Label("Add book")]
public record AddBook(string Title) : ICommand<BookId>;

[Label("Book added")]
public record BookAdded(BookId BookId, string Title) : ICreates<Book>
{
    public Book Create() => new() { BookId = BookId, Title = Title };
}

public sealed class AddBookHandler(CommandPipeline<LibraryDb> pipeline, IIdProvider<BookId> ids) : ICommandHandler<AddBook, BookId>
{
    public Task<Outcome<BookId>> Handle(AddBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        Decision.Emit(new BookAdded(await ids.Next(db, ct), cmd.Title)),
        events => events.OfType<BookAdded>().Single().BookId, ct);
}

// command 2: lend; the rule loads and decides, the change comes from the event's Apply
[Label("Lend book")]
public record LendBook(BookId BookId, string Borrower) : ICommand;

[Label("Book lent")]
public record BookLent(BookId BookId, string Borrower) : IChanges<Book>
{
    public void Apply(Book book) => book.Borrower = Borrower;
}

public sealed class LendBookHandler(CommandPipeline<LibraryDb> pipeline) : ICommandHandler<LendBook>
{
    public Task<Outcome> Handle(LendBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        await db.Books.FindAsync([cmd.BookId], ct) is not { } book ? Decision.Reject(BookRules.Exists)
        : book.Borrower is not null ? Decision.Reject(BookRules.Available)
        : Decision.Emit(new BookLent(cmd.BookId, cmd.Borrower)), ct);
}

// query: the record as it is now (fields and version); a query only reads
[Label("Book")]
public record GetBook(BookId BookId) : IQuery<BookView?>;

public record BookView(string Title, string? Borrower, long Version);

public sealed class GetBookHandler(LibraryDb db) : IQueryHandler<GetBook, BookView?>
{
    public Task<BookView?> Handle(GetBook query, CancellationToken ct = default) =>
        db.Books.AsNoTracking().Where(b => b.BookId == query.BookId)
            .Select(b => new BookView(b.Title, b.Borrower, b.Version)).SingleOrDefaultAsync(ct);
}

// book: the requests' place in the story (read in the developer tools; does nothing at run time)
[Chapter("Lending books")]
public sealed class LibraryChapter : Chapter
{
    protected override void Define(ChapterBuilder c)
    {
        c.Step<AddBook>();
        c.Step<LendBook>();
        c.Step<GetBook>();
    }
}
```

Things to watch for:

- A record is written only from an event: a new record from the event's `Create()`, a change from `Apply`. The rule itself does not add or change anything; if it does, the command fails when it runs, and the error text says what to do.
- A rule only reads and decides; it runs outside the transaction. If a record it read was changed by another command in the meantime, the command is not written, and the result is a conflict.
- Reject with a named rule (`Decision.Reject(BookRules.Available)`): the screen, the API, and the catalog (the application's description of its commands, queries, and events, shown in the developer tools) then know the rejection code (`Available`). A rejection without a named rule (`Decision.Reject("…")`) has no code, so the book and the scenario coverage check cannot see it; it is a build error by default (DW019).
- A chapter (`[Chapter]`) puts the requests in story order in the application's book; it does nothing at run time. If a request is in no chapter, the build can warn (DW063, off by default; an application turns it on in `.editorconfig`).
- A display name (`[Label]`): the book tells requests and events by this name. In an assembly with chapters a request or event without a name makes the build warn (DW067); a request with a button on a screen takes its name from the button and needs no `[Label]`.

## 3. Running it

`Program.cs`:

```csharp
using App;
using Deedwork.Core;
using Deedwork.Core.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

foreach (var line in await Demo.Run("Data Source=library.db")) Console.WriteLine(line);

namespace App
{
public static class Demo
{
    public static async Task<string[]> Run(string connection)
    {
        var services = new ServiceCollection()
            .AddDbContextFactory<LibraryDb>(o => o.UseSqlite(connection))
            .AddDeedworkCore(typeof(LibraryDb).Assembly)
            .AddDeedworkSqlite();
        await using var sp = services.BuildServiceProvider();
        var factory = sp.GetRequiredService<IDbContextFactory<LibraryDb>>();
        await using (var db = await factory.CreateDbContextAsync())
            await db.EnsureReady(SchemaUpdate.Apply);   // sets up the schema (an application with a migration set applies the migrations)

        var app = sp.GetRequiredService<IApp>();
        var added = (Outcome<BookId>.Ok)await app.Execute(new AddBook("Dune"));
        string[] output = [.. await After($"AddBook: {added.Kind}", app, factory, added.Value)];
        var first = await app.Execute(new LendBook(added.Value, "Alice"));
        output = [.. output, .. await After($"LendBook Alice: {first.Kind}", app, factory, added.Value)];
        var second = await app.Execute(new LendBook(added.Value, "Bob"));
        var text = second is Outcome.Rejected r ? $"{r.Kind}: {r.Message} ({r.Code})" : $"{second.Kind}";
        return [.. output, .. await After($"LendBook Bob: {text}", app, factory, added.Value)];
    }

    // after a command: its outcome, the last event in the event log (what happened) and the record as it is now (the query through the single gate; fields and version)
    static async Task<string[]> After(string outcome, IApp app, IDbContextFactory<LibraryDb> factory, BookId id)
    {
        await using var db = await factory.CreateDbContextAsync();
        var last = await db.EventLog.AsNoTracking().OrderByDescending(e => e.Id).FirstAsync();
        return [outcome, $"  last event: {last.Type} {last.Data}", $"  book: {await app.Query(new GetBook(id))}"];
    }
}
}
```

After each command the sample prints the outcome, the last event in the event log and the record as it is now (fields and version). A
rejected command writes nothing: the last event and the version stay the same.

```
$ dotnet run
AddBook: Ok
  last event: BookAdded {"BookId":"01a25711-6ce7-7a86-ae60-597e1bde6638","Title":"Dune"}
  book: BookView { Title = Dune, Borrower = , Version = 0 }
LendBook Alice: Ok
  last event: BookLent {"BookId":"01a25711-6ce7-7a86-ae60-597e1bde6638","Borrower":"Alice"}
  book: BookView { Title = Dune, Borrower = Alice, Version = 1 }
LendBook Bob: Rejected: Book is already on loan (Available)
  last event: BookLent {"BookId":"01a25711-6ce7-7a86-ae60-597e1bde6638","Borrower":"Alice"}
  book: BookView { Title = Dune, Borrower = Alice, Version = 1 }
```

## 4. Next: what, where

| Need | Read |
|---|---|
| All parts of a slice (rule, static check, list query, the parts of a record) | Reference: [Anatomy of a slice](/reference#anatomy-of-a-slice), [Running a command](/reference#running-a-command), [Running a query](/reference#running-a-query) |
| Screens (server-side, htmx) | [Screens](/ui-standard) (the screen standard). Styles: [Styles for screens](#styles-for-screens) above (Tailwind + Basecoat; if the style file is missing, warning 1006 at startup in development) |
| The edit form opens with the record's current values (`[Prefill]`; action form, task, flow) | [Screens, section 5](/ui-standard#5-how-results-appear-on-screen) ("The edit form opens with current values") |
| Run a task at a later time ("mark as unanswered if still waiting after 10 minutes", a missed appointment): `Decision.Emit(…).FollowUp(work, at: time)` | [Messaging: follow-up work](/messaging#follow-up-work) (timed follow-up work) |
| Talk to an external system (HL7, SOAP, a provider's webhook): incoming `IExternalInbox` / `MapDeedworkWebhook`, outgoing `IExternalTransport` / `AddDeedworkWebhookRecipient`; a screen that waits for the answer `[Page(RefreshWhile = …)]` | Messaging: [Receiving notices](/messaging#receiving-notices-announce), [Sending: recipients and transport](/messaging#sending-recipients-and-transport), [External operations that need an immediate answer](/messaging#external-operations-that-need-an-immediate-answer-the-screen-waits) |
| API | [Reference: API](/reference#api-optional-deedworkapi) |
| Authorization | [Reference: user and authorization](/reference#user-and-authorization) (`IAccessPolicy`, `IAccessPolicyNames`) |
| SQLite or PostgreSQL | [Database providers](/providers) |
| Messaging between modules | [Messaging](/messaging) |
| Cache | [Caching](/caching) |
| Read trail (who ran which query) | [Read trail](/read-trail) |
| External data sources | [External data sources](/external-sources) |
| Telemetry, log, health | [Telemetry](/telemetry), [Reference: health check](/reference#health-check-optional) |
| Testing | `Deedwork.Core.Testing` (`TestApp.Start`, temporary SQLite or PostgreSQL), for messaging `Deedwork.Messaging.Testing` |
| The application's book (chapters, scenarios, static copy) | [The application's book](/book) |
| What changed, what it broke | [Changelog](/changelog) |
| A full sample application, read as a book | [The sample application's book](/sample-book/en/) (course enrolment: screens, processes, authorization, verified examples) |
| Writing with an AI coding agent (setup, what it knows, reviewing its work) | [Build with AI agents](/ai) |
