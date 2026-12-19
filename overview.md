# Deedwork

Deedwork is an event-based application framework for .NET 10, inspired by the dynamic consistency boundary (DCB) pattern. Every change
is made by a command: the command passes its rules, is written as events, and records are updated from the events. Commands and queries run through a single gate (`IApp`); screens and the
API call that gate, messaging and caching plug in behind it, so they behave the same on every surface. Analyzers check most rules at
build time.

## Installation

The packages are on NuGet. The smallest application takes the core, a database provider and EF Core's matching provider:

```bash
dotnet add package Deedwork.Core
dotnet add package Deedwork.Core.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

A first application step by step: [Getting started](/getting-started); then what goes where: [Code layout](/code-layout).

## Packages

| Package | What for |
|---|---|
| `Deedwork.Core` | The core: commands, queries, rules and events behind the single gate; build-time analyzers and source generators |
| `Deedwork.Core.Sqlite` | SQLite support |
| `Deedwork.Core.PostgreSql` | PostgreSQL support (including the append condition's lock) |
| `Deedwork.Core.Http` | ASP.NET Core connection: the request's user, per-request authorization, health checks |
| `Deedwork.Core.Web` | Screens generated from commands and queries (htmx, Razor on the server) |
| `Deedwork.Ui` | The screens' decisions, without addresses or HTML; `Deedwork.Core.Web` brings it along, another renderer calls the same decisions |
| `Deedwork.Core.Web.DevTools` | Developer tools: catalog, architecture diagram (development only) |
| `Deedwork.DevTools.Abstractions` | The contract through which add-ons contribute to the developer tools |
| `Deedwork.Api` | HTTP API for commands and queries (with OpenAPI) |
| `Deedwork.Caching` | Query result cache |
| `Deedwork.Caching.Redis` | The cache's shared store on Redis |
| `Deedwork.Messaging` | Messaging between modules: outbox, inbox, delivery, subscribers |
| `Deedwork.Messaging.Http` | HTTP transport between applications and webhooks (experimental) |
| `Deedwork.Messaging.RabbitMq` | RabbitMQ transport between applications (experimental) |
| `Deedwork.Messaging.Web` | Operator screens for stuck work |
| `Deedwork.Batch` | Batch jobs: command lists started by a command's decision and run in the background |
| `Deedwork.External` | External data sources: timeout, retry, circuit breaker |
| `Deedwork.Audit` | Read trail: who ran a marked query, when, and with which parameters |
| `Deedwork.OpenTelemetry` | Connects traces and metrics to OpenTelemetry |
| `Deedwork.Core.Testing` | Test helpers: the real application on a temporary database |
| `Deedwork.Core.Web.Testing` | Screen tests: the web application in process |
| `Deedwork.Core.Web.BrowserTesting` | Browser tests (Playwright, an installed Chrome) |
| `Deedwork.Ui.Testing` | A test kit for anyone writing a screen renderer: renderer-independent checks |
| `Deedwork.Messaging.Testing` | Messaging tests: delivery and inbox rounds without waiting for the background loop |

All packages ship with the same version and depend on each other with an exact version, so use them at the same version. Signing and
strong names: [Reference: No strong names](/reference#no-strong-names).

## Diagnostics

Every build warning and error (`DW001` …) has its own page: what it asks for, the right fix and the wrong one. The compiler's help
link goes there, for example <https://deedwork.github.io/rules/DW001>.

## Claude Code plugin

The skill documents for AI coding tools come as a Claude Code plugin; in a project that uses Deedwork, each developer installs it once. The
install commands, team setup, the lines for the project's `CLAUDE.md`, reviewing the agent's work, versions and other tools (Cursor, Codex):
[Build with AI agents](/ai#set-up-claude-code).

## Reading order

The pages in the order to read them; each page ends with a link to the next one.

1. [Getting started](/getting-started): the smallest working application, then a table of where to read next by need.
2. [Code layout](/code-layout): what goes where: events, the decision, parts, member and document records.
3. The guides, one topic each: [Screens](/ui-standard), [Database providers](/providers), [Messaging](/messaging),
   [Caching](/caching), [External data sources](/external-sources), [Read trail](/read-trail), [Telemetry](/telemetry),
   [Common mistakes and good practices](/best-practices), [The application's book](/book) (read one:
   [the sample application's book](/sample-book/en/)).
4. [Build with AI agents](/ai): the Claude Code plugin, the project instructions, reviewing the agent's work, and the skills for other tools.
5. [Reference](/reference): anatomy of a slice, running commands and queries, the API, multiple languages, concurrency, batch jobs,
   the diagnostics table.
6. [Rules](https://deedwork.github.io/rules/): a page for every build-time check.
7. [Changelog](/changelog); also [Security](/SECURITY) and [License](/license).
