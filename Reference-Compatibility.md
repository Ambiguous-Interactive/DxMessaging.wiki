# Compatibility

DxMessaging is render-pipeline agnostic (pure C#) and targets Unity 2021.3+. The matrix below summarizes support by Unity version and Render Pipeline.

Unity Version vs Render Pipeline

| Unity      | Built-In RP | URP        | HDRP       |
| ---------- | ----------- | ---------- | ---------- |
| 2021.3 LTS | Compatible  | Compatible | Compatible |
| 2022.3 LTS | Compatible  | Compatible | Compatible |
| 2023.x     | Compatible  | Compatible | Compatible |
| 6.x        | Compatible  | Compatible | Compatible |

Notes

- RP-agnostic: DxMessaging does not depend on rendering APIs; it works equally across Built-In, URP, and HDRP.
- Minimum version is governed by the package manifest (`unity`: 2021.3). Newer LTS versions are expected to work.
- Unity 6 migrates object identity to `EntityId` and deprecates `Object.GetInstanceID()` (it becomes a compile error in Unity 6.5). DxMessaging handles this internally: on Unity 6.4+ the dispatch key reads the non-deprecated `EntityId.ToULong(...)` accessor (keeping the same 32-bit value), and older Unity keeps `GetInstanceID()`. The package keeps building across the supported range, including Unity 6.5+ where the old API is removed.

## Architecture Pattern Compatibility

### Scriptable Object Architecture (SOA)

DxMessaging can work alongside Scriptable Object Architecture patterns, though SOA has documented limitations. See [[..-Guides-Patterns#14-compatibility-with-scriptable-object-architecture-soa|Pattern 14: SOA Compatibility]] for detailed integration strategies, code examples, and migration paths.

#### Quick summary

- [x] **Compatible** - DxMessaging can bridge with SOA systems
- **Not recommended** - SOA has scalability and maintainability concerns ([detailed critique](https://github.com/cathei/AntiScriptableObjectArchitecture))
- [x] **Best practice** - Use ScriptableObjects for immutable design data, DxMessaging for runtime events
- to See [[..-Guides-Patterns#14-compatibility-with-scriptable-object-architecture-soa|SOA Integration Patterns]] for three coexistence strategies with code examples

### Dependency Injection (DI) Frameworks

DxMessaging integrates with popular DI frameworks:

- **Zenject** - See [[..-Integrations-Zenject|Zenject Integration Guide]]
- **VContainer** - See [[..-Integrations-Vcontainer|VContainer Integration Guide]]
- **Reflex** - See [[..-Integrations-Reflex|Reflex Integration Guide]]

DI and DxMessaging complement each other: DI manages dependencies/services, DxMessaging handles event communication.

### Other Unity Frameworks

For comparisons with other messaging/event frameworks (UniRx, MessagePipe, Zenject Signals, etc.), see [[..-Architecture-Comparisons|Framework Comparisons]].
