---
name: handoff-principles
description: Use when passing unfinished work to another agent, session, or person, or when resuming work from a handoff note. Defines a plain-text, self-contained handoff a reader can act on without prior context. Not a project status report or a substitute for version control.
---

# Hand off work as a plain, self-contained record

A handoff is a small text file that lets a reader continue the work without the original context. Write it the way a good Unix tool writes its output: plain text, one purpose, no hidden state, and a loud failure when something is missing. The reader should be able to act on the note alone, and every claim in it should say whether it was observed or assumed.

## Fundamentals

- **The reader starts with nothing.** Assume the next agent has not seen the conversation, the repository's recent history, or the original request. Put every fact the next step needs into the note.
- **Separate observed from assumed.** Mark each claim as verified (you ran it or read it, and where), or as unverified (a hypothesis, a guess, or something copied from memory). A later reader must be able to tell which is which without rechecking everything.
- **The next action comes first.** State the single next step the reader should take, then the context that makes it safe. A reader who reads only the first lines should still know what to do.
- **State what was not done.** Name skipped steps, failed checks, and unresolved questions. A handoff that omits them invites the reader to assume success.
- **Plain text, stable structure.** Use plain prose and a fixed set of headings in the same order every time. Avoid formatting that only renders in one tool. Keep the file greppable: a reader should find "Next step" or "Open questions" with one search.
- **One handoff, one owner.** Name who holds the work after the handoff. Two agents editing the same unfinished change without agreement is the failure this note exists to prevent.

## What a handoff contains

Use these sections, and omit a section only when it is genuinely empty:

1. **Goal** — the outcome, in one or two sentences, and where the request came from.
2. **Next step** — the single action to take first, with the file, command, or decision it involves.
3. **State** — what exists now: branches, changed files, running processes, data written. Include paths. Say what is uncommitted.
4. **Verified** — what was checked, the exact command or observation, and its result.
5. **Assumed** — what is believed but not checked, and how the reader could check it.
6. **Constraints** — requirements, user decisions already made, and anything the reader must not change.
7. **Open questions** — decisions only the user or owner can make, each with the options stated.
8. **Not done** — skipped or failed steps, and whether they block the next step.

## Working loop

1. **Stop at a safe point.** Finish or revert the current edit so the state section describes something stable. Do not hand off mid-change without naming the partial state.
2. **Verify what you claim.** Before writing "Verified", run or read the thing again. Do not copy yesterday's result into today's note.
3. **Write the next step first.** Decide what the reader does first, then fill in the context that step needs.
4. **Name the owner and the location.** Give the path or branch where the note lives, and who holds the work.
5. **Reread as the reader.** Check that the note stands alone. Every name it uses should be defined or visible in the repository.

## Resuming from a handoff

Treat the note as a claim about the past. Before the first edit, compare its state section with the actual files and branches, and rerun the check that the next step depends on. If they disagree, trust what you observe, and correct the note. Confirm that you now own the work.

## Watch for these failure modes

- A note that narrates the session instead of stating the state.
- "Should work" or "is done" without the command and result behind it.
- Verified and assumed claims mixed in one paragraph.
- A next step buried below background.
- Missing paths, so the reader has to search for the work.
- Copying a previous note forward without rechecking its claims.
- Passing a handoff to a reader who cannot access the files it names.

## Boundaries

This skill covers the note, not the code. Commit and branch the work by the repository's own conventions, and report results to the user separately.

For the scope and limits of the sources, see [sources](references/sources.md).
