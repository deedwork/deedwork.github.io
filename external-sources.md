# External data sources (Deedwork.External)

Reading from another system: an exchange rate service, address validation, LDAP, another database, a file, a cloud SDK. The framework does not
care what the source is. It treats the source as an input-output job with an unknown (non-deterministic) outcome and takes care of everything
around it: timeout, retry, circuit breaker, concurrency limit, handling "no response" the same way on every surface, record authorization before anything
leaves the process, telemetry. The developer writes only "how to read".

**In short:**

```csharp
// 1) The source: one class and one attribute. No registration line.
[ExternalSource(TimeoutSeconds = 2)]
public sealed class RateSource(HttpClient http) : IExternalSource<string, Rate?>
{
    public async Task<Rate?> Read(string currency, CancellationToken ct)
    {
        using var res = await http.GetAsync($"rates/{currency}", ct);
        if (res.StatusCode == HttpStatusCode.NotFound) return null;                                // "missing": a value
        if ((int)res.StatusCode >= 500) throw new ExternalServiceUnavailableException("rate");      // "not possible right now"
        res.EnsureSuccessStatusCode();   // anything else (for example 401, 403): an error, not retried
        var dto = await res.Content.ReadFromJsonAsync<RateDto>(ct);
        return new Rate(dto!.Currency, dto.Rate);
    }
}

// 2) The command: the read goes in its slice (the function given to the pipeline, which loads data and decides), in natural order. While it runs, no database transaction is open and no lock is held.
public class ConvertOrderPriceHandler(CommandPipeline<SalesDb> pipeline, IExternalSource<string, Rate?> rates) : ICommandHandler<ConvertOrderPrice>
{
    public Task<Outcome> Handle(ConvertOrderPrice cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
    {
        var order = await db.Orders.FindAsync([cmd.OrderId], ct);
        var rate = await rates.Read(order!.Currency, ct);
        return ConvertOrderPriceRule.Decide(cmd, order, rate);
    }, ct);
}
```

```csharp
// Program.cs: once, before or after the AddDeedworkCore calls (like the cache)
builder.Services.AddDeedworkExternal(builder.Configuration);
```

```json
// appsettings.json: the address of a source that asks for an HttpClient; optionally overrides the timeout and the other settings
"Deedwork": { "External": { "RateSource": { "BaseAddress": "https://rates.example.com/", "Timeout": "00:00:03" } } }
```

The sample application validates delivery addresses this way: the address service corrects the address, and the command handler writes the
corrected address to the event. When the address service does not respond, the shopping flow takes the `Unavailable` edge.

## The contract

```csharp
public interface IExternalSource<in TKey, TValue>
{
    Task<TValue> Read(TKey key, CancellationToken ct);
}
```

The implementer promises:

1. **Read only**, and leave no trace outside. This is what makes retrying safe. Writing to the outside (payment, email) is not an external data source: it is
   work that runs after the event (outbox, publication).
2. **No retry of its own.** Clients that retry by default (cloud SDKs, Dapr, an `HttpClient` with a resilience handler) must have it turned off;
   otherwise the retries multiply. On the `HttpClient` the framework provides, this is done automatically (see below).
3. **Pass the token all the way down** (`ct`). If it cannot, the framework still enforces the timeout, provided the read method returns its task at once (run a synchronous API on a separate task; a method that blocks before returning holds the caller past the timeout): the caller is released, the work continues in the background, and it
   counts against the concurrency limit until it finishes.
4. **"Missing" is a value** (`null`, an empty list): the rule sees it and rejects. "I cannot answer right now" is reported with `ExternalServiceUnavailableException`
   or with the mapping in the attribute (`Transient`). An exception that is neither is an **error** and is not retried.
5. **Return our own type**: the external system's raw type (DTO, SDK object) does not leave the interface.
6. **Get the credential from the provider on every call**, not read once at startup (rotating keys).

## Attribute and settings

```csharp
[ExternalSource(TimeoutSeconds = 2, Retries = 1, MaxConcurrency = 100, Transient = [typeof(LdapException)], Name = "ldap")]
```

| Field | Meaning | Default |
|---|---|---|
| `TimeoutSeconds` | Timeout per attempt. **Required** (without it, build error DW047): the developer knows the source's timeout | none |
| `Retries` | Retries on a transient result: 0 or 1. Only where a user is waiting (screen, API); never in the background (inbox, accepting a notice), where the inbox or the transport retries | 0 |
| `MaxConcurrency` | The most calls at the same time; work that timed out and was released also counts until it finishes. When full, the call does not wait, it becomes "no response" | 1000 |
| `Transient` | Exceptions counted as transient (subtypes included): retried, counted in the circuit breaker | — |
| `Name` | The source's name: the settings section, keyed injection, telemetry. Unique in the application | the class name |

