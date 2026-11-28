# Concepts

[[Home|Documentation Home]] | [[Getting-Started-Getting-Started|Getting Started]]

---

This section explains the core concepts behind DxMessaging. **Concepts** are the foundational ideas and mental models that inform how you design and structure your messaging --
understanding these will help you make better architectural decisions and avoid common pitfalls.

## Start Here

- **[[Concepts-Mental-Model|Mental Model]]** -- How to think about DxMessaging. Covers the philosophy, the three message types with analogies, tokens and lifecycle, and when to use what.
  Read this first.

## Core Concepts

- **[[Concepts-Message-Types|Message Types]]** -- The three categories (Untargeted, Targeted, Broadcast) with code examples and decision guides.

- **[[Concepts-Targeting-And-Context|Targeting and Context]]** -- How DxMessaging uses GameObjects and Components as message context, and the role of `InstanceId`.

- **[[Concepts-Listening-Patterns|Listening Patterns]]** -- All the ways to receive messages: targeted, untargeted, broadcast, and "without targeting/source" patterns.

- **[[Concepts-Interceptors-And-Ordering|Interceptors and Ordering]]** -- Control message flow with priorities, post-processors, and interceptors.

## Quick Reference

| Concept                                  | One-Line Summary                      |
| ---------------------------------------- | ------------------------------------- |
| [[Concepts-Mental-Model|Mental Model]]          | Philosophy and first principles       |
| [[Concepts-Message-Types|Message Types]]        | The three message categories          |
| [[Concepts-Targeting-And-Context|Targeting]]    | GameObjects and Components as context |
| [[Concepts-Listening-Patterns|Listening]]       | Ways to receive messages              |
| [[Concepts-Interceptors-And-Ordering|Ordering]] | Priority and interception             |

## Related Sections

- [[Getting-Started|Getting Started]] -- Hands-on walkthrough
- [[Guides-Patterns|Guides]] -- Practical patterns and recipes
- [[Reference-Reference|Reference]] -- API documentation
