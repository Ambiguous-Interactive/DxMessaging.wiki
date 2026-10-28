---
title: Home
description: Decoupled, simple systems for Unity
template: home.html
hide:
  - navigation
  - toc
---

## AI Assistance Disclosure

DxMessaging began as an original project around 2014 and remains actively developed and used today.
Over the past two years, I (wallstop) have been using LLMs to help improve the library's quality and
performance, expand its tests, and create user-facing documentation. There is always a human in
the loop: I actively review all changes and read through all user-facing copy. I share this so you
can make an informed decision about using the project.

DxMessaging is free and will remain free forever. No paid editions, paid upgrades, or feature charges.

## Start Here

- [[Getting-Started-Quick-Start|Quick Start]] - Define, register, and emit
  your first message.
- [[Concepts-Mental-Model|Mental Model]] - Choose between untargeted,
  targeted, and broadcast messages.
- [[Guides-Diagnostics#message-monitor|Message Monitor]] - Inspect emissions,
  filters, contexts, and captured call sites.
- [[Guides-Diagnostics#flow-graph|Flow Graph]] - Inspect loaded-scene
  `MessagingComponent` routes and delivery evidence.
- [[Guides-Inspector-Overlay|Inspector Tools]] - Catch base-call mistakes and
  inspect component-local diagnostics.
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

## Why Teams Use It

<div class="dx-home-feature-grid">
  <section>
    <h3>Simple primitives</h3>
    <p>Choose untargeted, targeted, or broadcast messages. Senders and receivers share a typed message contract.</p>
  </section>
  <section>
    <h3>Easy to use</h3>
    <p>Define a message, register a handler, and emit. MessageAwareComponent owns registration cleanup through its Unity lifecycle. Plain C# owners enable and dispose their registration tokens.</p>
  </section>
  <section>
    <h3>Small edits, big impact</h3>
    <p>The same simple primitives decouple entire systems. Wiring a feature in is one registration; removing it is deleting that line. Interceptors, handler priorities, and global observers layer on without touching existing code.</p>
  </section>
  <section>
    <h3>High performance</h3>
    <p>Ordinary typed steady-state struct dispatch is allocation-free. Global accept-all handlers box structs, and emission-site stack-trace capture allocates. See the performance page for measured scenario costs.</p>
  </section>
</div>

See the [[Reference-Faq#does-dxmessaging-allocate-memory-is-dispatch-zero-gc|allocation contract and exceptions]]
before choosing a dispatch path or enabling diagnostics.

## Next

- New to the package: [[Getting-Started|Getting Started]]
- Choosing message types: [[Concepts-Message-Types|Message Types]]
- Unity integration patterns: [[Guides-Unity-Integration|Unity Integration]]
- Debugging message flow: [[Guides-Diagnostics|Diagnostics]]
- API details: [[Reference-Reference|Reference]]
