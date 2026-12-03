# The application's book

The book describes the application so you don't have to read its code: which operation comes in which order, who can do it, when each rule rejects, what
happens by itself after an operation. It is not written by hand: it rests on the catalog and on the tables generated at build time; its examples
come from scenarios verified by tests. It does nothing at run time: chapters and scenarios do not change the application's behaviour and cost
nothing on the hot path.

You can read it in two places:

- **In the developer tools** (`Deedwork.Core.Web.DevTools`, `app.MapDeedworkDevTools()`): `/_deedwork/book`. Like the catalog and the
  architecture page it is mapped only in the development environment and answers only requests from this machine.
- **In the static copy:** `dotnet build -t:DeedworkBook` writes the book as files (section 8); it opens from disk in a browser, without the
  running application.

## 1. What the book shows

- **Chapters**, in the order they are written. Each chapter is a board: the columns are operations; the rows are "Who can do it", "Person or
  software", "Operation or list" and "Event (permanent record)". In a chapter with a record's process the order of the columns is found from
  the code (section 2).
- **Rules:** the operation's named rules, marked "has an example" or "no example". An unnamed rejection (`Decision.Reject("…")`) is invisible
  to the book; that is why it is a build error (`DW019`).
- **Examples:** each example starts with its scenario's title (a bold line, as written in the test), then the "Given · When · Then" lines
  (section 3). Every example is a test. An accepted example with no event says "accepted, nothing is recorded"; a rejection with values shows the
  message the person gets, with the scenario's values. When a list has two to-do lists with ready filters, an example shows only under the one
  whose filter its request's values match; an example no column takes (another value, or the request lacks the filter's field) shows once, in the
  list's first column on the page.
- **What happens by itself:** the subscriber's branches (run, skip, defer, with the reason), follow-up work ("after the operation ends", and
  "piece by piece until done" when it continues) and batches ("separately for each item, on behalf of the item's person"); the steps of a
  multi-step task.
- **"Who can do it":** the access policy's declaration (section 7).
- **Warnings** (at the top, when there are any): a build without the analyzers (the chains are incomplete), an operation whose place could not
  be found in the code and why, an out-of-date or unreadable scenario record.
- **"Requests in no chapter":** the requests that are in no chapter, by module. The book of an application without chapters is only this block.
- **Readable listing:** the board as text ("Show as a list"); screen readers and print read it, and on a narrow screen it is open instead of
  the board.
- **From the board to the details and back:** an operation or list box (its count line too) leads to the column's part of the readable
  listing; each column's part ends with "↑ back to the board · column N": on a wide screen to the column on the board, on a narrow one to its
  list item (the item has "details ↓"). In the developer tools the link to the operation's flow ("Show flow →") is in the listing's
  operation row.
- **Absence is said outright** (a grey line with a dashed border; a short word on the box and in the list): an operation without rules "No
  rules: apart from access, it is never rejected" ("no rules"; because an unnamed rejection is an error, `DW019`; not said in a build without
  the analyzers); a column without an example "No example has been run" ("no example run"); a column that needs a permission, a role or
  signing in, without a "cannot run it" line, "No example of an unauthorized attempt" (not looked for on a column open to everyone, the
  system's, or one whose access is unknown); a state no transition leaves "Final state: no move to another state from here" ("final state";
  found from the transitions, not written by hand; not said in a process with an operation whose place could not be found or a transition
  whose effect cannot be read).
- **Summary** (under the intro): the number of operations and lists (each once; a reference to another chapter and a user flow are not
  counted), the rules (with their own example, with an example in another operation, without one), the examples run, the columns without an
  example and the columns without an unauthorized attempt. The counts lead to "The summary's lists" at the end of the page, the lists to the
  columns and the rule lines.

## 2. Chapters

A chapter is a class that puts existing requests in story order: `[Chapter("…")]` and deriving from `Chapter`. `Define` holds only what the
code does not know: which record and which requests belong to this story.

```csharp
[Chapter("Course applications", After = typeof(SubscriptionChapter),
    Summary = "A student applies, an instructor evaluates, a manager approves; on approval the student is subscribed to the course.")]
public sealed class CourseApplicationChapter : Chapter
{
    protected override void Define(ChapterBuilder c)
    {
        c.Record<CourseApplication>();
    }
}
```

