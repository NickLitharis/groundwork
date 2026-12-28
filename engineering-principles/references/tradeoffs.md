# Resolving Competing Principles

Start from requirements and concrete costs. Identify the simplest candidate, the risk it leaves exposed, and whether additional structure actually reduces that risk. Explain only the tradeoff that changes the decision.

This reference covers three common design conflicts, then three worked decisions.

## DRY versus independent change

Two calculations both multiply a price by a rate: one estimates shipping, the other computes tax. Similar syntax is not a shared domain rule. Keep them separate if legislation and shipping policy change independently. Share a genuine unit-conversion or rounding rule only when its semantics are identical.

Conversely, two endpoints enforcing the same permission policy should share an authoritative policy implementation. Fixing only one copy leaves inconsistent authorization.

## YAGNI versus safe extensibility

A CSV export is required today; a plugin registry for possible PDF and XML formats is not. Implement CSV through a cohesive function using an existing encoder. Preserve a clean call boundary so another format can be added later without pretending it already exists.

YAGNI does not mean concatenate CSV strings without escaping, omit an authorization check, or ignore a stated memory limit. Those are present correctness requirements.

## Single responsibility versus wrapper sprawl

A client that owns authentication, request transport, pagination, and error mapping for one external service can be cohesive. Splitting every operation into a one-method class may distribute the same complexity across more files. Separate independently changing policy or resource ownership, not every individual verb.

## Decision examples: why and how to check

1. **Shared mechanism or caller-specific interface?** Two consumers need text insertion, but only one has a “delete selection” UI action. Keep a mechanism-level insert/delete/position interface if both callers can use it; implement selection policy at the UI boundary. This is somewhat general for identifiable consumers, not a plugin framework for guessed futures. Check whether the shared contract expresses domain operations, whether each caller can use it without leaking its policy, and whether tests cover both relevant call paths.
2. **Split a long function or keep it cohesive?** A 45-line transaction coordinates state changes and rollback; extracting each few-line block would add interfaces and hide the invariant. Keep the cohesive operation or extract only a meaningful boundary, and comment the non-obvious invariant. Judge the whole reading and change cost, not a line threshold. Check that the invariant remains visible, that error paths are understandable, and that any extraction has a useful contract.
3. **Are green tests enough to claim a refactor is safe?** A unit test passes after changing a serializer, but does not exercise persisted output consumed by another version. Treat the pass as evidence only for its asserted behavior; inspect compatibility needs and add an appropriate consumer or format-level check if the boundary matters. Check what ran, what each assertion observes, and which externally relied-on behavior remains untested.
