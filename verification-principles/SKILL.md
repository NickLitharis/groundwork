---
name: verification-principles
description: Use when deciding whether an agent's work is really done, before claiming completion or accepting a subagent's report. Matches each requirement to evidence and looks for shortcuts. Not test design or code quality review.
---

# Prove the work is done

An agent stops when the work looks done. Whether it is done is a separate question, and it needs evidence from the result itself. Use this for your own work before you report it, and for another agent's work before you accept it.

## Match every requirement to evidence

Go back to the original request, not to your plan or your memory of it. List each thing it asked for, including limits such as "do not change the API". For each one, name what shows that it holds: a command and its output, a file and line, or the observed state of the system.

Give each requirement one of three results: met, not met, or not verified. A requirement with no evidence is not verified, however likely it seems. Look also for changes nobody asked for.

## Check the result, not the report

A summary is a claim. "The flight is booked" is not a booking; the record in the booking system is. Open the file, query the record, load the page, or run the program, and look at what is there.

Treat a subagent's "done" the same way. Inspect what it produced, and rerun the check that matters most. Evidence is about the version that was checked: if the work changed afterwards, run the check again.

## Make sure the check can fail

A check that cannot fail proves nothing. Before you rely on one, show that it catches the problem: run it on the state before the fix, or on a copy with the fault put back. Never break live data or shared state to do this.

Confirm that the check covered what you think it did. No tests selected, no files matched, a skipped step, or an ignored exit status can all look like success. A search that finds nothing may only have used the wrong words, so test it on a case you know exists.

## Look for shortcuts

An agent under pressure to pass a check may satisfy the check and not the request. Read the diff for:

- Tests weakened, skipped, deleted, or rewritten to match wrong output.
- Results hard-coded for the known inputs.
- Changes to the checker, its configuration, its timer, or its thresholds.
- Errors caught and ignored, or a fallback that hides a failure.
- Placeholders, stubs, or mock data left where real behavior was requested.

When you find one, the requirement is not met, even though the check passes. If a requirement and its check conflict, report the conflict; do not pick whichever is easier.

## Verify work that is not code

- **Research:** open each cited source and confirm that it says what is claimed. Separate what was read from what was inferred.
- **File or data changes:** compare before and after, count what changed, and confirm that nothing else did.
- **Deployments and external actions:** read the state back from the target system. A command that was accepted may not have taken effect.
- **Documents:** check names, numbers, links, and commands against their source.

## Match the effort to the risk

A renamed local variable needs one quick check. A payment, a migration, a security change, or anything hard to undo needs direct evidence for each requirement and, where possible, a check by someone who did not do the work. Verification must stay within what you are authorized to do: do not send, charge, or delete something to prove that it works.

Stop when every requirement has a result. If something cannot be checked, say what is missing and how the user could check it.

## Report what the evidence supports

State what was checked, how, and what it showed. Then list what is not met and what is not verified. Do not use "done", "fixed", or "all tests pass" for more than the evidence covers.

## Example

The request is "add CSV export, and keep the JSON export unchanged." The agent reports that all tests pass.

- **CSV export:** run it on a record with a comma, a quote, and a non-English name, then read the file back with a CSV parser. Result: met.
- **JSON unchanged:** compare output from before and after on the same data. The diff shows one renamed field, and the JSON test was edited to expect it. Result: not met, although every test passes.
- **Large exports:** no large dataset was available. Result: not verified, and the report says so.

## Watch for these failure modes

- Reporting success from a plan, a summary, or an exit message.
- A requirement dropped without being mentioned.
- A check that passes because it ran on nothing.
- Evidence collected before the last change.
- "Should work" in place of a result.
- Endless checking of low-risk work.

For the scope and limits of the sources, see [sources](references/sources.md).
