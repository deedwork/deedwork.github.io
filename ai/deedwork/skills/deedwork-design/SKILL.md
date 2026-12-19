---
name: "deedwork-design"
description: "Use before writing code for a new Deedwork app or module, or for work that touches several records, to decide the boundaries first: which rules must hold together, where the transaction boundary goes, one database context or separate contexts, how modules map to projects, and how the need splits into records, commands, events and rules. Covers the one-context layout (modules in separate projects sharing one context, one transaction through a decision method a module exposes) and the separate-context layout (messaging). Produces one document, Features/Name.spec.md, with five fixed headings and open questions; no code until the user approves."
when_to_use: "A new app or module, a business need that changes records of more than one module, or the question 'separate module or separate database?'. Not for adding one command to an existing module (deedwork-feature)."
metadata:
  author: "Deedwork"
  tags: "design, module boundaries, transactions, architecture, deedwork"
---

# Deedwork design: boundaries before code

A command opens **one context and one transaction** (`CommandPipeline<TDb>`): all its events are written together or not at all. So the
transaction boundary is the **context**, not the project. Decide the boundaries first, get the user's approval, then write code with
`deedwork-data` (ids, records, the context) and `deedwork-feature` (commands, rules, events).

## Decision order

1. **Rules that must be true together.** Write each business rule as one sentence and mark the ones that must never be broken, not even for
   a moment. Example: "an order never takes more stock than there is" ties the order and the stock.
2. **Transaction boundary.** Records named by one such rule are written in the same transaction. A rule that may be true a little later
   (a welcome e-mail, a report, the other system's copy) does not need one.
3. **Context.** One transaction means one context (one database). Records that are never in the same rule can live in separate contexts.
4. **Modules and projects.** Split code for ownership and readability. Modules in separate projects can still share one context.
5. **Records, commands, events, rules.** Per command: which records it reads, which named rules can reject it, which events it emits, and
   which record each event creates or changes (`deedwork-feature`).

## Choose the layout

| Layout | Gain | Cost |
|---|---|---|
| **One context, one transaction** (modules may be separate projects) | All or nothing, immediately; concurrent writers get a conflict, never a half-written state | One database for those modules; they share a schema and release together; the compiler does not stop one module reading another's table (add the architecture test below); messages the modules publish go out under one module name per context (`AddDeedworkOutbox`), so splitting a module into its own context later changes its message type names (`{prefix}.{module}.{Name}.v{n}`) and every receiver's mapping with them |
| **Separate contexts with messaging** (`deedwork-messaging`) | Each module can have its own database, app and release; a module can be replaced or be an external system | Eventually consistent (the other side changes a little later); "no" from the other side comes back as an event and needs a compensating step; outbox and inbox to set up |
| **Work that touches many records** (`deedwork-long-work`) | The command stays small (at most 10 events); follow-up work or a batch does the rest | Not one transaction: the rest happens later, item by item |

**Separate contexts on one physical database** (tried on PostgreSQL): give each context its own schema (`modelBuilder.HasDefaultSchema("readers")`).
Then each has its own records and its own framework tables (event log, outbox, inbox), and a message reached the other context once.
Without it both contexts map the framework tables to the same names, and the second context's tables are not created (without migrations
`EnsureReady` creates tables only in an empty database). SQLite has no schemas: one file per context. Migrations of two contexts on one database were
not tried.

Both main layouts are legitimate. Pick by the rules in step 1, not by the number of projects. External user management (accounts, logins)
is usually a separate system: it rarely shares a rule with the business records, so it fits a separate context or an external source.

## The one-context layout

Projects: **Data** (the context, the records, the ids), one project per **module** (its commands, rules and events), and the **host**.
The modules reference Data; Data cannot reference the modules.