`AddDeedworkExternal(builder.Configuration)` reads `Deedwork:External:{Name}` and overrides the attribute: `Timeout` (`"00:00:03"`), `Retries`, `RetryDelay`
(between two attempts, default 100 ms), `MaxConcurrency`, the circuit breaker (`BreakFailureRatio` 0.1, `BreakMinimumThroughput` 100,
`BreakSamplingDuration` 30 s, `BreakDuration` 5 s; the defaults of .NET's standard HTTP handler) and `BaseAddress`. A value that cannot be read or is
invalid throws `ArgumentException` during registration: in `AddDeedworkExternal` or, for a source found after it, in the module registration call that finds the source (also in a setup without a host). There is no reload while running.

### Registration order

You can call `AddDeedworkExternal` before or after the `AddDeedworkCore` calls (sources found later are registered with the same settings). If you
never call it, a hosted application does not start; the error text lists the classes that were not registered.

## HttpClient

For a class that asks for an `HttpClient` in its constructor, the framework gives a **named client** with the source's name:

- The address comes from `Deedwork:External:{Name}:BaseAddress` (without it, the client has no base address; the source must use an absolute address).
- The client's own timeout is **unlimited**: the framework's wrapper around the source holds the timeout (per attempt, also for work that does not listen to cancellation).
- The **resilience handlers** that the application adds to all clients (`ConfigureHttpClientDefaults(b => b.AddStandardResilienceHandler())`, for example
  Aspire's service defaults) are removed from the framework's client: the retries do not multiply. Other handlers (identity header, service discovery) stay.
  The application's other clients are not touched.
- To add a handler to the client, use the name: `services.AddHttpClient("RateSource").AddHttpMessageHandler<…>()`.

### Status code distinction

| What happened | How it is counted |
|---|---|
| Network loss, DNS (`HttpRequestException` without a status code) | Transient: retried, counted in the circuit breaker |
| 5xx | The source throws `ExternalServiceUnavailableException` (as in the example): transient |
| 404 ("missing") | The source returns `null`: a value, the rule rejects |
| 401, 403, 400 … (the exception with a status code from `EnsureSuccessStatusCode`) | Error: not retried (the credential or the request is wrong; retrying does not fix it) |

There is no HTTP helper package: the four rows above are written out explicitly inside the source.

## Other sources

- **LDAP / directory:** the "server not found" exception of the connection library is written to `Transient` (`Transient = [typeof(LdapException)]`); "user not found"
  is `null`. The connection pool is the source's own job; the credential is obtained on every call.
- **File:** a locked file or one that is temporarily unreachable is `IOException` (`Transient`); if the file not existing means "missing", it is `null`. A large file
  is not read into the command's slice; what is read is a summary of it.
- **Another database (not the application's own context):** with its own connection, read-only; the driver's transient errors (those for which `DbException.IsTransient`
  is true) are written to `Transient` or converted to `ExternalServiceUnavailableException` in the source. The application's own database is not an
  external data source: it is read in the slice with `db`, and the pipeline's write-time check protects it.
- **Cloud SDK:** turn off the SDK's own retry (contract item 2). A timeout exception is already transient (`TimeoutException`).

## Behavior

- **Command:** the external read is inside the slice, in natural order. The pipeline runs the slice (the read and the decision) outside the database transaction; at write time
  the database provider's guard (its append-condition check) verifies that the record that was read did not change in the meantime. Before the external read, authorization is asked for the records read up to that point: without
  authorization nothing leaves the process, and the result is `Forbidden`.
- **"No response"** (transient, timeout elapsed, circuit open, limit full): the source's wrapper (what callers receive instead of the class itself) throws `ExternalServiceUnavailableException` with the source's name; the single gate (the one entry point for all commands and queries)
  turns it into a result **in a command**: `Outcome.Unavailable(Service)` / `Outcome<T>.Unavailable` (the caller writes no `try/catch`). In a query
  it stays an exception (a query returns the value directly). The same on every surface: 503 on the screen and in the API, an `Unavailable(target)` edge in a user flow,
  transient in messaging (the inbox retries), `unavailable` in telemetry. The caller's cancellation is a cancellation, not "no response".
  Exception: if the database commit itself ends with such an error (a timeout, a cancellation), whether the command was written is unknown (the commit
  may have gone through and only the reply was lost): `Unavailable` is not returned; a "whether it was written is unknown" error
  (`InvalidOperationException`, with the original error inside) goes to the caller, 500 on the screen and in the API. Saying "retry" could make a client open a second record.
- **Injection:** `IExternalSource<TKey, TValue>` without a key, if the (TKey, TValue) pair belongs to a single source in the application. In an application with modules, the module takes **its own**
  source by name: `[FromKeyedServices("RateSource")] IExternalSource<string, Rate?>` (when another module's source with the same pair is added, the keyless injection is no longer available). The class itself
  cannot be requested (build error DW050): the framework's wrapper would be skipped.
- **Manual registration:** a source outside a module, or a fake source in a test:
  `services.AddDeedworkExternalSource<string, Rate?, FakeRates>("RateSource", _ => new FakeRates(), o => o.Timeout = TimeSpan.FromSeconds(1))`. Registering again with the same
  name replaces the earlier one; a manual registration takes precedence over one found through the attribute, in whichever order they are made (even if
  `AddDeedworkCore` finds the class later, it does not overwrite the fake source).
- **In tests:** when setting up a module that uses an external source in the test application, `AddDeedworkExternal()` is also called (without settings: the values in the
  attribute); without it, resolving the source fails with "[ExternalSource] classes are not registered" (the test application has no host, so no startup check runs). The fake source is then given with the same name (the example uses the test project's usual alias for the generic test application type):

  ```csharp
  await using var t = await TestApp.Start(s => s.AddDeedworkExternal()
      .AddDeedworkExternalSource<string, Rate?, FakeRates>("RateSource", _ => new FakeRates(), o => o.Timeout = TimeSpan.FromSeconds(1)));
  ```
- **Health (optional):** `services.AddHealthChecks().AddDeedworkExternalSources()`: `Degraded` if any source has an open circuit.
- **Telemetry:** trace `deedwork.external.read`, metric `deedwork.external.read.duration`; attributes are source name, result (`ok`, `unavailable`, `error`,
  `cancelled`, `forbidden`), reason (`transient`, `timeout`, `circuit_open`, `limit`, `budget`), attempt count. No key value, no personal data
  ([Telemetry: name dictionary and rules](/telemetry)).

## Request budget

When a command or query makes several outside reads one after another, each read has its own timeout, but the call as a whole has no limit:
two slow sources (2 s timeout, one retry) can stretch a command to 8 seconds. The request budget gives the whole gate call a time limit.
It is **off** by default; while it is off nothing extra happens (the clock is not read, allocations do not change).

- **Turning it on:** a general budget through the setting `Deedwork:RequestBudget` (e.g. `00:00:03`); for a single command or query
  `[RequestBudget(seconds)]` (e.g. `[RequestBudget(1.5)]`; it turns the budget on for that type even when the general setting is off). The reserve
  `Deedwork:RequestBudgetReserve` (default `0.25`) is the end part of the budget in which no outside read is made (it is left for saving and the
  response). An invalid value stops startup. The attribute on a notice, on a type that is not a command or query, on a `[SystemOnly]` command
  or with a value that is not greater than zero is a build error (DW085).
- **The arithmetic:** the clock starts when the call enters the gate (the application's clock). Work deadline = entry + budget × (1 − reserve);
  work time = budget × (1 − reserve). The budget is per gate call (one screen step can make several calls); a nested call inherits the outer
  one's deadline, uses its own budget if that is shorter, and cannot extend it.
- **What it does:** an outside read does not start after the work deadline (the source is not called); a started attempt waits for the shorter
  of the source's timeout and the time left until the deadline; a retry is made only if a whole attempt (delay + timeout) fits. The result is
  today's "did not answer": `Outcome.Unavailable` in a command, `ExternalServiceUnavailableException` in a query; 503 on screens and in the API,
  the `Unavailable(target)` edge in a flow; reason `budget` in telemetry. If the source's own timeout is shorter or equal, the reason is
  `timeout` as before.
- **What it does not do:** it does not cut database reads, the rule, access checks, saving or the commit (if the budget has run out at saving
  time, the command is still saved). It does not cut a source that blocks before returning a `Task`; abandoned work keeps running on the server
  until it ends (holding its permit). In the cache, a request that joins another request's read waits without being limited by its own time
  left; if the leader's read is cut by its budget, the joined request reads by itself. "Nothing was written" holds only for that gate call: a
  nested command may have been saved separately.
- **Circuit breaker:** a budget cut is not the source's fault and is not counted while the circuit is closed. **The cost:** if the work time
  is shorter than the source's timeout, every attempt of a broken source is cut by the budget and its circuit never opens. The application warns
  about this once, when the source is first used, not at startup (8003, with the shortest work time and its owner); keep the work time longer
  than the source's timeout. In the half-open state every outcome other than success (a budget cut, a full limit, the caller's cancellation)
  counts as a failure: the circuit stays open, only a successful attempt closes it.
- **No budget in the background:** the inbox, notice intake, batch items, seed data and scenario tests (while `RunAs.Active`) get no deadline,
  the attribute is ignored; inside a user request, a scope opened with `RunAs.Begin` lifts the budget for its duration. A hosted service that
  calls `IApp` without opening `RunAs` gets the general budget.
- **Together with the ASP.NET timeout:** keep the Deedwork budget shorter than ASP.NET's request timeout; the timeout of an attributed type's
  endpoint should also be longer than the attribute's budget. ASP.NET's cancellation counts as `Cancelled` at the gate.

## Build-time checks

| Code | Rule |
|---|---|
| DW047 | `TimeoutSeconds` is missing or not greater than zero |
| DW048 | Warning: `default`, `CancellationToken.None` or `new CancellationToken()` passed to `Read` (the read continues even if the caller gives up) |
| DW049 | The class does not implement `IExternalSource<,>`, is abstract or is an open generic type; `Retries` is not 0/1; a type in `Transient` is not an exception |
| DW050 | The source's class is requested in a constructor (the wrapper is skipped) |
| DW052 | Two sources in the same assembly have the same name |

What remains at startup (cannot be known at build time): the same name in two modules, an unregistered source, values merged with the settings.
