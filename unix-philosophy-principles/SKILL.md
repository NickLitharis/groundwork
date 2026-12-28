---
name: unix-philosophy-principles
description: Use when deciding a program's scope, whether a feature belongs in a tool or library, or whether a design has grown too large or clever. Applies the Unix design rules as tradeoff tests. Not a mandate for microservices.
---

# Design with the Unix rules as tests

The Unix rules are a compact set of design heuristics developed around small programs that cooperate through simple interfaces. Use them to test a design, not to prove one. When a rule conflicts with the actual requirement, the requirement wins, and the conflict should be stated.

## Test the design against the rules

Name the job the component must do in one sentence. If the sentence needs "and" several times, the component may be carrying more than one responsibility; consider separating them (Rule of Modularity, Rule of Simplicity).

Keep policy separate from mechanism, and interfaces separate from engines (Rule of Separation). A component that decides what should happen is easier to change than one that also implements how it happens.

Prefer parts that can be connected to other parts (Rule of Composition). Ask whether the output could feed another tool or whether a caller could use the component without the rest of the system.

Choose the clearer design when the two conflict. "Clarity is better than cleverness" (Rule of Clarity). A clever solution that only its author can read is a maintenance cost that will be paid later.

Write a big component only when a demonstration shows that nothing smaller will do (Rule of Parsimony). Size applies to code volume and internal complexity alike.

Distrust any claim of "one true way" when the problem has several reasonable solutions (Rule of Diversity). Compare alternatives on the concrete constraints before choosing.

## Apply the remaining rules

Make it work before you make it fast, and measure before optimizing (Rule of Optimization). Leave room to extend a format or interface, such as a version field, but do not build features nobody has asked for (Rule of Extensibility). Make behavior easy to inspect (Rule of Transparency), and when something must fail, fail early and visibly (Rule of Repair).

## Watch for these failure modes

- Growing one program to cover adjacent jobs instead of connecting two small ones.
- Adding a clever abstraction where a plain function or data structure would do.
- Keeping a design because effort was already spent on it. This is overinvestment in a failed approach.
- Treating the rules as a reason to split systems into many services. The rules govern interfaces and responsibilities, not deployment topology.
- Treating economy as a reason to skip maintainability. The rule that programmer time is expensive is a trade-off from its era; weigh the current cost of machine time and of maintenance before applying it.

For the scope of the sources and their dated claims, see [sources](references/sources.md).