```csharp
// Shop.Data: the one context of the Stock and Sales modules. The modules reference this project; it cannot reference them.
public sealed class ShopDbContext(DbContextOptions<ShopDbContext> options) : VersionedDbContext(options)
{
    public DbSet<StockItem> StockItems => Set<StockItem>();   // owned by Stock
    public DbSet<Order> Orders => Set<Order>();               // owned by Sales
    public DbSet<EventLogRow> EventLog => Set<EventLogRow>();

    protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder) =>
        configurationBuilder.UseDeedworkConventions(typeof(ShopDbContext).Assembly);

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<StockItem>().HasKey(s => s.StockItemId);
        modelBuilder.Entity<Order>().HasKey(o => o.OrderId);
        modelBuilder.Entity<Order>().HasIndex(o => o.StockItemId);
        // names only this assembly; the startup also checks the modules' events (every AddDeedworkCore assembly)
        modelBuilder.UseDeedworkModel(typeof(ShopDbContext).Assembly);
    }
}
```

The host registers every project, Data too (otherwise `IIdProvider<…>` of its ids cannot be resolved). At startup the framework checks
the events of every registered assembly against the context its handlers use, so a module's faulty event is caught whichever module it is in.
**Version:** from 0.102.0 the startup checks the events of every registered assembly. On 0.101.0 only the data project's own events are
checked: a module's faulty event (for example one that creates a record the context does not map) passes the startup and fails the first
time it is emitted (the command throws, nothing is written). On that version, run every command of every module once in a test
(`deedwork-testing`), so that first time is in the test, not in production.

```csharp
public static class ShopServices
{
    /// <summary>The host registers every project of the one-context layout, the data project too (its ids need their generators).</summary>
    public static IServiceCollection AddShop(this IServiceCollection services) =>
        services
            .AddDeedworkCore(typeof(ShopDbContext).Assembly)   // Shop.Data: ids
            .AddDeedworkCore(typeof(Stocks).Assembly)          // Shop.Stock
            .AddDeedworkCore(typeof(PlaceOrder).Assembly);     // Shop.Sales
}
```

A module offers others a **decision method**: not a command, a method that runs inside the caller's decision and returns a rejection or the
events to publish. The caller calls it **once per command, with everything the command asks for** (every line). Events apply only after the
decision, so a second call for the same record in the same command reads the old value: two calls of 6 and 7 against a stock of 10 both
pass, and 13 is sold. The method sums the lines of the same record and returns at most one event per record. A decision method that
decides on absence or a count (no overlapping booking of a room, how many orders an item has) guards the read with
`await db.DependsOn(id, ct)`: the id's tag moves with every event that carries that id, from any command of any module, whatever record
the event creates; one written in between makes the caller's command a conflict (`deedwork-feature`, "Guard decisions on absence").

```csharp
// Shop.Stock: what this module offers other modules. Not a command: it runs inside the caller's decision and returns either a rejection
// or the events to publish, so the caller writes them in its own transaction.
public record StockReserved(StockItemId StockItemId, int Remaining) : IChanges<StockItem>
{
    public void Apply(StockItem item) => item.Quantity = Remaining;
}

public record StockLine(StockItemId StockItemId, int Quantity);

public static class StockRules
{
    public static readonly Rule Exists = new("The stock item does not exist");
    public static readonly Rule Enough = new("Not enough stock");
}

public static class Stocks
{
    // Once per command, with every line: events apply after the decision, so a second call would read the same item's old stock.
    // Lines of the same item are summed; at most one event per item.
    public static async Task<(Rule? Refused, IReadOnlyList<StockReserved> Reserved)> Reserve(ShopDbContext db, IReadOnlyCollection<StockLine> lines,
        CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(db);
        ArgumentNullException.ThrowIfNull(lines);
        var reserved = new List<StockReserved>();
        foreach (var line in lines.GroupBy(l => l.StockItemId, (id, same) => new StockLine(id, same.Sum(l => l.Quantity))))
        {
            if (await db.StockItems.FindAsync([line.StockItemId], ct) is not { } item) return (StockRules.Exists, []);
            if (item.Quantity < line.Quantity) return (StockRules.Enough, []);
            reserved.Add(new StockReserved(line.StockItemId, item.Quantity - line.Quantity));
        }
        return (null, reserved);
    }
}
```

The caller publishes those events together with its own in one `Decision.Emit`: one transaction. A rejection, a failure while applying the
second event, or a concurrent change (a conflict) writes nothing.

