# Changelog

Release notes for the framework, newest first. Each release has: **Changed** (visible to consumers; breaking changes are marked), **New**, **Fixed**,
**Schema** (changes to the framework's tables that need a migration, and a data step where needed), **Internal**. All packages are released with a single version.

## v0.102.0 — the screens' decisions in the new `Deedwork.Ui` package; a test kit for renderers; the design skill (not released yet) {#v0-102-0}

**Upgrading:** an application that uses Core.Web raises the package version; `Deedwork.Ui` comes along by itself. Code that writes short
names compiles unchanged: `global using Deedwork.Ui` comes with the package's `buildTransitive/Deedwork.Ui.targets` file (to turn it off,
`<DeedworkUiGlobalUsing>false</DeedworkUiGlobalUsing>`). That import also brings general names such as `Runner`, `CommandResult`,
`Versions`, `Bound`, `TextCache`, `TaskSteps`, `ScreenNames`, `PickArgs` and `Ui*`: if a namespace the application imports with `using` has
a type of the same name, the short name becomes ambiguous (CS0104); the fix is the full name, an alias or turning the import off. A type
in the application's own namespace still comes first. A full name `Deedwork.Core.Web.X` becomes `Deedwork.Ui.X`, and an add-on compiled
against the old version is recompiled. `FlowState`'s former constants and `MenuListModel.Url` are C# 14 extension properties: C# 14 is the
net10.0 default; a project whose `LangVersion` is 13 or lower cannot compile them (CS9260; `ViewModel.Url(…)` is an extension method and
compiles with the older language version too). `FlowState` constants used where a `const` is needed (`case`, an attribute, a default parameter) are no longer constants;
copy the value into your own constant or write `if` instead of `case`. For `ViewModel.Url` and `MenuListModel.Url`, reference
`Deedwork.Core.Web`. Code that renders the flow page itself writes the trigger from `Screen.ButtonTriggers` and `Screen.RowTriggers`; a
client that reads an operator decision's status from the text looks at the rejection code (`AllowedStatus`). With
`TreatWarningsAsErrors` on, the obsolete `ReadDbSettings` gives CS0618: `using Deedwork.Core.Http;` and `ReadDatabaseSettings`. DW043's
new errors and startup now stopping on a faulty event can stop an application that built or started yesterday. Details in the
"breaking" items below.
- **Changed (breaking; new package `Deedwork.Ui`, the screens' decisions):** the screens' decisions (authorization, status code, what is shown,
  the place after success) moved to the new `Deedwork.Ui` package, which knows no addresses or HTML; `Deedwork.Core.Web` is its first renderer
  (htmx + Razor) and brings the package along. Behaviour is the same: addresses, pages, headers, status codes and memory budgets did not change.
  - **Moved public types** (namespace `Deedwork.Core.Web` → `Deedwork.Ui`, same names): `Chunk`, `Display`, `FlowState`, `Rows`,
    `ScreenAccess`, `ScreenModels`, `ScreenSlot`, `WebTexts`. In a project that references Core.Web the `Deedwork.Ui` namespace comes with the
    package's `global using`: code that writes the short name compiles unchanged; code that writes the full name (`Deedwork.Core.Web.WebTexts`)
    or a `using X = Deedwork.Core.Web.…` alias writes the new namespace. Component properties that carry these types (`ListPage.Rows`,
    `PickOptions.Chunk`, `UserFlowPage.State` …), `Overrides.For` and `Deedwork.Messaging.Web`'s `StuckWorkScreen` (`Rows`, its constructor and `Deconstruct`) now use the new type.
    Core.Web's generated text index (`DeedworkTextIndex_Deedwork_Core_Web`) moved to Ui; an add-on compiled against the old version is
    recompiled.
  - **Constants became static properties:** `FlowState.ValuePrefix`, `InputPrefix`, `Trigger`, `Choice`, `SeenPrefix`, `PrefilledPrefix`,
    `Header`, `RunKey` are no longer `const` but C# 14 static extension properties of `FlowState` (`FlowStateWire`, Core.Web). Reads such as
    `FlowState.Header` compile unchanged; places that need a `const` (`case`, an attribute, a default parameter) do not.
    `FlowState.Read(…, HttpRequest, …)`, `Url`, `Hidden` and `ScreenModels.Of(HttpContext)`/`Language(HttpContext)` became extension members
    (the same call).
  - **What breaks:** binary (an add-on compiled against the old version gets `TypeLoadException`/`MissingMethodException`; recompile it),
    source that writes full names, flow constants used as constant expressions. Package validation passes them with Core.Web's and
    Messaging.Web's `CompatibilitySuppressions.xml`; the files are deleted when the baseline moves to this version.
- **New (`Deedwork.Ui`):** another renderer (JSON, another template) calls the same decisions without addresses: `ScreenCalls<TRenderer>`
  (one per request), `IScreenRenderer`, `ScreenView`, `UiTarget`, `UiCall`, `UiFormContext`, `IUiValues`, `AddDeedworkUi` and
  `AddDeedworkScreenRenderer<T>`, the startup check `UiStartup.Check<T>`. The refresh settings stay in `DeedworkScreenOptions`; they are passed
  to the decisions' settings (`DeedworkUiOptions`) at startup.
- **New (`Deedwork.Ui`, the screens' decisions in rule classes):** the decisions the screens made in Razor components until now (which
  columns and fields are shown, which record a row links to, how a field is entered, the "required fields" note, a secret field's value, a
  task step's name and button, a flow screen's Back, Cancel and forward buttons, a picker's empty text, the order of tasks in the navigation,
  refusal texts) moved to static rules without addresses: new `TableRules`, `FormRules`, `TaskRules`; extended `ScreenRules` and
  `FlowRules`; new types `UiInputKind`, `UiProcess`, `UiError` and `FormRules.Masked`. Another renderer takes the same decisions from the
  same code. `Deedwork.Core.Web`'s components call these rules; the drawn HTML is byte for byte the same, and the component parameters and
  Core.Web's public surface did not change. `ScreenRules.ShowsAction` accepts a null record (without a record the condition is not checked).
- **New (`Deedwork.Ui`, view data):** another renderer (a JSON API, another template) gets a screen's view as data, without addresses or
  HTML: `UiViewData.Of(view, services, hasSignInPage)` returns a closed record for each `ScreenView` kind (base `UiView`, 22 kind records,
  shared parts; the flow choices' record is `UiFlowChoices`, its JSON kind `FlowOptions`); `UiViewData.Navigation` gives a full page's
  navigation (the permissions must be loaded by a `ScreenCalls` call first, otherwise it throws), `UiViewData.Texts` the renderer's fixed
  texts (`UiTexts`, in the request's language). `UiViewJson` writes source-generated JSON (`kind` first; no reflection). The data holds no model
  object and no value of a `[Secret]` field or a `[Hidden]` column; a place is a `UiTargetData`, not an address. The data is built only when
  asked for: Core.Web's requests pay nothing, and `Of`, `Navigation` and `Texts` go neither to the gate nor to the database.
- **Fixed (a flow list's empty text):** an empty flow list screen whose title was given as empty showed the named "no records" text with
  an empty name (it started with a colon); it now shows the general "no records" text, like a table (the decision is in
  `TableRules.EmptyText`, the same in both places).
- **Fixed (a text key with a slash, `Deedwork.Core.Web`):** the address of a record whose key is text (`IId<X, string>`) writes the key with
  `Uri.EscapeDataString` ("a/b" becomes `/code/a%2Fb`); the server decodes the path but leaves `%2F` as it is, and decodes `%252F` to
  `%2F`. Because the key was read from the route value, the record "a/b" was not found, and if another record's key was literally "a%2Fb",
  both links opened that record. The record page, its tabs and its self-refreshing fragment now decode the key once from the request's raw
  target, and the sign-in return address stays as it was asked. A request whose key has no `%` does no extra work and allocates nothing more.
  Without a raw target (TestServer) `%2F` is read as a slash. The API reads keys from the query and was not affected.
- **New (`Deedwork.Ui.Testing`, a test kit for anyone writing a screen renderer; the 24th package):** 26 renderer-independent checks measure
  that a renderer keeps its promises (409 on a version conflict, 400 on an unverified submission, the return address stays inside the
  application, a flow response is not stored, the request's language, 403 and 503 are passed on, flow buttons are bound by name, an unknown
  button is rejected; invalid input is 400 with the field's error, a rule's refusal is 422 with its message, success shows its result, a
  form reopened from an action is fresh, a picker searches, Back in a task and in a flow keeps what was typed, a reload keeps the flow's
  state, a secret field's value never comes back in a response, Cancel leaves the flow, an unknown place is 404, a confirmation screen shows
  its summary and gives 409 on a version conflict). The renderer's author writes the driver interface (`IRendererDriver`: open a page, open
  a form, submit, search in a picker, reopen a page; the drawn page is `DriverPage`, its fields `DriverField`; its abilities in
  `DriverAbilities`) for their renderer and derives a test class from `RendererTheories`; a check that needs something the renderer cannot
  do is skipped with a reason. The checks run on a small trial application inside the kit (shelves, three flows and a task:
  `AddDeedworkRendererTrial`, `TrialDbContext`, the names in `TrialNames`). The kit does not reference ASP.NET (Ui and xUnit v3).
  `Deedwork.Core.Web` and the repository's sample single-page renderer pass the same 26 checks; that each check catches something
  is measured in the repository with breakages put in front of both renderers (26 on Core.Web, 25 on the sample). The invalid-input
  check's empty task step is set up with two shelves: a required picker's only option comes checked, so in a real browser the step could
  not be sent empty.
- **Changed (breaking, narrow; the database settings reader moved to `Deedwork.Core.Http`):** the new name and place is
  `Deedwork.Core.Http.DatabaseSettingsExtensions.ReadDatabaseSettings(builder, defaultPath)`; a host without Core.Web can read the database
  settings too. Behaviour is the same: `Db:Reset` only in development, in another environment startup stops; without `Db:Schema`
  migrations are applied (`Apply`) in development and only verified (`Verify`) elsewhere; an unknown value stops startup. Core.Web's
  `builder.ReadDbSettings(…)` stays as an obsolete (`[Obsolete]`) one-line forwarder and is removed in a later release. In an application
  with `TreatWarningsAsErrors` on, the old name gives error CS0618; the fix is to switch to the new name (`using Deedwork.Core.Http;` and
  `builder.ReadDatabaseSettings(…)`, one line).
- **New (`Deedwork.Core.Http`, reading the record key from the address):** `RequestAddress.KeyInAddress(http, routed, fromEnd)` decodes the
  record key in the address's path once from the request's raw target (the rule of the slash-key fix above). Another screen package does not
  write the rule again: Core.Web and the sample single-page renderer call it. A request whose key has no `%` does no extra work and allocates
  nothing more.
- **Changed (breaking; the addresses of screen models moved to Core.Web):** the core does not know addresses, the screen package (renderer)
  defines them. `ViewModel.Url(EntityModel)` and `MenuListModel.Url` left `Deedwork.Core`; they are in `Deedwork.Core.Web` with the same name, as C# 14 extension members in the `Deedwork.Core` namespace (`ViewModelUrls`, `MenuListModelUrls`).
  Code that writes `using Deedwork.Core` and references Core.Web (custom layouts, menus, tests) compiles unchanged. What breaks:
  - **binary:** code compiled against the old version (for example a compiled add-on) gets `MissingMethodException` when it calls these
    members; recompile it;
  - **source:** code that references only `Deedwork.Core` (not Core.Web) does not find the members (CS1061);
  - **`MenuListModel.ToString`** no longer writes `Url` (it is not a property of the record);
  - with another package that defines an extension member of the same name in the same namespace the call is ambiguous (CS0121).
- **New (core members opened for screen packages):** so that another screen package and add-ons do not rewrite the framework's rules,
  these internal members of the core are public: `TextValues.Supports`, `TextValues.Parse` and the read error
  texts `WholeNumberKey`, `NumberKey`, `DateKey`, `ChoiceKey`, `IdKey`; `SeenVersions.Scope`; `FreshReads.Begin`; `Unavailability.Is` (stays
  hidden in IntelliSense); `FieldModel.TitleExplicit`; `FieldChecks.RequiredMessageKey`; `IScreenModels`; `ModuleNames.Display`;
  `StoredTexts.Show`. The other members of these types stay internal.
- **New (DW086, warning):** when application code calls `SeenVersions.Scope` or `FreshReads.Begin` (or takes it as a method group), a warning:
  the screen opens both for the user; called from the application they can disable or mislead the 409 protection, or make reads skip the
  cache. Framework and test projects are exempt; someone writing their own screen package suppresses with `#pragma warning disable DW086` and
  writes the reason.
- **Internal:** the core gives no internal access (`InternalsVisibleTo`) to `Deedwork.Core.Web` and `Deedwork.Messaging.Web`: after the members
  were opened the remaining use was measured, zero. Package validation passes the known breaking change before release (the two members above)
  with a justified suppression file (the core's `CompatibilitySuppressions.xml`); the file is deleted when the baseline moves to a released
  version.
- **Changed (breaking, narrow; the status name of an operator decision):** in stuck work, a decision that is not allowed (for example
  "mark as sent" a second time) now gives the status in the `AllowedStatus` rejection by its name in the request's language, not by the raw
  ASCII value: in English "Not possible in this state (sent)", in Turkish the status's Turkish name (before, "(sent)" in both languages). The text is
  built at the source, with the rejection's translatable value: the screen and the API give the same text. The API's `values.status` is now
  the status's name in the request's language too (before, the ASCII value); a client that wants to tell the status apart looks at the
  rejection code (`AllowedStatus`). The rule's code and template are the same.
- **Changed (breaking; a flow's buttons and row commands by name):** a flow screen's button and row
  command are submitted by name, not by position: the `__trigger` value is `button:{command name}.{target screen}` instead of `button:{n}`
  (`button:{target screen}` for a button that runs no command) and `row:{command name}:{the row's id}` instead of `row:{n}:{the row's id}` (the command name is the
  type's short name). The name comes from the definition; flow definitions do not change. If a version with a different button order is released
  while a page is open, the pressed button still runs. An override component that draws the flow page itself writes the value from
  `Screen.ButtonTriggers[i]` and `Screen.RowTriggers[i] + id` (two new properties of `UserFlowScreenModel`, computed once from the table's row,
  no work per request). A row command's response with a 100-row list allocates ~3.5 KB more because of the longer value; its budget rose by
  that much; the other budgets did not change.
- **New behavior (an unknown trigger in a flow is a 400):** a trigger the flow screen has no counterpart for (an unknown value, the old
  `button:0`, `cancel`/`back` where the screen has no cancel or back edge, a row command without an id `row:{command name}:`) is unreadable input:
  the screen's submission (command, filter, choice) does not run, the typed values are kept and the same screen is drawn again with 400 and
  "the page information is broken"; nothing is logged. Before, it silently counted as the screen's own submission. In a list whose row key is
  not an id type the row button draws an empty id: that button now returns 400 too.
- **Changed (breaking, narrow; DW043's new errors):** two buttons on a screen giving the same name (the same command and the same target) or two row commands running the
  same command are a build error (they cannot be told apart); the flow is not generated. No new diagnostic id.
- **New (startup check, `Deedwork.Ui`):** `UiStartup.Check<T>` also asks for the access sessions' registration (`IAccessSessions`); if it is
  missing, startup stops saying what to do (before, the first request failed). It does not fire with Core.Web (`AddDeedworkScreens` registers
  the session source).
- **Fixed (a task with a secret field):** in a multi-step task (`[Task]`) whose command has a `[Secret]` field (a password), the confirmation
  step showed the secret value as plain text in its summary, and its form carried it as an empty hidden field, so the submit lost it (the task
  could not be completed from the screen; for example the sample Auth's "Change password" task). Such a task now has no confirmation step: its
  last step is the form step, which submits the command directly; the earlier steps' values are fixed fields, the secret field is edited, and
  its value is never written back in any response. `CommandModel.Steps` of such a task does not end with `confirm`; a custom task page that
  reads the steps (`{Command}Task`, `AppTaskPage`) must treat the last step as the form step. As a last safeguard the confirmation summary shows
  a secret field as "••••", as the flow page does. Tasks without a secret field did not change.
- **Fixed (a flow's row button):** on a list screen, a row's command (such as "Archive") wrote the row's id in place of the value carried
  under the same key (for example the record chosen on an earlier choose screen) and then deleted the key: the address lost the choice and
  "Continue" sent the flow back to its start. Now the earlier value is put back after the command (the key is deleted only if there was no
  value); no extra allocation.
- **Fixed (the sample's sign in and register, htmx):** when a connected service did not answer, the sign in and register forms sent with
  htmx returned 400 (the plain form 503); now both return 503 (like the framework's screens).
- **Internal (memory allocated while handling messages):** the behavior is the same; only the memory allocated per request or message went
  down (measured in Release, macOS):
  - The HTTP incoming message endpoint (and the webhook endpoint): the body is read straight into its own array at the declared length (the
    16 KB read buffer opened for every request and the copy are gone; a body with no declared length, or longer than declared, is read in
    pooled chunks, with the same limit on every path), and the envelope is parsed from the bytes without turning the body into text first
    (bytes that are not UTF-8 take the text path as before: an invalid sequence becomes U+FFFD). The endpoint's share per request:
    19,360 → 1,808 bytes.
  - An incoming notice (the gate and the ready-made handler): the receipt query, which runs twice per notice, became a compiled query (the
    technique of the core's hot queries; 22,336 → 10,896 bytes per query) and captures two fields of the envelope instead of the envelope; the
    identity object of a system identity (`ClaimsPrincipal`) is built only when it is read (once per scope, the same object on every read; the
    single gate's system identity check and the event record's "who caused it" now read the name without building it); the list of listening
    subscribers is built once at startup; the permission check has no LINQ. Total allocation per notice: 122,904 → 96,112 bytes (database work
    included); the framework's share above a reference that does the same database work directly: ~4.7 KB → 2,056 bytes.
  - Local delivery (a notice between modules): 2,016 → 1,272 bytes per send (the identity object saving; the same scope is used on the inbox's
    and the batch's paths that run with a system identity, which were not measured separately).
  - The budget tests went down to the new values; the notice test's reference is now compiled and parameterized like the handler's query
    (before, it was LINQ with the sender and the source as constants, and the framework's share looked ~0.6 KB larger per query); the compiled
    query has its own relative test. Four lines of the coupling baseline went down (no new line).
  - The inbox processor's loop: the round's query (the open rows that are due; once per round, including the variant filtered to one
    subscriber for follow-up work) 21,520 instead of 38,032 bytes, and the "was it processed" read 12,208 instead of 25,384 bytes, both compiled
    queries (the SQL is the same: the filter carries the open statuses, the partial index is chosen). The lease and writing the result are bulk
    updates (`ExecuteUpdate`): EF Core 10 cannot turn them into a compiled query, so they stay LINQ (the lease is 34,080 bytes per message).
    Two new relative tests: an empty round allocates at most 2 KB more than running the same compiled query directly (going back to LINQ
    makes a ~18 KB difference), and the status read allocates at least 8 KB less than its LINQ form.
- **Changed (breaking, narrow; the event check in every assembly: when modules in separate projects share one context):** whether events fit the EF model (for example an event that
  creates a record the context does not map) was checked only in the assembly given to `UseDeedworkModel`. A context in a data project cannot
  name the module assemblies, so a module's faulty event passed the startup and failed only when first emitted. Now the startup (and, without
  a host, the pipeline's first build) checks the events of every assembly given to `AddDeedworkCore` against the model of the contexts its
  handlers use; in an assembly that uses several contexts an event is reported if it fits none of them. In a deferred setup
  (`UseDeedworkConventions`) a second `UseDeedworkModel` call no longer overwrites the first one's assembly and options: the assemblies add up,
  and an option is on if any call turns it on (`TrailIndexes`; before, the last call's value held: if an earlier call turned it on and the last
  did not, the transaction chain tables and indexes enter the model, the EF model changes and a migration is needed). A single-assembly application is unchanged; no extra work per command (about
  3 ms at startup in the League test app, with the model cached).
- **New (skill `deedwork-design`):** the boundary decision before code: the rules that must hold together, the transaction boundary, one
  context or separate contexts, modules and projects; the layout of module projects sharing one context (the decision method a module
  exposes, one `Decision.Emit`, why a nested command is not the answer, the architecture test of the module boundary). Its output is one
  document, `Features/<Name>.spec.md`, with five fixed headings (Business Context, Functional Requirements, Validation Rules, Technical
  constraints, Output), open questions and no code before approval. The messaging skill
  and page say that they describe the separate-context layout.
- **New (skill `deedwork-feature`, the current user):** how a handler gets the signed-in user: it takes `ICurrentUser` and passes
  `user.Id` to the rule as a value; the event log already records who caused each event, so an event field is only for business data;
  a null `Id` for a visitor and under a system identity, the batch item's person, `TestUsers` in tests. A compiled example (borrow a book,
  "my loans") and the don'ts: no permission check in a handler, no `HttpContext` in a handler, a cached query that depends on the person
  varies by it (`DW013`). The caching and testing skills link to it.
- **Fixed (docs, record ownership; skill `deedwork-feature`, [Common mistakes and good practices](/best-practices) section 3, the
  `ICurrentUser` doc comment):** "may this person touch this record?" is authorization and is written in the policy (for a command
  `AccessStage.Records`; for a query the handler's filter or `VaryBy`); when the person is business data, the handler gives `user.Id` to the
  rule as a value. The default `AllowAll` has no ownership check. No behavior change.
- **Fixed (skills `deedwork-design` and `deedwork-feature`; plugin 0.102.0):** the decision method in the design skill's example
  (`Stocks.Reserve`), called line by line, read the same item's old stock (events apply after the decision: 6 + 7 was accepted against a
  stock of 10). It now takes every line in one call, sums them per item and returns at most one event per item; the skill says "called
  once per command". The skill also states: the catalog does not list an event created in another project's decision method, nor a rule
  passed through a variable; the startup check of module events comes with 0.102.0 (on the earlier version, run every command of every
  module once in a test); modules sharing one context publish under one module name (a module split off later changes its message type
  names); separate contexts on one database were tried on PostgreSQL with a schema per context; open questions are a paragraph starting
  with `Open questions:` at the end of `## Output:` (no sixth heading); a decision method that decides on absence or a count guards it
  with `DependsOn(id)` (the tag moves with every event that carries that id, whichever command wrote it; verified by a test, and
  `deedwork-feature` says so too). `deedwork-feature` said "nested commands are refused": an inner command run through the gate is written
  in its own transaction, and is refused only in the unit of an incoming message or a batch item; calling another handler directly does
  not build (`DW061`). No framework behavior change.

## v0.101.0 — the request budget; fixes for a connection lost during commit and for the circuit breaker (released) {#v0-101-0}

- **New (request budget):** a total time for the outside reads of a gate call: the setting `Deedwork:RequestBudget`
  and the reserve `Deedwork:RequestBudgetReserve` (default `0.25`), for a single command or query `[RequestBudget(seconds)]` (build error DW085:
  on a notice, on a type that is not a command or query, on a `[SystemOnly]` command, with a value that is not greater than zero). The clock
  starts when the call enters the gate; no outside read starts after the work deadline, an attempt's wait is shortened to the deadline, and a
  retry is made only if it fits whole; the result is today's "did not answer" (`Unavailable`, 503), with the new telemetry reason `budget`
  (external source telemetry version 1.1.0) and the logs 8002 and 8003. Database reads, saving and the commit are not cut; background work
  gets no budget; in the cache, if the leader's read is cut by its budget, the joined request reads by itself. Off by default; while it is off
  the allocations of the gate and of outside reads are the same. Details: [External data sources](/external-sources).
- **Fix (the external source's circuit breaker):** in the half-open state, when the read that took the trial permit ended because the limit
  was full or the caller gave up, Polly counted it as a success and closed the circuit: traffic came back before the source had recovered. Now
  in the half-open state every outcome other than success counts as a failure and the circuit stays open; only a successful attempt closes it.
- **Fix:** if the database commit itself ends with a timeout or cancellation exception, the single gate no longer answers "unavailable, retry"
  (`Unavailable`, 503): whether the command was written is unknown (the commit may have gone through and only the reply was lost), and a client
  that retried could open a second record. The error goes to the caller as "whether it was written is unknown" (`InvalidOperationException`, with
  the original error inside; 500 on the screen and in the API). A timeout before the commit rolls the transaction back, and `Unavailable` stays.
  The PostgreSQL and SQLite drivers wrap these exceptions in their own error types at commit (a real connection loss already gave 500; test
  `CommitConnectionLossTests`, on PostgreSQL by ending the session on the server); the gap was other drivers and the application's own database
  hooks. No extra work on a successful command (budgets unchanged).
- **Internal:** large methods were split, with the same behavior: the messaging steps of the operation chain (reading, building the steps,
  the audit links), the handlers of the screen, user flow and developer tools endpoints are named methods (a flow submit goes to a
  separate handler per trigger), and the startup builders of the screen model, the id model, the static checks and the cache type check.
  17 lines left the complexity and coupling baseline. The ASP.NET display name of a screen endpoint now ends with the handler's name
  (e.g. `… => ListRoute`); the address, the binding and the OpenAPI document did not change.

## v0.100.0 — events declare their effect in their type; part, member and document record markers; the code layout page (released) {#v0-100-0}

- **Changed (breaking, broad; an event's effect through interfaces):** every concrete event says in its type what it does to records:
  `ICreates<T>` (the framework calls `Create()` once and adds the new record it returns), `IChanges<T1>`, `IChanges<T1,T2>` or
  `IChanges<T1,T2,T3>` (the framework loads the records by the ids the event carries and calls `Apply` once) or `IChangesNothing` (the
  event is only written to the event log). An event that both creates and changes carries both
  (`ItemAdded : ICreates<CartLine>, IChanges<Cart, Product>`); a part shows in the list too (`IChanges<KitOrder, KitLine>`). `Apply` is now
  an instance method of the interface, not `static`; the framework no longer looks the effect method up by name and calls it directly
  through a caller built once per event type (allocation per event is unchanged). Only an abstract base event implements `IEvent`
  directly. There is no transition period and every event declaration changes; the code fix does it for you (see "Upgrading" below). New
  build errors: **DW071** (a public method in the shape of an effect, that is taking only records or parts or returning a record without
  parameters, does not implement an effect interface, so the framework never calls it), **DW072** (more than one `ICreates` or more than
  one `IChanges`), **DW073** (the interface's type argument is not a record or a part: a string, a collection, a system type,
  `[Keyless]`), **DW074** (a concrete event does not declare its effect, or `IChangesNothing` is combined with an effect interface). Error
  texts and the event catalog name the interfaces; cache eviction reads an event's effect from the interfaces too.
- **Upgrading (in order, when an application moves from 0.99.1 to 0.100.0):**
  1. Upgrade every Deedwork package to 0.100.0.
  2. Convert the events: `dotnet format analyzers <solution> --diagnostics DW071 DW074 --severity error` (also one click in the IDE). It
     declares the effect with an interface, removes `static`, and adds `IChangesNothing` to an event without an effect.
  3. Turn code that calls a static `Apply` through the class name (`PaymentReleased.Apply(p)`) into a call on an event instance.
  4. Fix an `Apply` that takes more than three records or parts (DW071, "at most three") by splitting the event.
  5. On an event with a public helper method in the shape of an effect (taking only records or parts; DW071), make the helper non-public.
  6. Put `[Part]` on a part defined only through fluent configuration (not needed with an EF attribute or `[PartKey]`); for a part from
     another assembly, put `[Parts(typeof(T))]` on the context class.
  7. Write `ValueGeneratedOnAdd()` on a part key whose value you want the database to generate.
  8. Give an event that carries a record or a part in a field a small data type (DW075).
  9. Move code that builds a new root record inside `Apply` into `Create()` of a separate event (DW076).
  10. Rebuild every module with the new analyzers, including shared assemblies that only hold events: an event assembly built with the
      old rules or without the analyzers (`DeedworkAnalyzers=false`) now stops startup.
  11. A loop that produces events over an `Enumerable.Range` whose count comes from the command's input now raises DW012 (the same rule
      as `for`): take the count from a command field with `[Max(n)]` (`Enumerable.Range(0, cmd.Count)`), or split the command.
- **Changed (breaking, narrow; `Apply` takes at most three):** `Apply` takes at most three records or parts (there was no limit before);
  more raises DW071 ("at most three") and the event is split. This form has no code fix.
- **Changed (breaking, narrow; the part marker):** a part is now recognised in one of these ways: `[Part]` (on a class or a `struct`),
  EF's `[Owned]` or `[ComplexType]` attribute, a type with a `[PartKey]` member, or the context class's `[Parts(typeof(T))]` list. An
  application that defines a part only through fluent configuration gets a startup error asking to mark the type `[Part]`; startup also
  stops if a type marked `[Part]` or `[Parts]` is mapped as a root record in the EF model (while the model is built, once per type). The
  gain: for a fluently configured part, an event whose `Create` returns a part or whose `Apply` takes a part on its own (DW009) is now
  caught at build time instead of at startup.
- **Changed (breaking, narrow; the value of a part key):** the application now gives the value of a part key written in the class (in a
  separate table, a `long` or `Guid` key chosen by EF's naming convention counted as generated by the database; when the application gave
  the value, adding a row to an existing document record failed with a false conflict that retrying did not fix). Explicit configuration
  (`ValueGeneratedOnAdd()`) and the `[DatabaseGenerated]` attribute are kept; EF's hidden (shadow) key and the owner's key are not touched.
  The setting is applied by an EF convention while the model is built, so PostgreSQL sets no identity column for such a key. An
  application that relied on the database generating the key without saying so must write `ValueGeneratedOnAdd()`; otherwise two rows
  collide on the same empty key. If the database generated such a key before (an identity column on PostgreSQL), the model's migration
  changes: either write `ValueGeneratedOnAdd()` (no migration needed) or add a new migration.
- **Changed (breaking, narrow; an event cannot carry a record's object):** new error **DW075**: the type of an event's field cannot be a
  record or a part, or a collection of them (array, `List<T>`, `IReadOnlyList<T>`, `IEnumerable<T>`; `Nullable` is unwrapped). Why: when
  the event and the record shared one object, the event log stored the object as it was after the effects ran (a later event in the same
  command set a line's quantity to 9, and the first event showed 9 instead of 2 in the log). The remedy is a small data type for the event.
- **Changed (breaking, narrow; a new root record only from `Create`):** new error **DW076**: a `new` of a root record type in the body of
  `Apply` (lambdas inside included). A new root record comes only from `Create()` of `ICreates<T>`; `Apply` does not create a new root
  record. What was rejected at run time now stops the build; the run-time "does not exist" text says the same sentence and the remedy.
- **Changed (breaking, narrow; assemblies built with old rules):** the generated table records the rules version. The startup check now
  also checks the assemblies of the registered commands' events (a shared assembly that only holds events included): an assembly built
  without the analyzers stops startup with the existing text, one built with an old rules version (0.99.1 or earlier) with "rebuild it with
  the new version"; the messaging package's startup check does the same. Without a host, the last safeguard is at run time: a concrete
  event without an effect interface stops with an error giving the same remedy when it is first used (once per event type), instead of
  being recorded silently without changing its record.
- **Changed (breaking, narrow; DW012 and `Enumerable.Range`):** an `Enumerable.Range` whose count comes from the command's input (an
  expression inside the argument included, such as `cmd.N + 1`) now counts as input; a loop that produces events over it with `foreach`,
  `Select` or `SelectMany` raises DW012 (it raised no warning before). DW012 is a warning; it breaks a build that treats warnings as errors.
- **Changed (the version rises only on a real difference):** a part list rebuilt without changes no longer raises the record's version:
  a deleted + added pair with the same values and a "modified" part whose values stayed the same are dropped; saving and record-level
  authorization see the same result. So a concurrent command that read the same draft (for example, issuing the invoice) no longer
  conflicts for nothing. In a list stored as JSON a change of order alone is a change (version +1); in a separate table the order is not
  stored, so it is not. The "the record you read did not change in between" guarantee stays as it was.
- **Changed (DW008 accepts a mapping `Select`):** DW008 (off by default) accepts a `Select` that maps the event's list field by field:
  `x.Lines = Lines.Select(l => new T { … }).ToList()` and the `[.. Lines.Select(…)]` form; the lambda is only an object initializer and
  each value is a member of the lambda's parameter or a constant. `Where`, calculations, conditions and method calls still raise DW008.
- **Changed (DW012 and `[Max(n)]`):** a `for` loop bounded by a command count field with `[Max(n)]` and `Enumerable.Range(A, cmd.P)` count
  as at most `n` rounds; if the total with the other events written explicitly in the same method stays within the limit, DW012 stays
  silent. The warning for `foreach` and `Select` over an input list is unchanged.
- **Changed (events in reverse order):** when a decision changes a record with an event that comes before the event that creates it, the
  error now says so plainly: "the event that creates it comes after this event; emit the events in the order things happen". Nothing is
  written; the successful path does no extra work. The documentation's "must exist at the end of the transaction" now matches the code:
  the record must exist as soon as the event is applied.
- **Changed (checks removed):** the unused-parameter suppressor DWS001 is gone (IDE0060 does not fire on an interface implementation).
  DW028's "more than one `Apply` or `Create`" clause moved to DW072, and its "`Create` with parameters or without a returned object"
  clause to the compiler's own error; its `[OutsideEvents]` clauses read the interface's type arguments. An event whose `Apply` takes a
  value-type part (`struct`) is stopped by the compiler instead of at startup (the interface's `class` constraint).
- **Changed (sample event names):** an event's name starts with its root record: three events of the framework's test application were
  renamed (`KitLineAdded` → `KitOrderLineAdded`, `KitLineQuantityChanged` → `KitOrderLineQuantityChanged`, `KitLineRemoved` →
  `KitOrderLineRemoved`); the Reference's examples show `KitOrderLineQuantityChanged` and `KitOrderLineRemoved`. Command names did not
  change.
- **Changed (EF Core dependency):** the `Deedwork.Core` package depends on `Microsoft.EntityFrameworkCore` and
  `Microsoft.EntityFrameworkCore.Relational` with the range `[10.0.16, 11.0)`: the core uses EF's internal API, and the range is not opened
  before EF Core 11 has been tried.
- **Changed (dependencies, security):** the .NET packages (EF Core, Microsoft.Extensions.*, the ASP.NET Core packages, the `dotnet-ef`
  tool) 10.0.15 → 10.0.16 and SDK 10.0.405: 10.0.16 fixes the denial-of-service vulnerability in ASP.NET Core (CVE-2026-136581, moderate).
  An application using the framework's packages gets at least 10.0.16 of these packages; run the application on the ASP.NET Core runtime
  10.0.16 or later. The Auth.Web sample pulls JwtBearer's indirect dependency `Microsoft.Bcl.Cryptography` up to 10.0.16 with a direct
  reference (CVE-2026-128145, high; the framework's packages do not depend on it).
- **Changed (`Deedwork.Core.Testing`, the "the database generates no value" check):** `StoreGenerated.In` no longer lists the provider's
  identity setting separately (it does not look at the setting's name); a provider puts that setting only on a property marked "generated
  on add", and that mark is already a finding. `StoreGenerated.ColumnDefaults` now also finds a PostgreSQL identity column
  (`table.column = identity`) and a SQLite AUTOINCREMENT table (`table = AUTOINCREMENT`); it recognizes the provider through the provider's
  own API.
- **New (document record):** `[Document]` makes a record a document record: its content does not change once created. New error
  **DW077**: `Apply` cannot write a field without `[DocumentState]` of a document record (or of its part, or of its member): assignment,
  compound assignment, `++`, an indexer, `Add`, `Remove` or `Clear` on a part list; a `[DocumentState]` field (such as the payment
  status) and `Create` are free. A correction is a new document record. A build that does not use `[Document]` does not pay for this
  check. Limit: with DW008 off, an assignment inside a helper method that `Apply` calls is not seen.
- **New (member record):** `[MemberOf<TOwner>]` makes a record with its own id a member of a root record (for example a cart line:
  `[MemberOf<Cart>]`). The owner is found from the member's single field of the owner's id type; with two such fields the marker names it
  (`[MemberOf<Cart>(nameof(CartId))]`). The owner's version rises once per command on save when a member is added, really changed or
  deleted (along the chain over two levels; also when the member's part changes); the owner is found among the records loaded by the
  event's ids. **Behaviour changes for those who mark:** a command that changes a member conflicts with a command that read the
  owner; commands that change members of the same owner at the same time wait for or conflict with each other (on PostgreSQL, under real
  parallelism one conflicts); an event that affects a member also evicts the owner's cached results; record-level authorization sees the
  owner as "modified". Only a command that changes a member pays: one `UPDATE` of the owner, and one read of the owner if the slice did not
  load it. Build errors: **DW078** (the owner is not a
  root record with an id key), **DW079** (no single non-nullable field for the owner's id), **DW080** (the marker is on a part),
  **DW081** (more than one owner), **DW082** (an event that creates or changes the member does not carry the id of every owner in the
  membership chain; a derived type carries its base's membership), **DW083** (the chain is deeper than two levels), **DW084** (`Apply`
  writes the member's owner id: a member cannot change owner). Startup stops if the marked type or its owner is not mapped as a record in
  the EF model, or the owner id field is not in the model. At run time: a member tied to an owner the event does not carry ("nothing was
  written"), a member written outside events whose owner is not loaded, and a new member added to a document record that already exists
  are errors. The Showcase sample's cart line is marked.
- **New (the context's part list):** `[Parts(typeof(T))]` goes on the context class and lists part types that come from another assembly
  and cannot take an attribute (for example a money type in a shared library).
- **New (code fix):** a fix for DW071 and DW074, in the IDE and with `dotnet format`: it writes the interface into the event's base list
  (in place of `IEvent`), removes `static` and leaves the body alone; nested and partial types included. It is not a separate package; it
  ships inside the `Deedwork.Core` package. On an event with a public method that looks like an effect but whose record cannot be proven,
  `IChangesNothing` is not offered (so that no effect is lost silently).
- **New (documentation):** a new page, [Code layout](/code-layout): what goes where when you write an operation (the
  per-command event limit and its setting, input checks versus named rules, "create if missing, change if present", `[Max(n)]`, several
  events versus related records, a "part, member or independent record" table, a draft-to-document-record example, the two meanings of
  "Rule", updating the rule and scenario records). The Reference covers these and the value of a part key, member and document records
  and the reason for DW075; the draft example is the compiled code, verbatim. The Getting started sample prints, after each command, the
  last event in the event log and the record's latest state (fields and version), and adds a `GetBook` query; the page shows a five-step
  flow and a table of concepts (including how `[Creates]` differs from `ICreates<T>`). The IDE descriptions (`IEvent`, the effect
  interfaces, `Decision.Emit`) explain an event's effect.
- **Fixed (a part's own key):** the own `Guid Id` field of a part without an EF attribute (fluently configured or with `[PartKey]`)
  wrongly got DW001 (in five storage forms); a type with `[PartKey]` and a type marked `[Part]` now count as parts.
- **Internal:** the maintainability index and inheritance depth rules (CA1505, CA1501) are on at build time for the framework's source
  and the samples (no findings); every line of the complexity and coupling baseline has a reason (hot path lines name their budget
  test, the rest is debt that can be split), and a test checks that they match one to one. Six more hot lines have allocation budget
  tests (the inbox, rejection and operator participants, incoming notices, the HTTP incoming message endpoint, the API group's filter,
  a flow's form submit). Measuring found two defects, both fixed: in an application with messaging on, the operator participant
  allocated 112 bytes and the rejection participant 24 bytes on every command; both are now 0. The loop that applies events stays inside
  the pipeline so that it does not allocate a second state machine per command. A script reports the maintainability index of Razor
  screens (it does not stop the build). The package validation baseline is 0.99.1.
## v0.99.1 — "what changed" in the book, the developer tools' book, the public site and the Claude Code plugin (released) {#v0-99-1}

- **Fixed (setup):** the plugin's setup is given everywhere as two commands: first `claude plugin marketplace add deedwork/deedwork.github.io`,
  then `claude plugin install deedwork@deedwork` (the home page's questions gave only the second one, which fails on its own). The home page's
  menu has "AI tools", Getting started has a short Claude Code step, and the overview links to it.
- **New (versions):** the plugin's version starts with the framework's version (`0.99.1` with this release); corrected skills for the same
  framework version add `+skills.N` (Claude Code replaces an installed copy only when the version changes). Pinning the skills of one framework release (`…#v0.99.0`), updating by hand
  (`claude plugin marketplace update deedwork`, then `claude plugin update deedwork@deedwork`) and team setup (`--scope project`) are documented.
- **Fixed (other tools):** for tools such as Cursor and Codex, the full address of `AGENTS.md` and how to copy the folder into a project are
  documented; the public repository has a root README.
- **Fixed (skills):** the skills link straight to the site's English pages and no longer refer to places a reader of the public repository
  cannot see. The site's pages say "Reference" instead of "README".
- **Fixed (site facts):** the home page's rule counts match the analyzers (69 rules, DW001 to DW069: 55 errors, 10 warnings, the other 4
  information or off by default), and the Reference's list of errors names DW054. The Overview says what is signed and what is not, in the
  words of the home page's questions (no strong names; nuget.org adds its repository signature). The screen standard's section 4 is in order.
- **Fixed (site texts):** Reference, Getting started and Messaging have headings for their long paragraphs, and the names of sections that
  other pages quoted are links. The pages describe what the sample application does instead of pointing at its source files, tests or
  projects, and no longer carry internal review codes, decision dates or the history of earlier versions. Repeated text (the introduction,
  the caching warning about several replicas) stands in one place, with links from the others.
- **Fixed (rule pages):** DW001 links to the id type in the Reference instead of naming a skill; DW012's right fix reads as one sentence.
- **Fixed (skills' front matter):** the skills' descriptions carry no angle brackets (type parameters such as `ICacheVary<TKey>` and
  `TestApp<TDb>` showed as `&lt;`/`&gt;` in Claude Code's skill list, and Agent Skills validators rejected them as XML tags); each
  description opens with a short "Use when …" summary, followed by the detailed list of triggers. Every skill's front matter has `metadata`
  (`author`, `tags`). The caching and screens skills put their setup lines under "Prerequisites"; the screens skill's two examples are under
  "Examples".
- **Fixed (site texts, second step):** the pages no longer name the framework's own test classes; they still say what a test covers
  ("tested", "pinned by a test"). The screen standard, Caching, the book, Telemetry, Common mistakes, External data sources, Database
  providers and the Reference have headings for their long paragraphs (existing links keep working). More sentences say who acts ("you" for what the
  developer does, the framework or the build for what happens by itself), and the screen standard's decision table says why each earlier
  choice changed.
- **Fixed (site texts, third step):** every rule page (the compiler's help link) has the compiler's title, a
  one-line example, links to the pages that document the rule and a link to the new rule index (/rules/: every code with its severity
  and title); the diagnostics skill carries the same per code in `rules.md`, and its wrong fixes read "Suppressing it". The screen standard's
  build-time information heading covers only DW069 (DW055, DW043-DW046 and DW021 are errors), and a create command that takes its own id is
  DW026. The pages describe what the sample application does without pointing at its source, carry no history of the framework's own
  process, link the sections they name, and keep code examples in English (the localization example says it is Turkish on purpose). The
  released 0.99 note no longer carries internal stage codes or private test project names. License and notice have readable pages
  (/license, /notice), each page has one top heading, and page addresses have no `.html`. Updating the plugin by hand is the same two
  commands everywhere.
- **New (the book; `Deedwork.Core.Web.DevTools`, the developer page and the static copy):** an operation or list box on the board (its count
  line too) leads to the column's part of the readable listing, and each column's part goes back with "↑ back to the board · column N" (on a
  narrow screen to its list item, which has "details ↓"). Absence is said outright (a grey line with a dashed border): "No rules: apart from
  access, it is never rejected", "No example has been run", "No example of an unauthorized attempt" on a column that needs a permission, a
  role or signing in, and "Final state: no move to another state from here", found from the transitions; short words on the box and in the
  list ("no rules", "no example run", "final state"). Under the intro a summary: operations, lists and pages, rules (with their own example,
  with an example in another operation, without one), examples run, columns without an example and columns without an unauthorized attempt;
  the counts lead to lists at the end of the page. **Changed:** on the developer page an operation box now links to the listing instead of the
  flow diagram; the flow link ("Show flow →") is in the listing's operation row. The copy has no date (the same input gives the same bytes).
- **New (building with AI agents):** a site page, [Build with AI agents](/ai): what the agent gets (the nine skills, each
  linked to its view in the public repository, the rule pages, the model file), setting up Claude Code and other tools, what the agent knows
  and when, the loop from the skill through the build and the rule page to the scenarios and the book, a checklist for reviewing the agent's
  pull request (the scenario record's diff, suppressions, named rules, the book), lines to copy into the project's `CLAUDE.md` (build and
  test from the command line, never suppress a DW diagnostic, update the scenario record) and `@AGENTS.md` for projects that use more than
  one tool, limits, versions. The home page's hero says what the build checks for the agent, its menu has "AI agents", and a new section
  links the skills, the rule pages, the scenarios and the sample's book. Getting started starts with a short path for working with an agent;
  the Reference's "AI tools" keeps the skill table and points to the page. The book has a section on reviewing a change. The plugin's
  index links the new page for setup.
- **New (site navigation):** every page of the site (not the home page) has the same menu: Overview, Getting started, Reference, Book,
  Rules, AI agents, with the current page marked. The rule index says that the compiler's help link opens these pages and that the
  `deedwork-diagnostics` skill carries the same table for agents; the overview links the rules and the sample's book.
- **Changed (site look):** every documentation page has the home page's look: the same dark header bar (on a phone the six links wrap
  to two lines under it) and footer, the home page's fonts, light pages with black text and underlined links (dark when the system asks
  for dark), and the home page's sober code colours; text, links and code meet the 4.5:1 contrast of WCAG AA in both. A page with four
  or more main headings has its contents: a column on the right on a wide screen, a closed "On this page" list under the title on a
  narrower one; a rule page has a link back to the rules instead. Heading links (#) and the contents are written when the site is built:
  the pages load no script and no stylesheet from another site. The new look does not touch the sample's book.
- **New ("What changed" in the book; optional, off by default):** the static copy can be written compared with a base
  (`dotnet build -t:DeedworkBook -p:DeedworkBookSince=main`, in the tool `book … --since <ref>`): under the introduction a "What changed
  since {base}" section says in plain sentences what changed in access, removed examples, reworded, removed and added rules, operations,
  and added or changed examples; access and removed examples in the warning colour, and a tag in each changed column that leads to the
  section. The base is two committed summary files and the scenario records as they are in git; it is turned on with
  `<DeedworkSummaryFiles>true</DeedworkSummaryFiles>`. **The rules file** `deedwork-rules.json` (one per project: the rules, their codes,
  sentences and translations, the rules of each command); when it is missing, stale or not needed, the new analyzer rule **DW070** (error)
  stops the build. **The access file** `deedwork-scenarios/access.json` (in the host: the state of the policy and the "Who can do it" lines
  of every command and query, in every language); a tool checks it in the host's Debug build (not checked in Release or when publishing,
  said in one line). One command writes both: `dotnet build -p:DeedworkSummaryUpdate=true`. If the base has no files yet, only the examples
  are compared; the rules of a module with no rules file in the repository are not compared, and a note line says so. Without a base the
  copy's pages are the same (`book.css` only gained lines); the developer page and the path of the application's requests did not change.
  The tool comes in the package with its own `Deedwork.Tools.runtimeconfig.json` (`tools/model/`). **Changed:** the book does not count
  `access.json` in the scenario records folder as an example record. Docs: the book's new "11. What changed" section, and the diff of the
  two files in the review checklists (the book, the AI page, the `deedwork-testing` skill).
- **Changed (breaking, narrow; test project name):** the scenario runner (`ScenarioTests`) of a test project named `access` stops with a
  clear message: its record's name (`access.json`) would clash with the book's access file. This holds with "What changed" off too. Way
  out: rename the test project.
- **Changed (breaking, narrow; translations):** 83 new developer tools texts (`DevToolsTexts.Book…`: the book's summary and absence lines,
  the "What changed" section). A host that fully declares a language the framework does not translate and references
  `Deedwork.Core.Web.DevTools` translates these too; otherwise DW033 stops the build. Way out: translate them, or declare the language as
  partial (`<DeedworkPartialLanguages>`; the missing ones appear in the default language).
- **New (the sample's book):** in the site's sample book, defining a course, archiving a course without students and subscribing a student
  to a course have a run example of the real path in their own chapters, and the "course defined" line shows the capacity too ("Capacity: 5").
- **Fixed (frequently asked questions):** the home page's answer on turning off the analyzers is clear: one rule is turned off with
  `.editorconfig`; all of them (`DeedworkAnalyzers=false`, which also turns off the code generators the framework needs) only in a project
  that holds no handlers, requests or database contexts (such as an Aspire AppHost).

## v0.99 — the framework is named Deedwork (released) {#v0-99}

- **Changed (screen behaviour):** `[Action(Confirm = "…")]` and the forms' `Confirm` parameter (`AppForm`, `CommandForm`,
  `DialogForm`, `FormSlot`, `CommandButton`) keep their name but their meaning changed: the text is no longer asked with the browser's
  confirmation window; it is written inside the form above the buttons (`p[data-confirm]`); a form-less `CommandButton` with a confirmation text
  opens a popover ([Cancel] focused, the action button sends; no extra request). A changed dialog does not close on a click outside, Esc,
  "Cancel" or the browser's Back; the line "You have unsaved changes." appears inside the dialog with [Discard changes and close] and [Back to
  the form] (an unchanged dialog closes as before). An empty table keeps its column headings, "No records." is inside the table
  (`td[data-empty]`); empty messages that are not tables carry `data-empty-frame="none"`. A refusal says who grants access ("… The
  application's administrator grants access."); the not-found page tells an undefined address from a missing record and carries a home link
  (the `NotFoundRecord` and `EntityNotFound` texts changed). A flow's leave confirmation is "Leave this flow?" + [Back to the flow] (focused) +
  [Leave the flow], in the middle of the window.
- **New (screens):** `DeedworkScreenOptions.SignInPath` and `RegisterPath` (optional): the 403 page of a visitor who has not signed in carries
  sign-in and registration links that return to the page asked for (the `{return}` placeholder or `return=`; only a local path).
  `ForbiddenPage.SignInHref`, `RegisterHref` (a custom 403 screen gets them if it defines them). A hint line after a scrolling table container,
  shown only while it overflows (`[data-scroll-hint]`). New texts: `UnsavedChanges`, `DiscardAndClose`, `BackToForm`, `TableScrolls`,
  `LeaveFlowQuestion`, `StayInFlow`, `LeaveFlow`, `ForbiddenGrant`, `SignInRequired`, `SignIn`, `Register`. The entity page's header wraps on a
  narrow screen (the action buttons are not cut off); long picker options wrap (the box does not scroll sideways).
- **Internal (sample Auth):** sets `SignInPath`/`RegisterPath`; the registration page reads `return` and goes back there.
- **Changed (developer tools):** the catalog, the architecture diagram, the operation chain and the book page do not overflow
  sideways on a narrow screen (390 and 320 px): the catalog's tab bar and cards wrap, the plugins' tables scroll in their own box; the
  architecture diagram's flow list is one column on a narrow screen. Text is at least 13 px (the diagram's drawing is 15.5 px: 13 px on screen
  at the first fit's 0.85 floor). The focus ring is above 3:1 in both themes; in the flow drawing, text on a coloured box is in a darker tone
  (4.5:1). A scrolling box carries a hint: the catalog's table and the book's board show "Scrolls sideways →" only while they scroll (CSS
  container query, no script), the architecture canvas "{n} nodes are out of view; scroll or press Fit." (updated with the window, the zoom
  and scrolling). On the book page each chapter's columns are also an ordered list: open instead of the board on a narrow screen (below 48rem),
  folded under "Show as a list" on a wide one. New texts: `DevToolsTexts.NodesOutOfView`, `ScrollHint`, `BookAsList`.
- **Changed (screen behaviour):** the selected tab is in the page's address (`?tab=EventHistory`): pressing a tab writes the
  address, reload and Back return to the same tab, the tab stays after an action; an unknown name opens the first allowed tab. An empty table's
  message names the list ("Students: no records."; new text `NoRowsOf`). A task step's button names the next step ("Next: Choose course";
  `ForwardTo`); in a flow a screen with one way on says "Next: {target}", one whose next screen depends on a condition stays "Next" and carries
  `data-next="branch"`. Forms have a larger gap between fields (`gap-6`; in the filter form `gap-y-6` between rows). While a request runs the
  submit button shows an indicator after its label and the form is `aria-busy` (the button is not `disabled`, the focus stays; with reduced
  motion the indicator does not turn). A long menu entry wraps inside its own box.
- **New (screens):** `EntityPage.TabDenied` and `TabBar.TabDenied`: when a linked tab's query is refused at record level the page opens and
  the refusal shows only in the tab area (a custom entity page gets it if it defines it; one that does not stays the 403 page as before).
  `MenuPage.SignInHref`, `RegisterHref` (a custom `AppMenu` gets them if it defines them): a home page without any entry says what is going on
  (to a visitor who has not signed in "Sign in to get started." with sign-in and register links, otherwise "No page is open to you. Ask your
  administrator."). New texts: `NoRowsOf`, `ForwardTo`, `NoEntries`, `SignInToStart`.
- **Changed (developer tools):** the architecture diagram's flow list names each command by the name the user sees, the technical name on a
  muted second line; the operation chain's "Show data" button is `aria-disabled`, not `disabled`, while its request runs (the focus stays, a
  second press is ignored).
- **Internal (sample Auth):** on the role page two permissions with the same name are told apart by their place on screen, not by the
  technical name ("Students (Course tab)", "Students (list)"); `Permissions.Of` takes the screen model and the texts.
- **New (screens):** the `[Title]` attribute: makes a field of a detail result or a list row the record's title (the page title, the table's
  link column, the picker's option, the task's confirmation step); without it, today's rule (the first readable field). The field chosen with
  `[Title]` is not repeated on the detail card. Analyzer: DW068 (error; more than one `[Title]` in a record, or on an id, `[Hidden]`, `[Secret]` or
  list field), DW069 (information; a record without `[Title]` whose first readable field ends in `Number`/`No`/`Code`/`Kod` while another text field
  exists). A custom screen takes the title with `ScreenModel.TitleOf(…)`. New text: `RequiredNote`. `EntityPage` and `PickOptions` override
  `OnParametersSet` (they build the title once when the parameters arrive): a custom component deriving from them calls
  `base.OnParametersSet()` in its own `OnParametersSet`.
- **Changed (screen behaviour):** a required field's label carries `*`, and "Fields marked * are required." is written once at the
  top of the form (only when the form shows a required field). In a picker's option the name stands alone on the first line, the extra columns'
  values under it on a second line ("value · value"; a yes/no field stays "Label: Yes"); the picker's search box has no placeholder. A table row and
  a tab button change at once in every motion setting (Basecoat's row colour transition is off); other buttons keep their press transition.
- **Changed (screen behaviour):** while a tab or a list page loads, the pressed tab is selected at once and the area is
  `aria-busy`; when the answer takes more than ~300 ms the old content dims under "Loading…" (a fast answer shows nothing). The raw body of a 4xx/5xx
  answer other than 503 and a refusal drawn in place is no longer put into the area: "This section couldn't be loaded. Please try again shortly." +
  [Try again]. Client only (`app.js`, `deedwork.css`); new texts `SectionLoadFailed`, `TryAgain`.
- **Changed (screen behaviour):** when a tab's or a list's request gets no answer at all (the server is down, no
  connection) or something other than us aborts it (htmx's 60 s timeout), the area shows the same alert and [Try again] (before, the area just kept
  its old content without a message). The area's latest request wins: when a new request for the same area starts, the older one still running is
  aborted (silently; the server does not work in vain), and the older one's answer, error or failed connection never touches the area, the
  selected tab or the address. **Fix:** after a second tab was pressed, a late answer of the first tab drew the first tab under the second tab's
  address (`?tab=`; a reload opened the other tab); a late 500 put the alert over the second tab. Client only (`app.js`); the server output is
  the same.
- **Changed (developer tools):** on the book page a reference to another chapter starts with its column number ("→ column 5 · “Organizations and
  people” chapter"; the text of `DevToolsTexts.BookChapterColumn`); the board's lanes are told apart by two alternating grounds (the person or
  software lane and the event lane in the new `--band` colour; in the row headings and across the whole board, in both themes).
- **New (documentation, book):** the application's book has its page, [the application's book](/book) (chapters, scenarios,
  subscriber scenarios, the coverage check and its waivers, the record file's format, the access declaration, the static copy, a
  personal-data warning); the reference has a book paragraph, `/_deedwork/book` in the developer tools line and rows DW062-DW067 in the analyzer
  table; "Getting started" says that an unnamed rejection is now a build error. AI skills: `deedwork-testing` (scenarios), `deedwork-feature`
  (put a new operation in a chapter, write its scenarios), `deedwork-messaging` (a constant reason template, subscriber scenarios),
  `deedwork-long-work` (follow-up work and batches in the book), `deedwork-model`
  (`reactions` of `flows`, `chapters`, `processes`, `chains`, `views`), `deedwork-diagnostics`.
- **Changed (scenario API and book; findings of a reading trial):** a rejection with values (`Decision.Reject(rule, ("max", 3))`) is
  declared with its values in the scenario: `Rejected(rule, ("max", 3))` (named and ordered as the rejection gives them; an application text as
  `TranslatableText.Of(…)`, a static check's message as `TranslatableText.CheckMessage(…)`). **Breaking (tests):** a scenario of a rejection with
  values fails when it does not declare them or declares others; write every `Rejected(rule)` whose message is a template with its values, then
  renew the record with `DEEDWORK_SCENARIOS_UPDATE=1`. The record file carries the rejection's values (`values`; format 1, additive; a value that
  carries a secret field's value is masked; the new `ScenarioField.Translatable` and `ScenarioField.Check` mark a value that is an application
  text or a static check's message). The book: a rejection example shows the message the person gets, with its values and in the page's
  language (the template for an older record without values); every example starts with its scenario's title (a bold line); an accepted example
  with no event says "accepted, nothing is recorded"; the to-do lists of one query with ready filters show only the examples their filter matches.
  The sample application's scenario titles are English (so are the test names).
- **Changed (sample application; second reading trial):** the import's malformed-line message says the e-mail is optional:
  "Line {line}: number;given name;family name;e-mail expected (e-mail is optional)" (`ImportStudentsRule.LineShape`; the parser already accepted
  three or four parts). The two access examples of Add member name what tells them apart: "Ada (organization administrator; her role has this
  permission)" can run it, "… lacks this permission" cannot. A book test fails when an operation's access lines show the same label with both ✓
  and ✗. The framework's packages did not change.
- **Changed (sample application, book):** the sample's role names, Turkish until now, are English: `Administrator`
  (`OpenOrganizationRule.AdminRole`), `Instructor` (the new `AuthSeed.InstructorRole`), `Student` (`AuthSeed.StudentRole`); the scenarios' values
  are English too (people, organizations, notes, reasons, passwords). Turkish screens show the English role name. **The local sample data needs one
  reset:** the seed does not rename the old roles, it adds new roles with the new names; delete the sample host's local `deedwork.db` and
  `deedwork.auth.db` set up by an earlier version (startup builds them again from the migrations and the seed; demo data comes with `Demo:Seed`).
  The framework's packages did not change.
- **New (public site, book):** the English static copy of the sample application's book is in the repository (`docs/site/sample-book`) and on
  the site (`/sample-book/en/`); the book page's "The static copy" section links to it. The site's publishing script scans the copy without
  exemption; a test checks that it is current (written again with `DEEDWORK_BOOK_UPDATE=1`).
- **New (developer tools and analyzer, book):** the application's book. A chapter: a class deriving `Chapter` that carries
  `[Chapter("…", After = …, Summary = …)]`; its `Define(ChapterBuilder c)` holds only `c.Record<TEntity>()` (the record's process: the steps and
  their order from the code, the events that assign the status field a constant and the `When` of the actions on the record's page), `c.Step<TRequest>()`
  and the experimental `c.Flow<TUserFlow>()` (`DWEXP002`).
  A chapter does nothing at run time; its table is generated at build time. A chapter's label
  and `Summary` are application texts (translated in the language's texts file). Analyzer: DW062 (error; the chapter's shape), DW063 (warning, off by
  default; a request in no chapter, on in the samples), DW067 (warning; a request or event without a display name in an assembly with
  chapters). The book page `/_deedwork/book` (developer tools; drawn on the server, no script): a board per chapter (who can do it, person or
  software, operation, event), rules, what happens by itself (subscriber branches and their reasons, follow-up work, batches, the steps of a
  multi-step task), warnings, the "Requests in no chapter" block and the readable listing. New lists in `DevCatalog` (and in `catalog.json` and
  the model file): `Chapters`, `Processes`, `Chains`, `Views`; `CatalogFlow.Reactions` (a new `init` property, the subscriber's branches:
  `CatalogReaction`). The samples carry their chapters.
- **New (developer tools, book):** the book page's "Who can do it" row shows what the access policy declares.
  `ICatalogContributor.Access` (new, empty by default, asynchronous; `CatalogAccess`, `AccessDescription.Static`/`Live`): the module that knows
  the policy gives "who" lines per request (`Request` `null`: every request, written once at the top of the page; `Role`: a role line;
  `Origin`: where the data comes from). The book does not ask the policy (`Load`/`IsAllowed` are not called); it runs only when the book page is
  requested (live), nothing on the hot path. The box shows "who (note)"; with more than two roles the first two by name and "+N"; the whole list
  and its source ("code", "data: …") in the box's title and the readable listing; a request without a declaration is still "unknown". The Auth
  sample gives its own declaration (`AuthCatalog`): the anonymous and own-account rules, for a request that needs a role the role table when
  live (one query), only "Permission: …" in `Static` mode (no database is opened). New texts: `DevToolsTexts.BookCode`, `BookData`,
  `BookDataFrom`, `BookDeclared`.
- **New (testing, book):** the scenario API (`Deedwork.Core.Testing`): scenarios are declared as data (`Scenarios.Define`: `s.Person`, `s.System`,
  `s.Known`, `s.New<TId>(n)`, `s.Wait`, `s.Scenario(…).Given(…).When(…)` and exactly one outcome: `Then(…)`, `Rejected(…)`,
  `Invalid(…)`, `Forbidden()`, `Rows(…)`); given steps are commands, through the single gate. The single runner of a test assembly,
  `ScenarioTests<TDb>(host, access)` (abstract: the derived class builds the test application in `Start(Action<IServiceCollection>)`), runs each scenario as its own test row on its own application and temporary database; identifiers (a
  generator counting per scenario, only in place of the default Guid v7), the clock (a manual clock starting at 2026-01-05T09:00Z) and the person
  are deterministic. `RecordIsCurrent` compares the record file produced from the declarations (`{host}/deedwork-scenarios/{test project}.json`;
  the format is `ScenarioFile`, in `Deedwork.DevTools.Abstractions`); with `DEEDWORK_SCENARIOS_UPDATE=1` it first runs every scenario and writes
  only if all pass. `AccessDeclarationHolds` checks the runner's `ScenarioAccess` declaration against the setup's access policy.
  `Deedwork.Core.Testing` now references `Deedwork.DevTools.Abstractions`.
- **New (developer tools, book):** the book page shows examples verified by tests, from the scenario record files: "rules: 6 · examples: 3" on
  an operation box's count line, "has an example" / "no example" on every rule, each example in three lines in the readable listing (Given / When /
  Then; a query's result with the screen table's columns), a warning for an out-of-date, unreadable or unknown-format record. The files are read
  from the content root, again when they change. In the sample, the 12 scenarios of the "Applying to a course" chapter (in Enrolment's test project).
- **New (testing, book):** subscriber scenarios (`Deedwork.Messaging.Testing`): `ReceiveScenarios` are declared with the same `Define` pattern
  (`s.Scenario(…).Given(…).When(notice)` and exactly one outcome: `Runs(command)`, `Skips(reason)`, `Defers(reason)`; with the reason's template). The same
  single runner runs them: the notice is handed to the notice gate from the one sender the test setup permits for it, the inbox is processed, and the
  reaction is read from the inbox row (`Runs` also checks that the command is accepted and equal by value; the command is the reaction the real path
  returned). In the record file `kind: "receive"`, the outcome `runs` (`ScenarioOutcome.Command`), `skips` or `defers` (`ScenarioOutcome.Reason`).
  `Deedwork.Messaging.Testing` now refers to `Deedwork.Core.Testing`; `Deedwork.Core.Testing` opens its internal surface to it. New
  `ScenarioWaiverAttribute` (`Deedwork.Core.Testing`): the waiver of a (command, rule) pair whose example is on another command, with the
  `exampleOn` command (DW066 checks it at build time).
- **New (samples, book):** scenarios for every (operation, rule) pair of Enrolment: 36 of the 43 pairs have their own rejection scenario, the
  example of the 7 rules approving an application takes from subscribing to a course is on "Subscribe to course" (waiver); 9 scenarios of the
  membership notices' subscriber (the run and skip branches). The book page does not count a record file with subscriber scenarios as out of date;
  the book draws subscriber examples too.
- **New (samples, book):** scenarios for Auth, the showcase and the "Getting started" sample. Auth's runner is set up with the real access
  policy (`ScenarioAccess.Checked`): 24 of the 27 pairs have a rejection scenario, with examples that verify who can and cannot do an operation
  (`Forbidden()`: a person without a membership cannot open an organization, a manager whose role lacks the permission cannot add a member, an
  organization's manager cannot define a role); the other three pairs do not show as a rejection through the single gate (the password's "changed
  in the meantime" rule returns a conflict; signing in with an unknown account returns an empty result without a reason). Every one of the
  showcase's 28 pairs and of "Getting started"'s 2 pairs has a rejection scenario; a new test project for the "Getting started" sample (its record
  in the sample's own folder). The showcase's seed records now have fixed identifiers (`Seed.Id<TId>(n)`): scenarios name the
  product, slot, order, branch and shipping company by identifier; the showcase's record file is in its own host. Forbidden examples
  (`Forbidden`) show in the access lane as "✗ Verified" lines.
- **Fix (testing, book):** a scenario's value comparison and record file ignore a decimal's trailing zeros and a `DateTime`'s kind (`Kind`): `25.0`
  or `25.00` read from the database equals the declared `25`, a time the provider returns as `Unspecified` equals the declared UTC time, by value
  (as equality in C#). A `DateTime` is written in the record without its kind (`2026-01-06T09:00:00.0000000`).
- **New (developer tools, book):** the book's static copy: `dotnet build -t:DeedworkBook` (only when asked; Debug and Release; skipped when the
  inputs did not change) writes a folder per language (`tr/index.html`, `en/index.html`), a language chooser at the root (`index.html`) and the
  shared `book.css` to the project's `deedwork-book/` folder (`DeedworkBookPath`); the tool does the same with `Deedwork.Tools book <App.dll> <folder>
  [--language <code>]… [--content-root <folder>]`. The content comes from the same generator as `/_deedwork/book`: the header names the app and
  "generated: version X" (no time stamp, the version without its "+commit" part: the same input gives the same files), access comes from the code
  only (the role table is not read, no database is opened), the examples from the project's `deedwork-scenarios/` records; no script and no outside
  resource, relative links (it opens with `file://`). The tool does not write under the app's web root (`wwwroot`: that folder is served, publishing
  the book must be a deliberate decision). Six new developer tools texts (`BookCopyIntro`, `BookCopyIntroRoles`, `BookGenerated`, `BookLanguages`,
  `BookLanguage`, `BookOfApp`; with the book page 119 new `DevToolsTexts.Book…` texts in all): a host that declares a language the framework does not translate translates these too.
- **Fixed (build, book):** the scenario records (`deedwork-scenarios/`) and the book's copy (`deedwork-book/`) no longer reach the output or the
  publish folder (`dotnet publish`): a web project counted their `.json` files as content (the samples' hosts `Host.Web` and `Showcase.Web`
  published their record files).
- **Changed (analyzer, book):** when the generator cannot be sure a subscriber's branch list for a notice is complete (the reaction is built in a
  method of another assembly that can build reactions, in an abstract, virtual or interface member, in a field or property, in a constructor parameter, beyond the scan's depth limit,
  or `Receive` is inherited), that notice's "outcome not one of the branches" DW066 is a **warning**, not an error: a correct
  receive scenario does not fail the build; the message names the member that was not followed and why. With a complete list it stays an error. The
  generator writes this with the new `unfollowed` kind of `SubscriberBranchAttribute` (in the attribute only; not in the book's branch table). General
  methods that cannot build a reaction, such as `ValueTask.FromResult<Reaction>(…)`, do not count.
- **New (analyzer, book):** a subscriber's branches are checked at build time too. Every subscriber branch (run a
  command, skip or defer with a reason) of a covered application (a scenario runs one of its commands or sends one of its subscribers' notices) needs a
  receive scenario that shows it (`ReceiveScenarios`: `When(notice).Runs(command)` / `.Skips("template", …)` / `.Defers(…)`), otherwise DW065 (it names
  the subscriber, the notice and the branch); the matching is the book's (the same notice, the same command or the same reason template). A scenario
  whose outcome is not one of the notice's branches, or whose form cannot be read (a notice or command not of a concrete type, a reason that is not a
  constant, an outcome not directly on `When`), gives DW066. A branch a scenario cannot show (a command known only as an interface, a reason made at run
  time or no reason) is not asked for. The generator also writes every row of the book's branch table as a module attribute: new
  `SubscriberBranchAttribute` (`Deedwork.Core`, `EditorBrowsable(Never)`; not written by hand, not read at run time; in the command-line build only).
  The DW065 and DW066 rows of the `deedwork-diagnostics` skill mention branches too.
- **Changed, breaking (analyzer, book):** an unnamed rejection (`Decision.Reject("…")`, DW019) is now a **build error** by default (it was a
  warning that was off by default): the scenario coverage check and the book cannot see an unnamed rejection. Name the rule
  (`public static readonly Rule X = new("…");` → `Decision.Reject(X)`), or, in a project that writes unnamed rejections on purpose, turn it off in
  `.editorconfig` (`dotnet_diagnostic.DW019.severity = none`) or use a `#pragma` with its reason in place.
- **New (analyzer and testing, book):** scenario coverage is checked at build time (in a test project that references `Deedwork.Core.Testing`):
  DW064 (warning: a test project that sets up a test application and references an assembly with named rules has no scenarios), DW065 (warning: a
  (command, rule) pair of a covered application has neither a rejected scenario nor a waiver; the message also says when the rule's field is not
  accessible from the test project), DW066 (error: the scenario's rule is not one of the command's, the waiver's pair does not exist or the
  `exampleOn` command has no scenario rejected with that rule, `NoScenarioCoverage` without a reason or with scenarios beside it, a second runner or
  scenarios without a runner, `Forbidden()` with an `Unchecked` runner, an unreadable form). New `NoScenarioCoverageAttribute`
  (`Deedwork.Core.Testing`; a project-level waiver, only for the framework's own test projects, with its reason). The generator also writes every
  (command, rule) pair as a module attribute: new `CommandRuleAttribute` (`Deedwork.Core`, `EditorBrowsable(Never)`; not written by hand, not read at
  run time, not among the assembly attributes EF Core scans each time it creates a context). Like the tables it is written at build time only: the IDE
  has no attributes, so DW065 and "not one of the command's rules" appear only in the command-line build (and in CI). Subscriber branches are counted too.
- **Internal (test applications, book):** the three unnamed rejections of the core's rate test application became named rules
  (`AskRateRule.TeamFound`, `RateFound`, `Quoted`; the rejection messages are the same); the framework's seven test projects carry
  `NoScenarioCoverage`, and the core's test project turns DW019 and DW066 off in `.editorconfig` (it tests the unnamed rejection and the runner itself). The `deedwork-diagnostics` skill has rows for DW064-DW066, and DW019 is an error there.
- **New (developer tools, book):** verified lines in the book's access lane: only from records run with the real access policy
  (`access: Checked`), an accepted example reads "✓ Verified: {person} can run it", a forbidden one "✗ Verified: {person} cannot run it" (in the
  readable listing under "who can do it" and in the box's title; each line is a test). The access box's last line is "verified by examples: N" (the
  declaration shrinks to two lines; with more than two roles the first role and "+N"); the narrow screen's list also reads "· verified by examples: N". When the declaration and a test disagree (by the audience the
  declaration states: everyone, or everyone signed in) the page's warning box says "Conflict: the declaration says "…", but the test shows "…" can run it
  / cannot run it." and the box takes the warning colour. New `CatalogAccess.Audience` (`CatalogAccess.Everyone`, `CatalogAccess.SignedIn`; optional:
  a declaration without it is not compared). New texts: `BookVerifiedCan`, `BookVerifiedCannot`, `BookVerifiedCount`, `BookSignedOut`,
  `BookConflictCan`, `BookConflictCannot`.
- **New (testing, book):** a signed-out person in scenarios: `ScenarioBuilder.SignedOut()` (the step runs with no user and without the system
  identity); the record marks the step `"signedOut": true` (`ScenarioStep.SignedOut`; the format stays 1), the book says "Signed-out person".
- **Changed (core, book):** when a command's slice throws `TransactionConflictException` (what it read before the pipeline changed meanwhile) the
  command returns a conflict: after the record-level authorization, nothing is written, not counted as an error (before, the exception reached the
  caller).
- **Changed (samples, book):** Auth's two rules that never showed as a rejection through the single gate became plain code, same behaviour: the
  password changing meanwhile (`PasswordCheck.Changed`) is a conflict signal in the slice, an unknown or closed account's sign-in
  (`SignInRule.WrongCredentials`) returns the empty result without running the pipeline (a conflict if the account was opened during the check); the
  message is the sign-in screen's text (`AuthWebTexts.WrongCredentials`). Auth has 23 named rules, 24 pairs, all with scenarios; public requests run as a
  signed-out person, three new forbidden examples; the declaration states its audience. Enrolment's `MembershipEvents` opens the student record
  directly for a member whose role became student (the unreachable "no student record is opened" branch left the book; same behaviour).
- **New (developer tools, book):** the book shows subscribers' verified examples: in the readable listing, under the subscriber, notice by
  notice (headed by the notice's display name, `[Label]`; otherwise its type in the envelope), every branch with a "has an example / no example" mark,
  each example in three lines (Given / When / Reaction: "→ runs: …", "→ skipped: …", "→ deferred: …"; the reason filled in with its values, the sender
  not written). The subscriber's box and the narrow screen's list say "notices: {n} · examples: {m}". A waived rule shows, instead of "no example", a
  link to the rule line of the operation that has its example ("example: in Subscribe to course"; not counted as an example). A secret (`[Secret]`)
  field reads "Label: ••••" in examples. In the catalog `CatalogNotice.Contract` (the contract type's full name) and `CatalogNotice.Label` (its
  display name; in catalog.json too).
- **Changed (testing, book):** `ReceiveThen.Skips` and `Defers` also take the reason's values (`Skips("role {role}: …", ("role", "Instructor"))`) and
  compare them with the inbox row's; the record has `values`. The record file does not write a secret (`[Secret]`) field's value (`"value": null,
  "secret": true`; nor of a nested record that holds one); the scenario still compares the real value in memory. The test assembly's waivers
  (`ScenarioWaiver`) are written to the record (`waivers`: command, the rule's type and code, the command with the example; no list without
  waivers). New `ScenarioOutcome.Values`, `ScenarioField.Secret`, `ScenarioFile.Waivers`, `ScenarioWaiverRecord`. The format number stays 1: an
  older reader ignores the new fields and reads a secret field as an empty value.
- **Changed (samples, book):** Enrolment's "The list has no students" rule (`ImportStudentsRule.LinesEmpty`) is gone: only a text with U+0085
  reached it, and the required field's static check already finds an empty list invalid; a line of a character .NET trims but the browser does not
  count as blank is now a malformed line ("Line n: number;given name;family name;e-mail expected"; a list without students starts no batch).
  Enrolment has 35 named rules and 42 (operation, rule) pairs (36 and 43 before this change), its record 50 scenarios. Enrolment's six membership
  notices have display names. Auth: a scenario that an organization is not opened when its manager-to-be has a closed account (the earlier
  example only had a person with no account).
- **Fix (developer tools, book):** on Linux a box's text on the book's board left its box by 2 px (the text width estimate followed macOS's
  narrower font). The character width estimate follows Linux's wider fallback font (8.0 regular, 8.9 bold px) and a box is 228 px instead of
  208: it holds as much text as before.
- **Internal (samples):** in Enrolment a student's title is the full name (`[Title] FullName`; the page title "Student" and the full name, the table's
  link column "Full name", given and family name not shown again in the table); in the showcase an order's title is deliberately its number
  (`[Title] Number`); Auth's sign-in, register and permission forms mark required fields; the course page's occupancy bar sits inside the card's
  padding.
- **Internal (allocation):** a list query's sort method (`Queryable.OrderBy`, `ThenBy` …) is built once per key type; before,
  it was looked up by name on every query, copying every method of `Queryable` (~10 KB per list query). An action button's form address is
  written into one buffer, and `Flash` is not created when there is no message. The entity page allocates ~13 KB less per request, the flow's
  choose screen ~6.6 KB and the filter submission ~13.4 KB less; the output is the same. The entity page and flow allocation budgets were
  tightened to keep the saving.
- **Changed (breaking, name):** the framework was inspired by the DCB (Dynamic Consistency Boundary) pattern but is not the same thing; "DCB" packages on nuget.org
  owned by someone else prevented reserving the `Dcb.*` prefix. The rename comes before the first published package, so no consumer is broken; the new name applies everywhere:
  namespaces and packages `Dcb.*` → `Deedwork.*` (for example `Deedwork.Core`, `Deedwork.Messaging.RabbitMq`); types and methods `Dcb…` → `Deedwork…`
  (`AddDeedworkCore`, `DeedworkOptions`, `MapDeedworkScreens`); MSBuild properties (`DeedworkAnalyzers`, `DeedworkModelFile` …); warning codes
  `DCBnnn` → `DWnnn` (same numbers; `DWEXP001`, `DWS001`, `DWM1502`/`DWM1506`); configuration section `Dcb:` → `Deedwork:`; environment variables
  `DCB_…` → `DEEDWORK_…`; telemetry and health check names `dcb.…` → `deedwork.…`; developer tools `/_dcb/…` → `/_deedwork/…`; the HTTP
  message endpoint `/deedwork/messages`, headers `Deedwork-Seen`, `deedwork-messaging-version` …, OpenAPI extensions `x-deedwork-…`, the CloudEvents
  extension `deedworktarget`; the model file `deedwork-model.json`; the Claude Code plugin `deedwork` (skills `deedwork-*`). References to the real DCB
  pattern (Reference "inspired by the DCB notation", "DCB's append condition") stay. Historical records (old release notes and the project's internal records)
  stay as they are, under the old name.
- **Schema:** the framework's tables `Dcb…` → `Deedwork…` (`DeedworkInbox`, `DeedworkOutbox`, `DeedworkDelivery`, `DeedworkInboxBasis`,
  `DeedworkInboxWait`, `DeedworkProcessedMark`, `DeedworkRecipientSet`, `DeedworkSequenceCounter`, `DeedworkBatches`, `DeedworkBatchItems`) and
  index/key names. Persisted event names `Dcb…` → `Deedwork…` (`DeedworkDeliveryRetried`, `DeedworkInboxMessageRetried` …, 8 events). Framework values
  stored in data: the follow-up work's subscriber `deedwork.follow-up` and source `/deedwork.follow-up`, the system id
  `system:deedwork-retry-on-event`, the authentication type `deedwork-system`, the claim `deedwork:channel`. An application with its own migrations needs a single
  migration (the framework's samples carry it as `RenameToDeedwork`): it renames the tables, indexes and keys (data is kept; on SQLite, EF applies a key change by
  rebuilding the table), updates the old names in the event log, the inbox tables, the delivery table and the batch table; `Down` reverts it. Generate the migration
  with `dotnet ef migrations add` (first change the `Entity("Dcb.…")` and
  `HasOne("Dcb.…")` CLR names in the old migrations' `.Designer.cs` files and the snapshot to `Deedwork.…`; otherwise EF generates drop-and-create operations) and add the same data updates.
- **Accepted communication breaks** (because there is no released version): first stop all applications, then migrate (an old version
  cannot run with the new tables). The PostgreSQL advisory lock class "DCB0" → "DEED" (`classid` 1145258544 → 1145390404): queries that watch `pg_locks` must be
  updated. RabbitMQ: the exchange/queue names (`deedwork.messages`, `deedwork.dead…`) and headers change; drain the broker before upgrading, and
  rewrite the broker user permissions (`^deedwork\.…`) with the new names. The HTTP message endpoint, headers and CloudEvents
  extension change: upgrade the two applications together. The cache key seed changes: old keys in Redis become invalid
  (they are recomputed). Configuration files, monitoring dashboards and health check watchers must be rewritten with the new names; in the sample, the JWT issuer/audience/key
  id and the cookie names changed, and signed-in users sign in again.
- **Changed (XML documentation):** packages carry an English XML documentation file (IntelliSense). The `ForeignKeyIndexes` output is in English
  (`NONE`, `index`, `primary key`, `key`; `Uncovered` now returns the lines that end with `: NONE`); in browser tests, if the test's name cannot be resolved, the trace is named `unknown-test`.
  Screen components (`Deedwork.Core.Web.Components`: `Shell`, `ListPage`, `Pager` …) and their parameters are documented too. They had been
  left without documentation: the Razor compiler silences the missing-documentation warning in the code it generates, so the build did not show them.
- **Changed (language of messages):** the framework's messages are in English; the Turkish is kept as a localization.
  Runtime messages (startup errors, exception messages) use a single language per process: with no setting, English in every environment (the language of the machine and of the request
  does not change it); for Turkish use `Deedwork:MessageLanguage=tr` or `DEEDWORK_MESSAGE_LANGUAGE=tr` (if both are given, the setting wins);
  any other value stops startup with `CoreStartupException`. New public type `Deedwork.Core.DeedworkMessages` (`Culture`, `SetLanguage`).
  Analyzer diagnostics follow the UI language of the compiler or the IDE (Turkish with `DOTNET_CLI_UI_LANGUAGE=tr`). Log templates, metric
  descriptions, the messages of the model tool and the comments of generated code are English only. Screen texts did not change. Code that looks at a message
  (a log or a test that compares text) must be updated to the English text, or choose Turkish through the setting.
- **Changed (breaking, authorization):** a process that sets up the batch package (`AddDeedworkBatch`) does not start outside development if no authorization policy is registered
  (the default `AllowAll`) (`CoreStartupException`): items started on behalf of a person would
  run without an authorization check. A setup without a host has no environment, so the check does not run there. `RunInBackground = false` does not change this (items can still be run with `IBatchStore.RunDue`). **Migration:** register your own
  `IAccessPolicy`, or, if the process is deliberately open to everyone, set `Deedwork:AllowAnonymousEverything=true` in the configuration (the same setting as for the web application).
  A process that does not set up the batch package and only handles messages with the system identity keeps starting without a policy; a worker that uses the module that sets up the package (for example
  `AddEnrolment` in the sample) also falls under this rule.
- **Changed (breaking, build):** new rule **DW061** (error): requesting a handler (`ICommandHandler<>`, `ICommandHandler<,>`,
  `IQueryHandler<,>`, `IListQueryHandler<,>`, `INoticeHandler<>` or a class that implements them) or `CommandPipeline<>` from outside the single gate that every request goes through (`IApp`) (constructor parameter,
  `[Inject]` / `@inject`, service provider) or running it (`Handle`, `Execute`; a call or a method group) does not build: authorization,
  static checks and the cache would be skipped. **Migration:** run the request through `IApp`. Allowed: a wrapper that wraps the same request (it implements all the
  handler interfaces of the requested type), and a command or notice handler's own pipeline. Test projects (`IsTestProject`) and the framework's projects are exempt; for any other
  case use `#pragma warning disable DW061` with a justification. The cost is only at build time.
- **New (help links):** every `DW` diagnostic carries the link `https://deedwork.github.io/rules/<CODE>` (the IDE and the build
  log show it); the `[Experimental]` markers (`DWEXP001`, `DWEXP002`) give the same address through `UrlFormat`. The pages are on the public site.
- **Packages (signing):** assemblies are unsigned (no strong name). Sibling packages access internal members (`InternalsVisibleTo`); any assembly
  that carries the allowed name gets this access. This is a deliberate trade-off (see "Packages" in the Reference).
- **New (public site and plugin):** the Claude Code plugin is installed from the public repository (`claude plugin marketplace add deedwork/deedwork.github.io`,
  `claude plugin install deedwork@deedwork`); the skills' links point to the site's pages. Security reports go through GitHub's private reporting (`SECURITY.md`). The public repository and the site opened with this release.
  The documentation is in two languages: the English on the site, the Turkish in the repository.
- **New (NuGet packages):** the framework comes as 22 packages on nuget.org for the first time (`Deedwork.*`; the list is in "Packages" in the Reference).
  Sibling packages depend on each other with an exact version (`[0.99.0]`): use them all at the same version. The analyzers, code generators and build setup
  come with the `Deedwork.Core` package and attach to every project that reaches it directly or through another package or project; nothing is written in the project.
  `<DeedworkAnalyzers>false</DeedworkAnalyzers>` turns off the analyzers and generators; an application built that way stops at startup with `CoreStartupException`
  (the build-time checks did not run). The model file (`<DeedworkModelFile>true</DeedworkModelFile>`) is written by the model tool that the package carries.
  `Deedwork.Core.Web` carries Basecoat and the list of the classes its components use; before the build they are copied to the `obj/deedwork/styles/` folder
  (the `DeedworkStyles` target); the application runs Tailwind itself (Getting started, section 1). Debug information is embedded in the DLL; source code is not
  embedded, and there is no separate symbol package. Every package carries `README.md`, `LICENSE` and `NOTICE`; the ones that contain third-party code also carry their own
  `THIRD-PARTY-NOTICES.md` (`Deedwork.Core.Web`: htmx, Basecoat; `Deedwork.Core.Web.DevTools`: elkjs). The Turkish messages are in the `tr` satellite assemblies.
- **Changed (versioning policy):** the public surface is recorded from 0.99; in 0.x a breaking change can be made by marking it "breaking" in the release note; the rule
  "a minor release only adds" binds from 1.0 (Reference, "Versioning policy").
- **New (cache rule):** **DW060** (error): a negative constant (constant expressions included) given to `[Cached(Ttl = …)]` does not build; it used to fall back
  silently to the default lifetime (`DeedworkCachingOptions.Ttl`, 30 s by default). 0 selects the default lifetime.
- **New (retention of message records):** in production (`IHostEnvironment.IsProduction()`), if no retention period is set for delivery or inbox records, a
  warning is written once at startup: `7108` (`DeedworkDeliveryOptions.Retention`), `7206` (`DeedworkInboxOptions.Retention`). The default did not
  change (without a period, records are not deleted). The inbox period should be longer than the sender's retry window.
- **Changed (experimental parts):** delivery with a mapping to a module in the same application (`AddDeedworkLocalRecipient`) is stable. Every part the
  documentation calls experimental carries `[Experimental]`: remote messaging `DWEXP001`, user flows `DWEXP002`.
- **New (public type):** `Deedwork.Core.TextIndexAttribute`: the index from which the text generator reads the text keys and languages of referenced assemblies
  (generated code writes it; not for direct use).
- **Fixed (analyzers in the IDE):** when an application references a module from another project (e.g. a rule or handler in another project, a cache
  context or personalizer in another project), IDEs such as Rider also give that project's source, while the build sees only its DLL. The analyzers and
  generators (DW025, DW013, read inference, the text generator) now look only at their own compilation's source: they do not throw in the IDE
  (`ArgumentException`) and give the same result as the build.
- **Changed (breaking, how the screens look):** the style entry line changed: the application's Tailwind entry writes
  `@import "../obj/deedwork/styles/deedwork.css";` instead of `@import "../obj/deedwork/styles/basecoat-1.0.2/basecoat-vega.css";` (the framework's style
  layer; it imports Basecoat itself). The old line still builds but does not get the framework's layer: the rules below do not apply and the menu is invisible on a wide screen (the menu's container is a closed `popover`; the rule that shows it in place is in `deedwork.css`). **Migration:** change the entry line. The screens'
  visual standard (the screen standard page, section 9.4): the focus ring has the brand colour (`--primary`) and is opaque (Basecoat's
  ring at 50% opacity stayed at 1.5:1 against the background); phone layout: a page does not overflow sideways down to 320 px, and on a narrow screen
  the menu is in a panel opened by the "Menu" button (HTML `popover`; `app.js` closes it when htmx changes the page and when the screen becomes wide);
  in an invalid field only the message and the control's border are red, the label and the option names stay ink; on a touch or narrow screen
  controls, menu and language links are at least 44 px high (36 px stays on the desktop); no text smaller than 13 px (badge, the menu's section heading);
  with reduced motion there are no transitions or animations; the first element of a full page is a "Skip to content" link (new text
  `WebTexts.SkipToContent`); the dialog's title is larger; content you read (list total, the option's description, the empty list message) is ink,
  not grey. New component `ResponsiveMenu` (the menu's container and button; a custom layout `AppShell` gets the phone layout only if it uses it, once
  per page). New parameter `Table.Label` (the name of the table's scroll region; the region also scrolls with the keyboard).
  Default classes: `MainArea` `flex-1 min-w-0 p-4 md:p-6 max-w-5xl` (`min-w-0`: a wide table scrolls its own box, not the page) and
  `tabindex="-1"`; `Navigation` gives its width and border only on a wide screen (`md:w-56 md:shrink-0 md:border-r p-4 flex flex-col gap-1`).
  Markers: list total `data-total`, the option's description `data-option-detail`, empty list `data-empty`.
- **Fixed (list field on the record page):** a list field (`FieldKind.Tags`, e.g. a role's permissions) showed the type's name
  (``System.Collections.Generic.List`1[System.String]``) on the record page; it is now one badge per item, as in the table, and the empty text for an empty
  list. `Display.Text` joins the items of a list (a non-text `IEnumerable`) with `", "` (the last safeguard for other drawings).
- **New (a request's display name):** `IRequestNames.Label(name, language)`: the display name of a registered request in the given language (to show a
  request name that comes from data, such as a role's permission, to a person); the name itself when it is not registered. The name-to-text map is
  built once on the first call (those who do not use it do not pay; no reflection per call). A class that implements `IRequestNames` itself must add this member.
- **Changed (names in the catalog):** in the developer tools' catalog the name of a command or query follows the screen model's order: `[Page]`, `[Label]`,
  `[Task]`, a single `[Action]`, otherwise the type's name (previously only `[Label]`, otherwise the type's name). The same rule as `IRequestNames.Label`, in one place.

Versions before 0.99 were unpublished pre-releases; their notes are not translated.
