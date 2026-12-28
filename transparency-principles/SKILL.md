---
name: transparency-principles
description: >-
  Use when designing a component to be inspected, debugged, or maintained: how much abstraction to place over data, keeping a failure's origin visible in code, or seeing what a running program is doing. Not observability tooling.
---

# Make behavior visible

Software that is transparent can be inspected while it runs, debugged when it fails, and modified by someone who did not write it. Transparency is a design property. It does not come from documentation added later.

## Keep the path to the thing visible

Avoid layering more abstraction than the problem needs over the data a program manipulates. Abstractions help remove assumptions, but they can also hide the problem being solved. When debugging, a designer who has built many conceptual layers often has trouble seeing what the code actually does. Prefer a representation that a reader can follow directly.

Keep glue layers thin. Glue that adapts between layers should not hide the seams between them, because those seams are where failures appear.

## Keep failures visible

In code, a failure should keep its origin. The error should name the step that failed and carry the state it left behind, so whoever diagnoses it can see the original fault. A handler that swallows an error and continues on partial state moves the fault to a later step, where its cause is hard to find. Recover from a failure only where the code can restore a known good state; otherwise pass the error up with its context.

## Let a running program show its state

Decide what someone will need to ask while the program runs: what it is doing now, what it did last, which settings it is using, and why it is waiting. Give each question a cheap way to be answered, such as a verbose flag, a status command, or a readable state dump. Showing state must not change it.

Log events that explain a decision or a change of state, with the identifiers needed to follow one piece of work from start to finish. Record the reason, not only the outcome: "skipped order 812: already shipped" is more useful than "skipped". Use a request or job ID as the identifier, never a session ID or access token. Leave out secrets and personal data. Escape line breaks and control characters in logged values, or use a structured format whose library does it, because a user-supplied value with a line break can fake a log entry. Keep routine detail off by default, so that important lines stay visible.

Match this to the program. A short script may need only a clear error and a verbose flag.

## Watch for these failure modes

- Abstractions that hide the cause of a failure from the person debugging it.
- Repairs that hide errors, so later steps proceed on bad state.
- Hand-maintained data mixed with generated or internal state, so readers cannot tell which is authoritative.
- Components that are opaque to their own maintainers.
- A long-running program that cannot say what it is doing or why it is waiting.

For the scope and limits of the sources, see [sources](references/sources.md).