```csharp
// Shop.Sales: the order and the stock decrease are written together or not at all.
[Label("Place order")]
public record PlaceOrder([Label("Stock item")] StockItemId StockItemId, [Label("Quantity"), Min(1)] int Quantity) : ICommand<OrderId>;

public record OrderPlaced(OrderId OrderId, StockItemId StockItemId, int Quantity) : ICreates<Order>
{
    public Order Create() => new() { OrderId = OrderId, StockItemId = StockItemId, Quantity = Quantity };
}

public sealed class PlaceOrderHandler(CommandPipeline<ShopDbContext> pipeline, IIdProvider<OrderId> ids) : ICommandHandler<PlaceOrder, OrderId>
{
    public Task<Outcome<OrderId>> Handle(PlaceOrder cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
    {
        var (refused, reserved) = await Stocks.Reserve(db, [new(cmd.StockItemId, cmd.Quantity)], ct);
        return refused is not null ? Decision.Reject(refused)
            : Decision.Emit([new OrderPlaced(await ids.Next(db, ct), cmd.StockItemId, cmd.Quantity), .. reserved]);
    }, events => events.OfType<OrderPlaced>().Single().OrderId, ct);
}
```

**A nested command is not the answer.** Calling `IApp.Execute(new AddStockItem(…))` from inside a handler runs it in its own scope and its
own transaction: it is written even if the outer command is then rejected. Inside a unit the framework processes as one transaction (an
incoming message, a batch item) nested commands are refused (`NestedCommandException`).

**The compiler does not keep modules apart in one context.** Sales could read `db.StockItems` directly and bypass Stock's rules. Guard the
boundary with an architecture test (plain reflection, no extra package):

```csharp
[Fact(DisplayName = "each module reads only its own records from the shared context")]
public void ModulesReadOnlyTheirOwnRecords()
{
    var owner = new Dictionary<Type, Assembly>
    {
        [typeof(StockItem)] = typeof(Stocks).Assembly,
        [typeof(Order)] = typeof(PlaceOrder).Assembly,
    };
    foreach (var module in owner.Values.Distinct())
        Assert.All(RecordsReadBy(module, typeof(ShopDbContext)), record => Assert.Same(owner[record], module));
    Assert.Contains(typeof(StockItem), RecordsReadBy(typeof(Stocks).Assembly, typeof(ShopDbContext)));   // the check sees reads
}

/// <summary>The records whose DbSet property (or Set&lt;T&gt;()) of the context the module's code calls; lambdas and async bodies included.</summary>
static HashSet<Type> RecordsReadBy(Assembly module, Type context)
{
    const BindingFlags all = BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.Static | BindingFlags.DeclaredOnly;
    var records = new HashSet<Type>();
    foreach (var type in module.GetTypes())
    foreach (var method in type.GetMethods(all).Cast<MethodBase>().Concat(type.GetConstructors(all)))
    {
        var il = method.GetMethodBody()?.GetILAsByteArray() ?? [];
        for (var i = 0; i + 4 < il.Length; i++)
        {
            if (il[i] is not (0x28 or 0x6F)) continue;   // call, callvirt (a stray byte resolves to nothing or to another method)
            MethodBase? called;
            try { called = module.ManifestModule.ResolveMethod(BitConverter.ToInt32(il, i + 1), type.GetGenericArguments(), null); }
            catch (ArgumentException) { continue; }
            if (called is MethodInfo { ReturnType: { IsGenericType: true } set } getter && getter.DeclaringType?.IsAssignableFrom(context) == true
                && set.GetGenericTypeDefinition() == typeof(DbSet<>))
                records.Add(set.GetGenericArguments()[0]);
        }
    }
    return records;
}
```

The developer tools know a module by its context: in this layout both modules show as one module (the context). Their lists of a command's
events and rules are found at build time, in the command's own project only. So the catalog misses two things here, with no warning:
`StockReserved`, created inside another project's decision method, is not listed under `PlaceOrder` and shows with no command that emits
it; and a rule that reaches `Decision.Reject` through a variable (`refused`) is not listed either. Write those events and rules in the spec
and cover them with tests; do not read the catalog as complete for this layout.