- `c.Record<TEntity>()`: the record's process. Its steps and their order are found from the code: the events that assign a constant member to
  the record's status field, and the conditions of the actions on the record's page (`[Action(When = "Status == Submitted")]`). The record's
  page, its list and the to-do lists (`[View]`) come from there as well.
- `c.Step<TRequest>()`: a command or query without a process, in the written order.
- `c.Flow<TUserFlow>()`: a user flow as one step (experimental, `DWEXP002`).
- `After`: the previous chapter; without it the chapter comes first. Chapters after the same chapter are ordered by the class's full name.
  `Summary`: the sentence that introduces the chapter (written in the default language, translated).
- Follow-up work and a batch's item need no line of their own when the command that asks for them is in a chapter.

Checked at build time:

- `DW062` (error): the chapter's shape (only these three calls in `Define`, with a block body; a step is a request, once; `After` without a
  loop; `Record<T>`'s record has a process the code tells; `Step<X>` is not already covered by the same chapter's `Record<>`).
- `DW063` (warning, off by default): a request the assembly handles is in no chapter. A project that wants "every operation in a story" turns
  it on: `dotnet_diagnostic.DW063.severity = warning` in `.editorconfig`.
- `DW067` (warning): in an assembly with chapters, a request or event without a display name; the book would tell it by its code name. A
  request takes its name from `[Page]`, `[Label]`, `[Task]` or a single `[Action]`, an event from `[Label]`.

An operation whose place in the record's process cannot be found in the code is not invented: the book's warnings name it with the reason
("no button on the record's page", "its button's condition does not look at the status", "no status satisfies its button's condition",
"the event's assignment of the status cannot be read from the code").

## 3. Scenarios

A scenario is a verified example for the book: "given" these commands were accepted, "when" this request, "then" this outcome. It is declared
as data, not as a test method (`Deedwork.Core.Testing`): the record the book reads is produced from the declarations and does not depend on
the order the tests run in; the coverage check reads the declarations at build time (section 5).

```csharp
public sealed class LibraryScenarios : Scenarios
{
    protected override void Define(ScenarioBuilder s)
    {
        var librarian = s.Person("Librarian", "00000000-0000-7000-8000-000000000801");
        var dune = s.New<BookId>(1);

        s.Scenario("A book is added to the library")
            .When(librarian, new AddBook("Dune"))
            .Then(new BookAdded(dune, "Dune"));

        s.Scenario("A book on the shelf is lent")
            .Given(librarian, new AddBook("Dune"))
            .When(librarian, new LendBook(dune, "Alice"))
            .Then(new BookLent(dune, "Alice"));

        s.Scenario("A book that is not in the library is not lent")
            .When(librarian, new LendBook(dune, "Alice"))
            .Rejected(BookRules.Exists);

        s.Scenario("A book already on loan is not lent again")
            .Given(librarian, new AddBook("Dune"))
            .Given(librarian, new LendBook(dune, "Alice"))
            .When(librarian, new LendBook(dune, "Bob"))
            .Rejected(BookRules.Available);
    }
}
```

These scenarios are for the library on [Getting started](/getting-started); they compile and run in every
test run.

- **Who:** `s.Person(display name, id, claims…)` a signed-in person, `s.System(name)` the system identity, `s.SignedOut()` a signed-out person.
- **Values:** `s.New<TId>(n)` the nth id generated in the scenario (the runner replaces the generator of Guid-based ids with a deterministic one
  that counts from zero in each scenario; a generator the test registers itself stays), `s.Known(value, name)` a readable name for a fixed
  value (for example the organization the setup creates). The clock starts at a fixed moment (2026-01-05 09:00 UTC);
  `Given(s.Wait(TimeSpan.FromMinutes(11)))` moves it forward.
- **Given:** commands only, through the single gate (`IApp`), as the step's person. If one is not accepted the scenario fails with the reason.
  No event is written directly: a path around the rule and the access check could build a state that cannot happen.
