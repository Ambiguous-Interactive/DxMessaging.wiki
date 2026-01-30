# Concepts

[[..|← Documentation Home]] | [[..-Getting-Started-Getting-Started|Getting Started]]

---

This section explains the core concepts behind DxMessaging. **Concepts** are the foundational ideas and mental models that inform how you design and structure your messaging—understanding these will help you make better architectural decisions and avoid common pitfalls.

## Start Here

- **[[Mental-Model|Mental Model]]** — How to think about DxMessaging. Covers the philosophy, the three message types with analogies, tokens and lifecycle, and when to use what. Read this first.

## Core Concepts

- **[[Message-Types|Message Types]]** — Deep dive into Untargeted, Targeted, and Broadcast messages with code examples and decision guides.

- **[[Targeting-And-Context|Targeting and Context]]** — How DxMessaging uses GameObjects and Components as message context, and the role of `InstanceId`.

- **[[Listening-Patterns|Listening Patterns]]** — All the ways to receive messages: targeted, untargeted, broadcast, and "without targeting/source" patterns.

- **[[Interceptors-And-Ordering|Interceptors and Ordering]]** — Control message flow with priorities, post-processors, and interceptors.

## Quick Reference

| Concept                                  | One-Line Summary                      |
| ---------------------------------------- | ------------------------------------- |
| [[Mental-Model|Mental Model]]          | Philosophy and first principles       |
| [[Message-Types|Message Types]]        | The three message categories          |
| [[Targeting-And-Context|Targeting]]    | GameObjects and Components as context |
| [[Listening-Patterns|Listening]]       | Ways to receive messages              |
| [[Interceptors-And-Ordering|Ordering]] | Priority and interception             |

## Related Sections

- [[..-Getting-Started|Getting Started]] — Hands-on walkthrough
- [[..-Guides-Patterns|Guides]] — Practical patterns and recipes
- [[..-Reference-Reference|Reference]] — API documentation