## Output

Before any code, write **one document**: `Features/<Name>.spec.md` (one file per business need, `<Name>` in PascalCase, for example
`Features/PlaceOrder.spec.md`; no other files). It has the title and exactly these five section headings, in this order, filled with
framework concepts:

| Heading | What goes in it |
|---|---|
| `# Features: <name>` | The title |
| `## Business Context:` | The business need, and the rules that must be true together (why they belong together) |
| `## Functional Requirements:` | Records, commands, events, lists/queries: who decides, which event creates or changes which record |
| `## Validation Rules:` | Named rules and field checks, each tied to its record or command, and whether it is a static check or a rule at the gate |
| `## Technical constraints:` | The transaction boundary, the context and module decision with reasons, the project layout, performance notes |
| `## Output:` | Screens, API, and the messages to other modules; at its end the open questions and the closing line |

The **open questions** (one per business assumption the decision depends on) go at the end of the `## Output:` section, as a paragraph
that starts with `Open questions:`. They get no heading of their own: a `## Open questions` heading is a sixth heading and breaks the
format. The document's last line is "No code before approval." A short example, the Shop of this skill:

```markdown
# Features: PlaceOrder
## Business Context:
Customers order stock items. "An order never takes more stock than there is" must hold at every moment, even for two orders of
the last item at once: it ties Order (Sales) and StockItem (Stock), so they are written together.
## Functional Requirements:
- Records: StockItem (Stock), Order (Sales); ids StockItemId, OrderId.
- Command PlaceOrder(StockItemId, Quantity) → OrderId, decided by Sales with Stock's decision method Stocks.Reserve(lines), called
  once with all the order's lines (it sums lines of the same item).
- Events: OrderPlaced creates Order; StockReserved changes StockItem (Remaining), one per item. All in one Decision.Emit.
- Query: the order list.
## Validation Rules:
- Quantity at least 1: `[Min(1)]` on PlaceOrder.Quantity, a static check (runs at the gate before the handler; also shown in the form).
- StockRules.Exists "The stock item does not exist", StockRules.Enough "Not enough stock": named rules at the gate (in Stocks.Reserve).
- A concurrent change of the same StockItem: conflict, nothing written.
## Technical constraints:
- One context (ShopDbContext, project Shop.Data), one transaction: the rule above names both records.
- Projects: Shop.Data (context, records, ids), Shop.Stock, Shop.Sales (references Stock), host registers all three.
- Architecture test: each module reads only its own records. One command writes 2 events (limit 10).
## Output:
- Screens: "Place order" on the stock item page; the order list.
- API: the same command and query through the gate.
- Messages: none (no other context involved).

Open questions: May stock go negative for a back-order? Can one order hold several items?
No code before approval.
```

Wait for approval. Then: `deedwork-data` for ids, records and the context; `deedwork-feature` for each slice; `deedwork-messaging` for
anything that crosses a context.

## Don't

| Don't | Why | Instead |
|---|---|---|
| Split contexts because the code is in separate projects | The transaction boundary is the context; the split loses all-or-nothing | One context shared by the module projects |
| Share one context with a module that shares no rule with the others | It couples schema and releases for nothing | A separate context with messaging |
| Call a decision method once per line, twice for the same record | Events apply after the decision: the second call reads the old value, both pass (6 + 7 from a stock of 10) | One call with every line; the method sums per record, one event each |
| Run another module's command from a handler to get one transaction | The inner command is written separately | The other module's decision method, one `Decision.Emit` |
| Read another module's table in one context | Bypasses that module's rules; the compiler allows it | Call its decision method or query; keep the architecture test |
| Write code before the user approved the design | The boundary is the most expensive decision to change later | The spec document and open questions first |

## Read more

- Skills `deedwork-data`, `deedwork-feature`, `deedwork-messaging`, `deedwork-long-work`.
- [Messaging](https://deedwork.github.io/messaging) (the separate-context layout).
