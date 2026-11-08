# Getting Started with DxMessaging

[[Getting-Started|Back to Index]] | [[Getting-Started-Visual-Guide|Visual Guide]] | [[Getting-Started-Quick-Start|Quick Start]] | [[Reference-Faq|FAQ]]

---

This guide covers the basics of DxMessaging. By the end, you'll understand what DxMessaging is, when it might be useful, and how to use it in your Unity projects.

## Your Goal

By the end of this guide, you will:

- Understand the three message types and when to use each
- Write your first message handler in Unity
- Know when to use DxMessaging vs. traditional events
- Avoid common beginner mistakes

## Table of Contents

- [What is DxMessaging?](#what-is-dxmessaging)
- [Quick Start](#quick-start)
- [Message Types](#message-types)
- [Common Patterns](#common-patterns)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Quick Reference](#quick-reference)

## What is DxMessaging?

**Picture this:** You're building a Unity game. Your player takes damage. Now you need to:

- Update the health bar UI
- Play a damage sound
- Show a damage number popup
- Track damage for analytics
- Check if an achievement unlocked
- Maybe trigger a tutorial tip

**One approach:** The Player script needs references to all 6 systems. Or they all need references to the Player. This can create tight coupling.

**With DxMessaging:** The Player emits one message: `TookDamage(25)`. Interested systems receive it through subscriptions. The sender depends on the message type. A `MessageAwareComponent` receiver owns registration cleanup through its Unity lifecycle.

---

**Technical summary:** DxMessaging is a type-safe messaging system that provides an alternative to C# events, UnityEvents, and global event buses.

**Think of it as:** An alternative event system designed for larger projects.

### What you get

- **Subscription ownership** - `MessageAwareComponent` manages its token; plain C# owners dispose their tokens
- **Predictable execution** - priority-based ordering, see exactly what runs when
- **Message inspection** - Inspect [[Guides-Diagnostics#message-monitor|recent emissions]] and
  [[Guides-Diagnostics#flow-graph|loaded-scene component routes]] in the Editor
- **Designed to scale** - works for prototypes and larger codebases

For plain C# owners, enable the token after staging registrations and dispose it when the owner
scope ends. See the [[Concepts-Listening-Patterns#development-debug-dump|plain C# observer example]].

## Quick Start

> **Handler version:** These examples use the 4.0 `in` signature. With a 3.x package, use
> `ref DamageRequested message` for the receiver callback parameter instead. Keep the registration
> and emission calls unchanged. See the [[Guides-Migration-Guide#migrating-to-400|4.0 migration guide]].

1. Define the command

```csharp
using DxMessaging.Core.Attributes;

[DxTargetedMessage]
[DxAutoConstructor]
public readonly partial struct DamageRequested
{
    public readonly int Amount;
}
```

1. Register the receiver

```csharp
using DxMessaging.Unity;
using UnityEngine;

public sealed class DamageReceiver : MessageAwareComponent
{
    public int Health { get; private set; } = 100;

    protected override void RegisterMessageHandlers()
    {
        base.RegisterMessageHandlers();
        _ = Token.RegisterGameObjectTargeted<DamageRequested>(gameObject, OnDamageRequested);
    }

    private void OnDamageRequested(in DamageRequested message)
    {
        Health = Mathf.Max(0, Health - Mathf.Max(0, message.Amount));
    }
}
```

1. Send the command from a physics event

```csharp
using DxMessaging.Core.Extensions;
using UnityEngine;

public sealed class Hazard : MonoBehaviour
{
    public int Damage = 25;

    private void OnTriggerEnter(Collider other)
    {
        DamageRequested request = new DamageRequested(Damage);
        request.EmitGameObjectTargeted(other.gameObject);
    }
}
```

On the hazard GameObject, enable **Is Trigger** on its collider and add a kinematic `Rigidbody` with
**Use Gravity** disabled. Put `DamageReceiver` and the entering collider on the same target
GameObject. The hazard knows only that exact object. It does not know whether the object is a
player, enemy, or breakable prop, and the receiver does not know which hazard sent the request.

### Important: Inheritance and base calls

> **Important**
>
> If you override `Awake`, `OnEnable`, `OnDisable`, `OnDestroy`, or `RegisterMessageHandlers` on a `MessageAwareComponent`, your override **must** call the matching base method first. Forgetting any of them silently breaks message dispatch on the component -- no errors, no compile failure, just dead handlers. The Roslyn analyzer raises DXMSG006 and the [[Guides-Inspector-Overlay|Inspector overlay]] shows a HelpBox once the code is on disk.

For the full table of guarded methods and the exact failure mode for each, see [[Getting-Started-Quick-Start#important-inheritance-and-base-calls|Inheritance and base calls]] in the quickstart and [[Reference-Analyzers#dxmsg006-missing-base-call|DXMSG006 in the analyzer reference]].

## Message Types

### New to messaging? Use this decision tree

```text
Is it a global announcement? (pause, settings, scene load)
  -> Use UNTARGETED

Are you commanding a specific entity? (heal Player, open Chest #3)
  -> Use TARGETED

Is an entity announcing something happened? (Enemy died, Chest opened)
  -> Use BROADCAST
```

#### Examples

```csharp
// Untargeted: "Everyone, the game paused!"
[DxUntargetedMessage]
public partial struct GamePaused { }

// Targeted: "Player, heal yourself by 50!"
[DxTargetedMessage]
public partial struct Heal { public int amount; }

// Broadcast: "I (Enemy #3) just died!"
[DxBroadcastMessage]
public partial struct EnemyDied { public string enemyName; }
```

**Need more detail?** See the [[Getting-Started-Visual-Guide|Visual Guide]] for additional explanations, or [[Concepts-Message-Types|Message Types]] for technical details.

## Common Patterns

### Example use cases

- **UI reacting to gameplay** - Health bar updates when player takes damage (without UI knowing about Player)
- **Achievement systems** - Track ALL kills across ALL enemies with ONE listener
- **Cross-system coordination** - Scene transitions coordinate audio, save system, and UI automatically
- **Input handling** - Decouple input system from player controller
- **Analytics** - Track all events without polluting gameplay code

**Want code examples?** See [[Guides-Patterns|Patterns]] for example patterns and [[Concepts-Listening-Patterns|Listening Patterns]] for additional techniques.

## Troubleshooting

### "My handler isn't being called"

Checklist:

1. Did you call `base.RegisterMessageHandlers()` first?
1. Is your component enabled in the scene?
1. Are you emitting to the right target? (Check GameObject vs Component)
1. For a loaded-scene `MessagingComponent`, check Flow Graph - does the receiver
   route show up? For direct bus/token registrations, check bus logs and counters.

### "My message is firing twice"

- Check if you accidentally registered the same handler multiple times
- Make sure you're calling `base.RegisterMessageHandlers()` only once

### "I get a compile error on `[DxAutoConstructor]`"

- Did you mark the struct as `partial`? (required for code generation)
- Example: `public readonly partial struct MyMessage`

### "Which message type should I use"

- See the decision tree in [Message Types](#message-types) above
- When in doubt, start with `Broadcast` - it's the most flexible

**Still stuck?** See [[Reference-Troubleshooting|Troubleshooting]] for the complete guide or [[Reference-Faq|FAQ]] for common questions.

## Next Steps

- [[Concepts-Mental-Model|Mental Model]] - Understand the philosophy behind DxMessaging
- [[Getting-Started-Visual-Guide|Visual Guide]]
- [[Reference-Quick-Reference|Quick Reference]]
- [[Guides-Diagnostics|Diagnostics]]
- [[Concepts-Interceptors-And-Ordering|Interceptors and Ordering]]

## Quick Reference

```csharp
// Listen
_ = Token.RegisterBroadcastWithoutSource<TookDamage>(OnAnyDamage);
_ = Token.RegisterGameObjectTargeted<Heal>(playerGO, OnHealRequested);

// Emit (broadcasts always require a source)
var damage = new TookDamage(25);
damage.EmitGameObjectBroadcast(gameObject);  // this GameObject is the source
var heal = new Heal(10);
heal.EmitGameObjectTargeted(playerGO);
```
