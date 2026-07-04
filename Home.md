---
title: Home
description: Decoupled, simple systems for Unity
template: home.html
hide:
  - navigation
  - toc
---

## Start Here

- [[Getting-Started-Quick-Start|Quick Start]] - Define, register, and emit
  your first message.
- [[Concepts-Mental-Model|Mental Model]] - Choose between untargeted,
  targeted, and broadcast messages.
- [[Guides-Inspector-Overlay|Inspector Tools]] - Use diagnostics and
  base-call warnings inside Unity.
- [[Guides-Diagnostics|Message Monitor]] - Inspect emissions, trace paths, and
  registration topology.
- [[Architecture-Performance|Performance]] - Read the current published
  benchmark tables.

## Install

### OpenUPM

```bash
openupm add com.wallstop-studios.dxmessaging
```

### Git URL

```text
https://github.com/Ambiguous-Interactive/DxMessaging.git
```

See the [[Getting-Started-Install|Install Guide]] for scoped registry, Git URL, and local tarball options.

## First Message

```csharp
using DxMessaging.Core.Attributes;
using DxMessaging.Core.Extensions;
using DxMessaging.Unity;
using UnityEngine;

[DxTargetedMessage]
[DxAutoConstructor]
public readonly partial struct Heal
{
    public readonly int Amount;
}

public sealed class PlayerHealth : MessageAwareComponent
{
    protected override void RegisterMessageHandlers()
    {
        base.RegisterMessageHandlers();
        Token.RegisterGameObjectTargeted<Heal>(gameObject, OnHeal);
    }

    private void OnHeal(ref Heal message)
    {
        // Apply the heal to this player.
    }
}

public sealed class HealButton : MonoBehaviour
{
    [SerializeField]
    private GameObject _player;

    public void Click()
    {
        Heal heal = new Heal(25);
        heal.EmitGameObjectTargeted(_player);
    }
}
```

## Why Teams Use It

<div class="dx-home-feature-grid">
  <section>
    <h3>Simple primitives</h3>
    <p>Three message shapes - untargeted, targeted, broadcast - and nothing else to learn. Each contract is an explicit typed struct, and no system holds a reference to any other.</p>
  </section>
  <section>
    <h3>Easy to use</h3>
    <p>Define a struct, register a handler, emit. Registration tokens follow their owner's lifecycle, so handlers remove themselves - no manual unsubscribe, no leaked listeners.</p>
  </section>
  <section>
    <h3>Small edits, big impact</h3>
    <p>The same simple primitives decouple entire systems. Wiring a feature in is one registration; removing it is deleting that line. Interceptors, handler priorities, and global observers layer on without touching existing code.</p>
  </section>
  <section>
    <h3>High performance</h3>
    <p>Struct messages and by-ref handlers keep steady-state dispatch at zero allocation. Type-indexed routing stays O(1), with published results around 10 ns per handler.</p>
  </section>
</div>

## Next

- New to the package: [[Getting-Started|Getting Started]]
- Choosing message types: [[Concepts-Message-Types|Message Types]]
- Unity integration patterns: [[Guides-Unity-Integration|Unity Integration]]
- Debugging message flow: [[Guides-Diagnostics|Diagnostics]]
- API details: [[Reference-Reference|Reference]]
