# Deedwork rules

Every code the Deedwork analyzers and the experimental APIs report, with its default severity. Each page says what the rule wants, shows an example, and gives the right fix and the wrong one.

The help link the compiler shows next to a code opens its page here. The `deedwork-diagnostics` skill carries the same table for coding agents ([Build with AI agents](/ai)).

## Analyzer rules

| Code | Severity | Title |
|---|---|---|
| [DW001](/rules/DW001) | Error | The record's key is not an id type |
| [DW002](/rules/DW002) | Error | The event does not carry the id of the record it changes or creates |
| [DW003](/rules/DW003) | Error | The record's id in the event can be left empty |
| [DW004](/rules/DW004) | Error | Business code reads an \[OutsideEvents\] table |
| [DW005](/rules/DW005) | Warning | Untracked read in a rule without DependsOn |
| [DW006](/rules/DW006) | Error | EF lookup in a form that is not intercepted |
| [DW007](/rules/DW007) | Info | Type was not written to the catalog |
| [DW008](/rules/DW008) | Off (Warning) | Apply/Create only maps |
| [DW009](/rules/DW009) | Error | The event changes or creates a part of a record on its own |
| [DW010](/rules/DW010) | Error | The id contract does not name its own type |
| [DW011](/rules/DW011) | Error | The id type cannot be completed in the short form |
| [DW012](/rules/DW012) | Warning | Events coming from the input are limited per command |
| [DW013](/rules/DW013) | Error | Cached result depends on a person-dependent service |
| [DW014](/rules/DW014) | Error | Cached query in a rule |
| [DW015](/rules/DW015) | Error | Dependency of a cached query |
| [DW016](/rules/DW016) | Error | Type entering the cache is mutable |
| [DW017](/rules/DW017) | Error | Cache definition does not match |
| [DW018](/rules/DW018) | Error | Sorting or filtering by a field that varies by person |
| [DW019](/rules/DW019) | Error | Unnamed rejection |
| [DW020](/rules/DW020) | Error | The rule's code is ambiguous |
| [DW021](/rules/DW021) | Error | Static check definition is invalid |
| [DW022](/rules/DW022) | Error | OnConfiguring base is not called |
| [DW023](/rules/DW023) | Error | Sort key type is not supported |
| [DW024](/rules/DW024) | Error | Stored type name is too long |
| [DW025](/rules/DW025) | Error | Same rule code twice |
| [DW026](/rules/DW026) | Error | Screen definition is invalid |
| [DW027](/rules/DW027) | Error | Messaging definition is invalid |
| [DW028](/rules/DW028) | Error | Event definition is invalid |
| [DW029](/rules/DW029) | Error | Screen definition is invalid (across all pages of the assembly) |
| [DW030](/rules/DW030) | Error | Same publication name |
| [DW031](/rules/DW031) | Error | Same event name |
| [DW032](/rules/DW032) | Warning | Request cannot be exposed in the API |
| [DW033](/rules/DW033) | Error | Translation missing |
| [DW034](/rules/DW034) | Error | Template placeholders do not match |
| [DW035](/rules/DW035) | Error | Orphan translation |
| [DW036](/rules/DW036) | Error | Translation file cannot be read |
| [DW037](/rules/DW037) | Error | Text class is invalid |
| [DW038](/rules/DW038) | Warning | Message cannot be translated |
| [DW039](/rules/DW039) | Error | The rule's template and the rejection's values do not match |
| [DW040](/rules/DW040) | Error | Same stored name |
| [DW041](/rules/DW041) | Warning | Subscribing to Deedwork telemetry by name |
| [DW042](/rules/DW042) | Error | Type in a messaging registration is not a publication or notice |
| [DW043](/rules/DW043) | Error | User flow shape is invalid |
| [DW044](/rules/DW044) | Error | User flow types or edges are invalid |
| [DW045](/rules/DW045) | Error | User flow graph or values are invalid |
| [DW046](/rules/DW046) | Error | A secret field is carried in the user flow |
| [DW047](/rules/DW047) | Error | External source has no timeout |
| [DW048](/rules/DW048) | Warning | No token given to an external read |
| [DW049](/rules/DW049) | Error | External source definition is invalid |
| [DW050](/rules/DW050) | Error | External source class is requested directly |
| [DW051](/rules/DW051) | Warning | Conditional lookup in a rule without DependsOn |
| [DW052](/rules/DW052) | Error | Same external source name |
| [DW053](/rules/DW053) | Error | The record has no version field |
| [DW054](/rules/DW054) | Error | The framework's public name does not carry the Deedwork prefix |
| [DW055](/rules/DW055) | Error | Prefill definition is invalid |
| [DW056](/rules/DW056) | Error | \[Audited\] only on a query |
| [DW057](/rules/DW057) | Error | View or separate list definition is invalid |
| [DW058](/rules/DW058) | Error | The entity of the view or separate list is not in this assembly |
| [DW059](/rules/DW059) | Error | Batch item is invalid |
| [DW060](/rules/DW060) | Error | Cache lifetime is negative |
| [DW061](/rules/DW061) | Error | Handler or command pipeline used outside the gate |
| [DW062](/rules/DW062) | Error | Book chapter definition is invalid |
| [DW063](/rules/DW063) | Off (Warning) | A request is in no chapter |
| [DW064](/rules/DW064) | Warning | Test project has no scenarios |
| [DW065](/rules/DW065) | Warning | A command's rule has no example / A subscriber's branch has no example |
| [DW066](/rules/DW066) | Error | Scenario declaration is inconsistent |
| [DW067](/rules/DW067) | Warning | A request or event in the book has no display name |
| [DW068](/rules/DW068) | Error | \[Title\] is misplaced |
| [DW069](/rules/DW069) | Info | The record's title looks like a code |
| [DW070](/rules/DW070) | Error | The book's rules file (deedwork-rules.json) is not current |
| [DW071](/rules/DW071) | Error | The event's effect method does not implement an effect interface |
| [DW072](/rules/DW072) | Error | The event declares more than one ICreates or more than one IChanges |
| [DW073](/rules/DW073) | Error | The effect interface's type argument is not a record or a part |
| [DW074](/rules/DW074) | Error | The event does not declare its effect |
| [DW075](/rules/DW075) | Error | The event carries a record's or a part's object |
| [DW076](/rules/DW076) | Error | Apply creates a new root record |
| [DW077](/rules/DW077) | Error | Apply changes the content of a document record |
| [DW078](/rules/DW078) | Error | The owner of a member record is not a root record with an id key |
| [DW079](/rules/DW079) | Error | A member record needs a single non-nullable field for its owner's id |
| [DW080](/rules/DW080) | Error | \[MemberOf\] on a part |
| [DW081](/rules/DW081) | Error | A member record declares more than one owner |
| [DW082](/rules/DW082) | Error | The event does not carry the id of a member's owner |
| [DW083](/rules/DW083) | Error | The membership chain is deeper than two levels |
| [DW084](/rules/DW084) | Error | Apply changes a member's owner |
| [DW085](/rules/DW085) | Error | Invalid request budget |
| [DW086](/rules/DW086) | Warning | Screen-only scope in application code |

## Other codes

| Code | Kind | Title |
|---|---|---|
| [DWEXP001](/rules/DWEXP001) | Experimental API | Remote messaging is experimental |
| [DWEXP002](/rules/DWEXP002) | Experimental API | User flows are experimental |

## Removed codes

Codes earlier versions reported; their pages stay for those versions' help links.

| Code | Removed in | Title |
|---|---|---|
| [DWS001](/rules/DWS001) | 0.100.0 | Unused parameter hint hidden on an event's Apply/Create |
