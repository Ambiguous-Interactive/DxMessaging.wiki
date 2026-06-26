# Troubleshooting -- Common Issues & Solutions

[[..-Getting-Started|Back to Index]] | [[Faq|FAQ]] | [[..-Getting-Started-Getting-Started|Getting Started]] | [[Glossary]]

---

## Not receiving messages

- Ensure your `MessageRegistrationToken` is enabled (Enable in `OnEnable`, Disable in `OnDisable`).
- Verify the category matches the emission (Untargeted vs Targeted vs Broadcast).
- Targeted/Broadcast require a valid `InstanceId`; ensure the target/source object exists when you emit.
- In Unity, confirm your `MessagingComponent` exists on sender/receiver GameObjects.
- **CRITICAL**: If inheriting from `MessageAwareComponent`, ensure your overrides call base methods:
  - **`base.RegisterMessageHandlers()`** - Call this FIRST in your override to preserve default setup (including string message demos) and parent class registrations.
  - **`base.Awake()`** - Call this if you override `Awake()`, or your token won't be created (this is the #1 cause of handlers not firing).
  - **`base.OnEnable()` / `base.OnDisable()`** - Call these so the token actually enables/disables.
  - **`base.OnDestroy()`** - Call this if you override `OnDestroy()`, or registrations leak past the component's lifetime and held references prevent GC.
  - **Never use `new` to hide Unity methods** (e.g., `new void OnEnable()`); always use `override` and call `base.*`.
  - For the complete table of guarded methods and the exact failure mode for each, see [[..-Getting-Started-Quick-Start#important-inheritance-and-base-calls|Inheritance and base calls]] in the quickstart.

## Registration timing

- **ALWAYS register message handlers in `Awake()`**, not `Start()`.
- `MessageAwareComponent` automatically calls `RegisterMessageHandlers()` in `Awake()`.
- Registering in `Awake()` ensures handlers are ready before other components' `Start()` methods run.
- If you register in `Start()`, you may miss messages emitted by other components in their `Start()` methods.

## Unexpected ordering

- Check `priority` values on registrations; lower runs earlier. Same priority is registration order.
- Interceptors always precede handlers and can cancel; confirm interceptors return `true`.

## Double registration or over-deregistration warnings

- Avoid calling stage/enable multiple times; pair registrations and lifecycles consistently.
- Review logs with `bus.Log.Enabled = true` to see the registration history.

## Allocations and boxing

- Prefer struct messages implementing the generic interfaces: `I*Message<T>`.
- Use by-ref handler overloads to avoid copies.
- Register handlers once in `Awake`/setup, not every frame: each registration allocates a small bounded amount, while steady-state dispatch is allocation-free. See the [[Faq#does-dxmessaging-allocate-memory-is-dispatch-zero-gc|allocation FAQ]].

## Emitting while disabled

- If you need to emit when a component is disabled, use a bus not tied to enable state or set `emitMessagesWhenDisabled` on `MessagingComponent`.

## Diagnostics overhead

- Diagnostics are off by default. Leave them off in release builds (`IMessageBus.GlobalDiagnosticsTargets = DiagnosticsTarget.Off`); enable them only when inspecting message history. See [[..-Guides-Diagnostics|Diagnostics]].

## Source generator did not generate Emit or handler methods

- Mark the message type `partial`. The generator emits members into a second partial declaration, which requires the keyword on your type.
- Apply a `[DxUntargetedMessage]`, `[DxTargetedMessage]`, or `[DxBroadcastMessage]` attribute, or implement the matching `I*Message` interface directly.
- An assembly definition is **not** required -- generation runs for Unity's default `Assembly-CSharp` as well as for your own `.asmdef` assemblies.
- After changing message types, let Unity finish recompiling; generated members appear once the analyzer reruns.

## Memory grows in long sessions

- Read `bus.OccupiedTypeSlots` and `bus.OccupiedTargetSlots` (or the global
  `MessageHandler.MessageBus.OccupiedTypeSlots` / `OccupiedTargetSlots`) at
  region boundaries to see whether per-type or per-target slots are the
  culprit.
- Call `MessageHandler.TrimAll(force: true)` (or `bus.Trim(force: true)`) at
  scene unload or other natural transitions. Slots that survive a forced
  trim correspond to active registrations.
- Tune the reclamation policy through `DxMessagingRuntimeSettings`. See the
  [[..-Guides-Memory-Reclamation|Memory Reclamation guide]] for tuning
  recommendations and a leak-watching pattern.

---

## Related Documentation

- **Get Unstuck**
  - to [[Faq|FAQ]] -- Common questions answered
  - to [[..-Getting-Started-Getting-Started|Getting Started]] -- Learn the basics
  - to [[Glossary]] -- Understand the terminology
- **Debug & Inspect**
  - to [[..-Guides-Diagnostics|Diagnostics]] -- Inspector tools and debugging
  - to [[..-Concepts-Listening-Patterns|Listening Patterns]] -- Verify you're listening correctly
  - to [[..-Concepts-Message-Types|Message Types]] -- Ensure you're using the right type
- **Examples**
  - to [Mini Combat sample](https://github.com/Ambiguous-Interactive/DxMessaging/blob/master/Samples~/Mini%20Combat/README.md) -- See working code
  - to [[..-Guides-Patterns|Common Patterns]] -- Real-world solutions
