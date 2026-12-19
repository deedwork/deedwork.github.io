# Build with AI agents

A coding agent writes with general .NET habits: `db.Add` in the handler, a service layer, the rule checked on the screen. In a Deedwork
project the build rejects these, the rule page says how to fix them, and the build warns when a command's named rule has no scenario. You
review the result in the application's book.

- **Skills:** ten documents, one per task: design (module and transaction boundaries), slices, screens, messaging, data, tests, diagnostics, the project model.
- **Build checks:** each `DW` code has a page with the right fix and the wrong one; errors fail the build, and the fix is in the code.
- **Scenarios:** given, when, then; each one runs as a test, and the book shows it as a verified example.
- **The book:** who can do what, in which order, with verified examples, without reading the code.

```bash
claude plugin marketplace add deedwork/deedwork.github.io
claude plugin install deedwork@deedwork --scope project
```

For a team: declare the marketplace in `.claude/settings.json` ([below](#set-up-claude-code)). Other tools: link `AGENTS.md`
([other tools](#other-tools)).

Have the agent run `dotnet build` and `dotnet test` from the command line: the scenario coverage runs in full only there (and in CI).

## What the agent gets

**Skill documents** (in English: only the agent reads them). Each answers a single task, with a short "do / don't" list, the smallest
correct example that compiles, and links to the pages of this site for details. They are in the public repository
`deedwork/deedwork.github.io` (folder `ai/deedwork`); each name below opens the skill on GitHub.

| Skill | When |
|---|---|
| [`deedwork-design`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-design/SKILL.md) | Before code: the rules that must hold together, the transaction boundary, one context or separate contexts, modules and projects |
| [`deedwork-feature`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-feature/SKILL.md) | A new command, query, rule, event (vertical slice) |
| [`deedwork-screens`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-screens/SKILL.md) | Screen attributes, action, form, picker, task, flow |
| [`deedwork-messaging`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-messaging/SKILL.md) | Messaging between modules and with external systems |
| [`deedwork-long-work`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-long-work/SKILL.md) | Follow-up work, timed follow-up work, batch |
| [`deedwork-data`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-data/SKILL.md) | Id, record, context, migration, "no values are generated in the database" |
| [`deedwork-caching`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-caching/SKILL.md) | Caching a query result |
| [`deedwork-testing`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-testing/SKILL.md) | Tests, and scenarios: the book's verified examples |
| [`deedwork-diagnostics`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-diagnostics/SKILL.md) | Every DW diagnostic (what it asks, the right and the wrong fix) and startup errors |
| [`deedwork-model`](https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/skills/deedwork-model/SKILL.md) | What is in the project: the catalog (a model file or the running application) |

**Rule pages.** Every build warning and error (`DW001` …) has its own page: what it asks for, an example, the right fix and the wrong one.
The compiler's help link opens it; the `deedwork-diagnostics` skill carries the same table. All of them: [rules](https://deedwork.github.io/rules/).

**The project model.** The application's catalog (commands, queries, events, records they create, change or read, named rules, modules) as
one JSON file, so the agent can look before it writes: [the model file](/reference#the-model-file-optional-for-ai-coding-tools).

## Set up Claude Code

The plugin comes from the public repository (`deedwork/deedwork.github.io`). In a project that uses it, each developer does this once per
clone (the first command registers the repository as a plugin marketplace; without it the second one fails):

```bash
claude plugin marketplace add deedwork/deedwork.github.io      # marketplace: the public repository
claude plugin install deedwork@deedwork --scope project         # plugin; written to the project's .claude/settings.json
```

For a team, declare the marketplace once in the project's `.claude/settings.json`, which you commit to the project's repository:
`claude plugin marketplace add deedwork/deedwork.github.io --scope project` writes it there, or write it by hand as below. When a developer
trusts the folder, Claude Code registers the marketplace. This setting does not install the plugin: each developer still runs the
`claude plugin install` command above once per clone.

```json
{
  "extraKnownMarketplaces": {
    "deedwork": { "source": { "source": "github", "repo": "deedwork/deedwork.github.io" } }
  },
  "enabledPlugins": { "deedwork@deedwork": true }
}
```

Then add the [project instructions](#project-instructions) below.

## Other tools

Cursor, Codex and other tools read the project's `AGENTS.md`. Link the index of the skills (when, which file) from it:
<https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/AGENTS.md>. For a copy that does not change under the project, copy
the `ai/deedwork` folder of the public repository at a release tag (for example `v0.102.0`) into the project and link the copied `AGENTS.md`;
the skill links inside it are relative, so they work in the copy.

## What the agent knows, and when

| Source | When the agent has it |
|---|---|
| Project instructions (`CLAUDE.md`, `AGENTS.md`) | Every session, from the start |
| A skill | Its description in every session; the whole skill once the task matches it and Claude Code loads it |
| The rule page or the diagnostics skill | When the build reports a DW code |
| The model file (`deedwork-model.json`) | Only when the host project turns it on, after a Debug build of the host |
| The running application's catalog (`/_deedwork/catalog.json`) | Only while the application runs in development, from the same machine |

The plugin carries skills only, so the rules every change follows (data only through events, named rules, authorization in the gate) are
in the agent's context only once a skill is loaded. The [project instructions](#project-instructions) put them in every session.

What the agent does not get from these: behaviour. The catalog lists types and names, never record data; what a rule decides is in the
rule's code and its tests.

## The correctness loop

<ol class="loop">
  <li><b>Skill</b><span>the agent writes the slice</span></li>
  <li><b>dotnet build</b><span>from the command line</span></li>
  <li><b>DW code</b><span>error or warning</span></li>
  <li><b>Rule page</b><span>the right fix, the wrong one</span></li>
  <li><b>Scenario</b><span>for each named rule</span></li>
  <li><b>dotnet test</b><span>the record is current</span></li>
  <li><b>The book</b><span>you review the result</span></li>
</ol>

1. The skill gives the shape: a command, its named rules, its events; `Apply` and `Create` only map.
2. `dotnet build` runs the analyzers and the generators. A diagnostic reported at the end of the build is not shown by the editor while
   you type, and the scenario coverage ([DW064 to DW066](/book#5-the-coverage-check-dw064-dw066)) runs in full only in a command-line
   build and in CI.
3. A DW error fails the build. The compiler's help link opens the rule page; the diagnostics skill has the same table.
4. The fix is in the code. Suppressing it (`#pragma warning disable`, `[SuppressMessage]`, `<NoWarn>`, `.editorconfig` severity `none`)
   is the wrong fix in almost every case: the startup does not check again what the build checked, so a silenced rule ships broken behaviour.
5. The build warns when a command's named rule has no scenario (DW065, in a test project that covers the application). A missing scenario
   is closed by writing it, not by silencing the check.
6. `dotnet test` runs the scenarios. `RecordIsCurrent` fails when the committed scenario record is not the declarations byte for byte.
7. The book draws the operations, who can do them, their rules and the verified examples: `/_deedwork/book`, or
   `dotnet build -t:DeedworkBook` for a static copy ([the application's book](/book)).

## Reviewing agent output

The agent's change reaches you as a pull request. Check, in this order:

- **The build and the tests ran from the command line** (in CI): only there does the scenario coverage run in full.
- **No suppression without a reason.** Look for `#pragma warning disable DW…`, `[SuppressMessage]`, `<NoWarn>`, an `.editorconfig`
  severity `none` and `<DeedworkAnalyzers>false</DeedworkAnalyzers>`. The only accepted form is a narrow `#pragma warning disable` /
  `restore` pair with the reason on the line, where the rule page says so.
- **The scenario record's diff** (`deedwork-scenarios/*.json`): the record is committed and is the book's source, so every added, changed
  or removed example shows here as given, when and then.
- **The diff of `deedwork-rules.json` and `access.json`** (the book's summary files; when the project has them on): the rules' sentences
  and codes, the operations' "Who can do it" lines. An access change the request did not ask for (for example a list opened to everyone),
  or a removed rule, shows here. The build writes the files (`dotnet build -p:DeedworkSummaryUpdate=true`); the book's
  [What changed](/book#11-what-changed) section gives the same difference in plain sentences, compared with a base.
- **Every new rejection is a named rule** with a scenario, or a waiver whose example is on another command. An unnamed rejection is a build
  error (DW019).
- **Data changes only through a command's events.** No `db.Add` in a handler, no rule checked only on the screen.
- **Authorization only in the policy, asked at the gate** (`IApp`): no permission check in an endpoint, a controller, screen code or
  the handler, and no pre-check before the gate that returns its own 403.
- **Then open the book.** Read the new or changed chapter: the order of the operations, "Who can do it", the rules marked "no example",
  "Requests in no chapter", and the warnings at the top (for example a build without the analyzers). The book's own
  [review steps](/book#10-reviewing-a-change) say the same from the book's side.

## Project instructions

Put these lines in the project's `CLAUDE.md` (at the project root). Claude Code reads it at the start of every session.

```markdown
## Deedwork
- Write data only through events of a command, keep rules pure and named,
  ask authorization only in the gate (`IApp`), and let the app (not the
  database) generate every value.
- Fix DW diagnostics in the code; never suppress them (`#pragma`, `<NoWarn>`,
  `.editorconfig`, `DeedworkAnalyzers=false`). The rule page behind the
  compiler's help link gives the right fix.
- Before you say a change is done, run `dotnet build` and `dotnet test` from
  the command line: the scenario coverage runs in full only there.
- A new named rule gets a scenario. After changing scenarios, update the record:
  `DEEDWORK_SCENARIOS_UPDATE=1 dotnet test --filter "FullyQualifiedName~RecordIsCurrent"`
- Before adding a feature, read `deedwork-model.json` in the host project.
  If it is missing or stale, build the host in Debug.
```

The last line needs the model file turned on in the host project (`<DeedworkModelFile>true</DeedworkModelFile>`;
[the model file](/reference#the-model-file-optional-for-ai-coding-tools)).

**More than one tool on the project.** Put the lines in `AGENTS.md`, next to the link to the skill index, and make `CLAUDE.md` import it
with a line of its own:

```markdown
@AGENTS.md
```

By default Claude Code reads `AGENTS.md` by itself only when there is no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the
working directory or above it; with one of them, the import brings `AGENTS.md` in. Claude Code's documentation:
[Share one file with other coding tools](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

## Limits

- **The catalog is names, not behaviour.** It lists types and names, never record data or personal data; `readsComplete: false` means a
  query may read more than listed.
- **The model file** is off by default and written only in a Debug build. The tool runs `Program.cs` up to `Build()`: the lines before
  `Build()` run (code there that connects to the database or writes a file does so). Keep it out of git: the build rewrites it, and it is
  not a source for code review.
- **The developer tools** (`/_deedwork/*`) exist only in development and answer only requests from the same machine.
- **The editor** does not show the diagnostics reported at the end of the build while you type, and the scenario coverage runs in full
  only in a command-line build and in CI.
- **The skills follow the framework version**: a project on another release pins the plugin to that release ([below](#versions-and-updates)).

## Versions and updates

The plugin's version starts with the version of the framework its skills were written for (`0.102.0`); a corrected copy of the skills for
the same framework version adds `+skills.N` (for example `0.102.0+skills.1`). Claude Code installs a new copy only when this version changes.
Auto-update is off by default for this marketplace (as for every marketplace outside Anthropic's own): turn it on in `/plugin`
(Marketplaces tab), or get the newest copy by hand with `claude plugin marketplace update deedwork` and then
`claude plugin update deedwork@deedwork`.

To stay on the skills of one framework release, pin the marketplace to that release's tag:
`claude plugin marketplace add deedwork/deedwork.github.io#v0.102.0`, or `"ref": "v0.102.0"` next to `"repo"` in the JSON above. To move a
pinned project to a newer release, remove the marketplace (`claude plugin marketplace remove deedwork`; this also uninstalls the plugin),
add it again with the new tag, then install the plugin again. The commands are described in Claude Code's documentation:
[Install and manage plugins](https://code.claude.com/docs/en/plugins/install).