- **Outcome** (exactly one): `Then(events…)` (accepted, the events in order and by value), `Rejected(rule)` (rejected by that named rule; when the rule's message is a
  template with values, with the rejection's values: `Rejected(rule, ("max", 3))`, named and ordered as the rejection gives them; an application
  text as `TranslatableText.Of(…)`, a static check's message as `TranslatableText.CheckMessage(…)`, and the book shows them in the page's
  language; values not declared or different fail the scenario),
  `Invalid(fields…)` (the static checks failed on exactly these fields), `Forbidden()` (the person may not run it; only with a `Checked`
  runner), `Rows(rows…)` (a query's first page or its single record, hidden columns included).
- **Database:** each scenario gets its own test application and temporary database (SQLite; PostgreSQL with `DEEDWORK_TEST_POSTGRES`);
  scenarios do not see each other.

### The runner

Each test assembly has exactly one runner: it runs every scenario of the assembly (each one a test row, "{the operation's label} ·
{title}") and writes one record file.

```csharp
public sealed class LibraryScenarioTests() : ScenarioTests<LibraryDb>(host: "../../src/Library.Web", access: ScenarioAccess.Unchecked)
{
    protected override Task<TestApp<LibraryDb>> Start(Action<IServiceCollection> scenario) => TestApp<LibraryDb>.Start(scenario);
}
```

- `host`: the application's (host project's) folder, relative to the test project's folder; the record is written to
  `{host}/deedwork-scenarios/{the test project's name}.json`.
- `access`: whether the test setup has the application's real access policy (`Checked`) or not (`Unchecked`). There is no default.
  The `AccessDeclarationHolds` test compares the declaration with the setup (with `Checked` the policy cannot be `AllowAll`, which lets everyone
  through).
- `Start`: sets up the test application; `scenario` holds the runner's registrations (ids, clock, person) and is applied after the setup's
  own registrations.

A scenario does not replace the pure rule test (`XRule.Decide`, no database): the rule test is fast and detailed, the scenario is the example
for the book.

## 4. Subscriber scenarios

A subscriber's branches (`Reaction.Run`, `Skip`, `Defer`) are shown with `ReceiveScenarios` from `Deedwork.Messaging.Testing`. The notice goes
through the real inbox path; the preconditions are commands again. The same runner runs them.

```csharp
public sealed class LoanReceiveScenarios : ReceiveScenarios
{
    protected override void Define(ReceiveScenarioBuilder s)
    {
        s.Scenario("A loan from the shop is recorded")
            .When(new LoanStarted("Dune", "Ada"))
            .Runs(new RecordLoan("Dune", "Ada"));

        s.Scenario("A loan without a borrower is skipped")
            .When(new LoanStarted("Dune", ""))
            .Skips("loan without a borrower");
    }
}
```

`Skips` and `Defers` take the reason's constant template and its values (`Skips("role {role}: …", ("role", "Teacher"))`). The book reads the
subscriber's branches from the code; a branch whose reason is not a constant string shows as "the reason is produced at run time" and cannot be
shown by a scenario: write the reason as a constant template with values ([Messaging between modules](/messaging)).

## 5. The coverage check (DW064-DW066)

Checked at build time in a test project that references `Deedwork.Core.Testing`:

| Code | Severity | What it asks for |
|---|---|---|
| `DW064` | Warning | A test project that sets up a test application (`TestApp<TDb>.Start`) and references an assembly with named rules has scenarios. |
| `DW065` | Warning | Every (command, named rule) pair of a covered application (a scenario runs one of its commands or receives one of its subscribers' notices) has a scenario rejected with that rule, or a waiver; every branch of a subscriber has a subscriber scenario that shows it. |
| `DW066` | Error | The declarations are consistent: the rule is the command's, the waiver's pair and example exist, one runner, no scenario without a runner, no `Forbidden` with an `Unchecked` runner, a readable shape, a subscriber scenario's outcome is one of the notice's branches. |

A missing scenario is closed by writing it, not by silencing the check. The check runs in full only in a command-line build (and in CI):
the IDE's project reference carries no rule or branch attributes.

### Waiver

When a rule's example is on another command (for example an approval that uses the shipping's rules):

```csharp
[assembly: ScenarioWaiver(typeof(ApproveOrder), typeof(ShipOrderRule), nameof(ShipOrderRule.InStock), exampleOn: typeof(ShipOrder))]
```

The reason is structural, not free text: the `exampleOn` command must have a scenario rejected with that rule (otherwise `DW066`). The book
writes "example: in …" next to the rule.

**Waiving a whole project** is only for a framework's own test projects (their test applications make no book): the reason is required and no
scenario may stand beside it.

```csharp
[assembly: NoScenarioCoverage("tests the framework with its test applications; their rules test the framework and make no book")]
```

## 6. The record file

The book reads the scenarios from the record file: `{host}/deedwork-scenarios/{the test project's name}.json`. Several test projects write
several files to the same host; the book merges every `*.json` in the folder.

- **Only the `RecordIsCurrent` test writes it**, and normally it does not write but compares: if the file is not the declarations byte for byte
  it fails and names the first difference. To update it: `DEEDWORK_SCENARIOS_UPDATE=1 dotnet test --filter "FullyQualifiedName~RecordIsCurrent"`.
  In this mode every scenario runs first; only if all pass is the whole file written again (temporary file, then move); if one fails
  nothing is written and the failing ones are listed.
- The file goes into the repository (it is the book's source) and not into the published output (it is removed from `Content` and `None`).
- If the file is out of date (an operation or rule the catalog does not know) or unreadable, the book shows no examples and says so in the
  warnings.

Format 1 (UTF-8, LF, two-space indentation; scenarios by class name, then by index). Not written: time stamps, commits, machine paths,
durations. The head and the last scenario of the library's record:

```json
{
  "format": 1,
  "project": "GettingStarted.Tests",
  "access": "unchecked",
  "scenarios": [
    {
      "source": "GettingStarted.Tests.LibraryScenarios",
      "index": 4,
      "title": "A book already on loan is not lent again",
      "kind": "command",
      "given": [
        { "who": "Librarian", "request": { "type": "App.AddBook", "fields": [ { "name": "Title", "value": "Dune" } ] } },
        { "who": "Librarian", "request": { "type": "App.LendBook", "fields": [
          { "name": "BookId", "value": { "new": "App.BookId", "n": 1 } },
          { "name": "Borrower", "value": "Alice" } ] } }
      ],
      "when": { "who": "Librarian", "request": { "type": "App.LendBook", "fields": [
        { "name": "BookId", "value": { "new": "App.BookId", "n": 1 } },
        { "name": "Borrower", "value": "Bob" } ] } },
      "then": { "kind": "rejected", "rule": "Available" }
    }
  ]
}
```

- `access`: the runner's declaration, `checked` or `unchecked`.
- A scenario: `source` (the scenario class's full name) and `index` (its place in the declaration, from 1) are its identity; `title` is only
  shown. `kind`: `command`, `query` or `receive`.
- A step: `who` (the person's display name or the system's name), `system: true` (the system identity), `signedOut: true` (a signed-out
  person; no `who`), `request` (the type's full name and its fields, in declaration order), or only `wait` (how far the clock moves,
  `"00:11:00"`). A subscriber scenario's `when` is the notice and has no person.
- A value: invariant text, `null`, an array, `{"new": type, "n": 1}` (an id generated in the scenario) or `{"known": name}` (a named value or
  a person).
- **A secret field** (`[Secret]`, or a nested record that carries one): `{"name": "Password", "value": null, "secret": true}`; the value is
  never written, the comparison uses the real value in memory.
- The outcome (`then.kind`): `events` (`events`), `rejected` (`rule`: the rule's code; `values`: the rejection's values, only for a rejection
  with values), `invalid` (`fields`), `forbidden`, `rows` (`rows`), for a subscriber `runs` (`command`), `skips` and `defers` (`reason`: the
  constant template, `values`: its values).
- A rejection's value (in `values`): `{"name": "max", "value": "3"}`; an application text has `"translatable": true` (the book shows its
  translation), a static check's message `"check": "<the request's full name>"` (the book shows that check's message in the page's language). A
  value that carries the value of a secret field of one of the scenario's requests is written like a secret field (`"value": null,
  "secret": true`; "••••" in the book). For an older record without values the book shows the rule's template as it is (still format 1: the
  fields are additive, an older reader ignores them).
- `waivers`: the test assembly's waivers (`command`, `rules`, `rule`, `exampleOn`); not written in an assembly without waivers.

If the format changes, `format` goes up; a book that reads a version it does not know shows no examples ("Update the framework").

## 7. The access declaration

The "Who can do it" row is the access policy's **declaration, not its decision**: the book never asks the policy (the decision is made only
in the single gate). The module that knows the policy gives its declaration through the developer tools' contract:
`ICatalogContributor.Access(services, requests, mode, ct)` returns lines per request (`CatalogAccess`: who, the source `code` or `data`, a note;
with `Request` `null` the line holds for every request and is written once at the top of the page).

- `AccessDescription.Live` (the developer page): what is read from data as well (for example the role table, "now"; it can change).
- `AccessDescription.Static` (the static copy): only the rules written in code; no database is opened, the same input gives the same output.
- In an application without a policy the row says "everyone (the application has no access rule)", with a policy that declares nothing
  "unknown", for a `[SystemOnly]` command and a subscriber's reaction "system only".
- **Verified lines:** only the scenarios of a `Checked` runner give "Verified: {person} can run it / cannot run it" lines (a successful outcome
  and `Forbidden()`). If an example contradicts the declaration the book writes the contradiction ("Fix the access rule or the declaration").

The book is built only when the page is requested; nothing runs on the path of the application's requests.

## 8. The static copy

```bash
dotnet build -t:DeedworkBook
dotnet build -t:DeedworkBook -p:DeedworkBookPath=../book-out
```

- **Only when asked:** it never runs in an ordinary build. Debug and Release alike; skipped when its inputs (the application, the references
  copied to its output, `appsettings*.json`, the scenario records, the tool) did not change.
- **Who:** an executable project that references `Deedwork.Core` and `Deedwork.Core.Web.DevTools`; not a test project, a framework project or a
  build without the analyzers (`DeedworkAnalyzers=false`). Otherwise the target stops and says why.
- **Where:** `DeedworkBookPath` (default `deedwork-book` in the project folder; a relative path is relative to the project folder). It does not
  write under the application's web root (`wwwroot`) and fails instead: that folder is served, and publishing the book must be a deliberate
  decision.
- **What:** a folder per language (`tr/index.html`, `en/index.html`), a language chooser `index.html` at the root, a shared `book.css` and
  `icon.svg`. No script and no external resource, relative links: it opens from disk or is copied into a subfolder of a site. The copy's title
  is "Book · {the assembly's name}", with "generated: version X" under it (no time stamp and no date: the same input gives the same files). Access is
  `Static`; there are no links to the developer tools.
- **The examples** are read from the project folder's `deedwork-scenarios/` records (the tool is given the project folder as the content root).
- **Never published:** `deedwork-book/**` and `deedwork-scenarios/**` (and a custom `DeedworkBookPath`) are removed from `Content` and `None`.
- **No file is deleted:** the tool writes only its own files. Written again into the same folder with fewer languages, an old language folder
  stays (the root does not link to it); for a clean copy, empty the folder yourself. The tool works this way so that no data is lost if you give it the wrong folder.

### An example

[The sample application's book](/sample-book/en/) is the static copy of the framework's sample
application (course enrolment with its user and organization module), in English, made with the command under "One language" below.

### One language

The target writes every language of the application. For one language, run the tool directly with the application's
`deps.json` and `runtimeconfig.json` (the tool is `tools/model/Deedwork.Tools.dll` in the `Deedwork.Core` package):

```bash
dotnet exec --depsfile bin/Debug/net10.0/Shop.Web.deps.json --runtimeconfig bin/Debug/net10.0/Shop.Web.runtimeconfig.json \
  ~/.nuget/packages/deedwork.core/<version>/tools/model/Deedwork.Tools.dll \
  book bin/Debug/net10.0/Shop.Web.dll ../shop-book --language en --content-root .
```

- `--language <code>` (you can give it more than once): only these languages; a language the application does not have fails and names the
  application's languages.
- `--content-root <folder>`: the application folder the scenario records are read from; without it the working folder. The first output line
  names the root and the number of record files (`deedwork book: content root: …, record files: 2`): if the number is 0, the examples are being
  looked for in the wrong folder.
- `--timeout <seconds>` (default 300), and the application's own arguments after `--`.
- The application runs up to `Build()`; no server starts and no database is opened (code in `Program.cs` before `Build()` does run).

## 9. Personal data

The catalog carries only types and names. Scenario values are test values and **go into the repository with the record file and show in the
static copy**: do not put real personal data (a real name, e-mail or identity number) in a scenario; use made-up people. Secret fields
(`[Secret]`) are never written to the file.

## 10. Reviewing a change

When a person or a coding agent changes the application, review the change in these places as well as the code diff:

- **The scenario record's diff** (`deedwork-scenarios/*.json`, section 6): every added, changed or removed example shows there as given,
  when and then. If the scenarios changed and the record did not, the `RecordIsCurrent` test fails.
- **The diff of the book's summary files** (`deedwork-rules.json` and `deedwork-scenarios/access.json`; when the feature is on, section 11):
  a changed rule sentence, rule code or "Who can do it" line of an operation shows here. An access change nobody asked for (for example a
  list opened to everyone) is easiest to catch here.
- **The book of the changed version** (`/_deedwork/book`, or the static copy): open the chapters the change touches and read the order of
  the operations, "Who can do it", the rules marked "no example", "Requests in no chapter" and the warnings at the top. If you write the
  static copy compared with a base, its "What changed" section at the top gives the difference in plain sentences (section 11).

A rule marked "no example" has no verified example yet; a new request under "Requests in no chapter" is in no chapter of the book. Both
are questions for the change's author. For a change written by a coding agent: [Build with AI agents](/ai#reviewing-agent-output).

## 11. What changed

In a team where a coding agent writes the code, a person does not read the book from the start after every change; the first question is
"what changed since the last version?". The real worry is a change nobody asked for: the request was "raise the approval period to 5 days",
and the change also says "everyone can see the list of people". For this, the static copy can be written compared with a **base** (for
example `main`, or the tag of the last release): at the top of the copy, under the introduction, a "What changed since {base}" section says
in plain sentences how the rules, the access (who can do it), the operations and the examples differ.

### What it shows

- **Groups, in this order** (an empty group is not written): access, removed examples, reworded rules, removed and added rules, operations
  (added, removed, renamed), added examples, changed examples. The access and removed example groups are in the warning colour: they are the
  easiest to miss.
- **An access item** shows the operation's old and new "Who can do it" lines (the old one struck through). If the policy changed (for
  example the policy was removed and everyone can do everything), it is one item.
- **A rule item:** the sentence, the label and the code are compared separately; an item is written even if only one of them changed.
  Removed and added rules are one item per command.
- **An example item:** if the operation of a removed example has no example left that succeeds (the rest are all rejections), or no example
  at all, a note says so.
- **Links:** the section starts with the base line (the base and the short commit) and a count per group; "changes since {base}: N" in the
  copy's top line leads to the section (N is the number of items). In the detail of each changed column a "changed since {base}" tag leads
  back to the section.
- **Matching is not by the shown name:** it is by the operation type's full name, the rule's id (the declaring type and the member name) and
  the example's scenario class and title. A rule whose member was renamed (its code is the member's name by default) shows as "removed + added"; if its sentence is the same, a note says
  "the code was probably renamed". A change in the order of the examples gives no item.
- **Not compared:** who holds which role (it is data in the application's role settings, not code).
- **When nothing changed** the section is still written: "No changes: rules, access, operations and examples are the same."
- **Only in the static copy,** when a base is given. The developer page (`/_deedwork/book`) does not change; there is no work on the path
  of the application's requests.

### Turning it on

It is off by default. Turn it on in the project file:

```xml
<PropertyGroup>
  <DeedworkSummaryFiles>true</DeedworkSummaryFiles>
</PropertyGroup>
```

For the rules file, in every project with commands or rules (including the module's library); for the access file, in the host. You can
also write it once in the solution's `Directory.Build.props`: test projects and the framework's projects are always exempt, and a project
with no rules or commands is not asked for a rules file. It is off by default because a project with the feature on and no file does not
build; an application that upgrades the framework should not stop building by itself. After turning it on, write the files once (the
command below), review the diff and commit it.

### The two summary files

Both are committed: the base is these files and the scenario records as they are in git. A side benefit: a rules or access change also
shows in readable form in the diff of the pull request (section 10). The files are UTF-8, LF and sorted; the same code gives the same bytes.

- **The rules file:** `deedwork-rules.json` in the project folder, one per project. Every rule the assembly declares (id, code, sentence and
  the project's `texts.*.json` translations, label) and the rules of each command in the assembly. The getting started application's file:

```json
{
  "format": 1,
  "assembly": "GettingStarted",
  "translations": [],
  "rules": [
    {
      "id": "App.BookRules.Available",
      "code": "Available",
      "message": { "source": "Book is already on loan" },
      "label": null
    },
    {
      "id": "App.BookRules.Exists",
      "code": "Exists",
      "message": { "source": "Book not found" },
      "label": null
    }
  ],
  "commands": [
    {
      "type": "App.AddBook",
      "rules": []
    },
    {
      "type": "App.LendBook",
      "rules": [
        "App.BookRules.Available",
        "App.BookRules.Exists"
      ]
    }
  ]
}
```

- **The access file:** `deedwork-scenarios/access.json` in the host's folder (next to the scenario records; the book does not count it as an
  example, so the record of a test project named `access` would clash with this name, and the runner stops with a clear message). The
  application's languages (`languages`), the state of the policy (`policy`: `open` no policy or one that lets everyone through, `unknown`
  the policy does not declare, `declared` it declares), the lines that apply to every operation (`everything`) and the "Who can do it" lines
  of every command and query in the catalog (`requests`: the type's full name, the kind, the shown name), in every language. It is the
  `Static` declaration of section 7: no role table is written and no database is opened.

### Keeping them current: one command

```bash
dotnet build -p:DeedworkSummaryUpdate=true
```

Run it on the solution or the host: it writes the rules file of every project that has the feature on and the access file of the hosts.
Then review the diff and commit it with the change. In this command every project is built again once (because a property changed); an
ordinary build pays nothing. Do not edit the files by hand: the build compares them with the content it would write.

- **The rules file, `DW070`** (error): at the end of the build the file is compared with the expected content; the build stops if it is
  missing, stale (the message names the first differing rule or command) or not needed (the project has no rules and no commands). Line end
  differences (CRLF on Windows) do not count. It runs in every configuration. In the IDE it shows only in a full analysis; in a command line
  build always.
- **The access file, a tool in the host's build:** access is not known at build time (the policy and the contributions are set up at run
  time). After the host builds, the tool runs the application up to `Build()` (the static copy's path, section 8: no server starts and no
  database is opened; code before `Build()` does run), builds the lines in every language and compares them with the file. If the file is
  missing or different, the build fails, naming the first differing request in full. It runs only in an executable project that references
  `Deedwork.Core.Web.DevTools`. It is skipped when its inputs (the application, the references copied to its output, `appsettings*.json`,
  the tool, the file itself) did not change; when they did, it takes about a second.
- **The access file only in Debug:** in a Release or publish (`dotnet publish`) build it is not checked and not written; the build says so
  in one line. Why: the tool runs the lines of `Program.cs` before `Build()` with development settings, which should not happen in a release
  build (the same reason as for the model file). If CI's test build is Debug, the check runs there too.

### Comparing with a base

```bash
dotnet build -t:DeedworkBook -p:DeedworkBookSince=main
```

When you run the tool directly (section 8, "One language") the same option is `--since <ref>`. The base is anything git resolves to a
commit (a branch, a tag, a commit).

- **Both sides come from files:** the base is the summary files and the scenario records as they are in that commit; the current side is
  the files in the working tree (uncommitted changes included). Which rules files take part is found from the application's modules; the
  files of unrelated projects in the repository are ignored.
- **First, the access file is checked:** the current `access.json` is built again in all the application's languages and compared with the
  file; if it is stale or missing, the copy is not written and the message names the update command. `DW070` makes sure the rules files are
  current.
- **Other cases where the copy is not written** (with an error message): the base is not found (in a shallow clone, fetch that commit
  first), the content root is not in a git repository or git is missing, a file is in the format of a newer Deedwork, the same assembly has
  two rules files.
- **Partial adoption:** if the base has no summary files yet, only the examples are compared, from the scenario records, and the section
  says so. If the base has no access file, access and operations are not compared; if an assembly's rules file is on one side only, that
  assembly's rules are not compared; a note line says so. A module with commands but no rules file in the repository (it comes from a
  package, or `DeedworkSummaryFiles` is off for it): its rules are not compared and a note line says so; the rest is compared.
- **It runs every time:** with `DeedworkBookSince` the target runs even if its inputs did not change (the base may have moved); the next run
  without a base writes the plain copy again. Without a base the copy is the same as before.
- **Git is used only in the tool;** the application and the developer page do not touch git.

### Known limits

- The "Who can do it" lines of two requests with the same short name (the same class name in different namespaces) cannot be told apart:
  both get the same lines.
- A rule translation that is only in the host's `texts.*.json` does not show in the module's rules file; "What changed" shows the rule's
  source text in that language.
- `DW070` shows in the IDE only in a full analysis.
- The rules of a module with no rules file in the repository are not compared (a note line says so).
- A generic command does not go into the rules file.
