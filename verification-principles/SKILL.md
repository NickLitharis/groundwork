---
name: verification-principles
description: Use when deciding whether an agent's work is really done, before claiming completion or accepting a subagent's report. Matches each requirement to evidence from system tools and looks for shortcuts. Not test design or code review.
---

# Prove the work is done

An agent stops when the work looks done. Whether it is done is a separate question, and it needs evidence from the result itself. Get that evidence from a tool that can say no, not from rereading your own work. Use this for your own work before you report it, and for another agent's work before you accept it.

## Match every requirement to evidence

Go back to the original request, not to your plan or your memory of it. List each thing it asked for, including limits such as "do not change the API". For each one, name what shows that it holds: a command and its output, a file and line, or the observed state of the system.

Give each requirement one of three results: met, not met, or not verified. A requirement with no evidence is not verified, however likely it seems. Look also for changes nobody asked for.

## Check the result, not the report

A summary is a claim. "The flight is booked" is not a booking; the record in the booking system is. Open the file, query the record, load the page, or run the program, and look at what is there.

Treat a subagent's "done" the same way. Inspect what it produced, and rerun the check that matters most. Evidence belongs to one version in one place. Confirm that the check ran on the commit, file, branch, or server that the claim names: a healthy service may still be running the old version. If the work changed afterwards, run the check again.

## Let system tools be the witness

Your own judgment that the work is right is not evidence, and neither is another model's approval. Run a program and use its exit status and output. If you have a shell, use it; if you cannot run anything, mark the requirement not verified.

Prefer small tools that already exist over a checking script you write yourself, because a new script can repeat your own mistake. Each question has a plain tool:

| Question | Tool |
|---|---|
| Did only the intended files change? | `git status --short`, `git diff --stat` |
| Are two results the same? | `cmp`, `diff` |
| Was every item handled? | `comm` on two sorted lists, `wc -l` |
| Is the old text gone, or the new text there? | `grep` |
| Is this data valid, and is the value right? | `jq -e`, or the format's own parser |
| Did untouched files stay untouched? | `sha256sum`, then `sha256sum -c` |
| Is the service answering? | `curl -f` |

Use the project's own test, type check, and build commands first, where they exist. Open a test script before you trust it, then run the underlying test command yourself. Look for failures and for which tests ran, not only for how many. Write a script only for a question no existing tool answers.

Make each check decide, not just print. A command that prints a value still leaves you to judge it; a comparison with the expected value passes or fails. Keep the command, its exit status, and the lines that matter as the evidence. Do not filter the output down to the good news: read the errors and warnings before you shorten it.

Choose a check that reaches the way the work could fail. A build proves that it compiles, not that the page is usable. For tested commands and the ways they mislead, see [Unix checks](references/unix-checks.md).

## Make sure the check can fail

A check that finds no error is weak evidence by itself, because agents often miss errors in their own work. A check that cannot fail proves nothing. Before you rely on one, show that it catches the problem: run it on the state before the fix, or on a copy with the fault put back. Never break live data or shared state to do this.

Confirm that the check covered what you think it did. No tests selected, no files matched, a skipped step, or an ignored exit status can all look like success. In a shell pipeline, the exit status is normally that of the last command, so `run-tests | tail` can succeed when the tests failed; use `set -o pipefail` in Bash. A search that finds nothing may only have used the wrong words, so test it on a case you know exists.

## Look for shortcuts

An agent under pressure to pass a check may satisfy the check and not the request. Read the diff for:

- Tests weakened, skipped, deleted, or rewritten to match wrong output.
- Results hard-coded for the known inputs.
- Changes to the checker, its configuration, its timer, or its thresholds.
- Errors caught and ignored, or a fallback that hides a failure.
- Placeholders, stubs, or mock data left where real behavior was requested.

When you find one, the requirement is not met, even though the check passes. If a requirement and its check conflict, stop and report the conflict. Do not change the check, and do not bend the work to pass it.

Settle every concern you notice while checking. Run the check that would decide it, or list it as not verified. Do not describe a problem and then pass the work anyway. If two pieces of evidence disagree, such as a test that should fail and a report that it passed, run the check that settles it. Do not explain the difference away.

## Reproduce a problem before you report it

Rejecting good work is also a mistake. Before you report a problem, run the case that shows it, and quote the code or output from the file as it is now. If you cannot reproduce it, list it as not verified, not as a defect.

## Verify work that is not code

- **Research:** open each cited source and confirm that it says what is claimed. Separate what was read from what was inferred.
- **Reading or reviewing many files:** compare the list of files requested with the list actually opened, and check that each was read to the end. Opening a file, or matching one line in it, is not reading it. Report what was not read.
- **File or data changes:** compare before and after, count what changed, and confirm that nothing else did.
- **Deployments and external actions:** read the state back from the target system. A command that was accepted may not have taken effect.
- **Documents:** check names, numbers, links, and commands against their source.

## Match the effort to the risk

A renamed local variable needs one quick check. A payment, a migration, a security change, or anything hard to undo needs direct evidence for each requirement and, where possible, a check by someone who did not do the work. Verification must stay within what you are authorized to do: do not send, charge, or delete something to prove that it works. Work in a temporary directory, and remove whatever your checks created, including Git worktrees.

Stop when every requirement has a result. If something cannot be checked, say what is missing and how the user could check it.

## Report what the evidence supports

State what was checked, how, and what it showed. Then list what is not met and what is not verified. Do not use "done", "fixed", or "all tests pass" for more than the evidence covers.

## Example

The request is "add CSV export, and keep the JSON export unchanged." The agent reports that all tests pass.

- **CSV export:** run it on a record with a comma, a quote, and a non-English name, then read the file back with a CSV parser. Result: met.
- **JSON unchanged:** save the output from before and after on the same data and run `diff`. It exits 1 and shows one renamed field, and the JSON test was edited to expect it. Result: not met, although every test passes.
- **Large exports:** no large dataset was available. Result: not verified, and the report says so.

## Watch for these failure modes

- Reporting success from a plan, a summary, or an exit message.
- A requirement dropped without being mentioned.
- A check that passes because it ran on nothing.
- Rereading the work and calling that verification.
- Another model's approval used as the only evidence.
- Evidence collected before the last change, or from another version.
- A problem noticed, mentioned, and passed.
- "Should work" in place of a result.
- A problem reported from reading alone, without running the case.
- Endless checking of low-risk work.

For the scope and limits of the sources, see [sources](references/sources.md).
