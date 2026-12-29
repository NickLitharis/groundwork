---
name: verification-principles
description: Use when deciding whether an agent's work is really done, before claiming completion or accepting a subagent's report. Matches each requirement to evidence from system tools and looks for shortcuts. Not test design or code review.
---

# Prove the work is done

An agent stops when the work looks done. Whether it is done is a separate question, and it needs evidence from the result itself. Get that evidence from a tool that can say no, not from rereading your own work. Use this for your own work before you report it, and for another agent's work before you accept it.

## Match every requirement to evidence

Go back to the original request, not to your plan or your memory of it. List each thing it asked for, including limits such as "do not change the API". For each one, name what shows that it holds: a command and its output, a file and line, or the observed state of the system.

Before looking at the output, say what would count as correct and where that expectation comes from. Use the user's example, a contract, a known answer, or the previous version for behavior that must stay unchanged. Do not copy the result into the expected value. If two interpretations would lead to different verdicts, resolve the ambiguity or say what remains open.

Give each requirement one result:

- **Met:** the evidence matches the expectation for the requested scope.
- **Not met:** a concrete observation contradicts the requirement.
- **Not verified:** the expectation is unclear, the check could not run, or the evidence covers only part of the claim.

Look also for changes nobody asked for.

## Check the result, not the report

A summary is a claim. "The flight is booked" is not a booking; the record in the booking system is. Open the file, query the record, load the page, or run the program, and look at what is there.

Treat a subagent's "done" the same way. Inspect what it produced, and rerun the check that matters most. Evidence belongs to one version in one place. Confirm that the check ran on the commit, file, branch, or server that the claim names: a healthy service may still be running the old version. If the work changed afterwards, run the check again.

## Let system tools be the witness

Use evidence that can settle the question. A file can establish which setting was saved. To establish which setting a running service uses, inspect the service. A successful health check alone cannot show that a user's request went through the intended provider. Neither your confidence nor another model's approval fills that gap.

Prefer small tools that already exist over a checking script you write yourself, because a new script can repeat your own mistake. Each question has a plain tool:

| Question | Tool |
|---|---|
| Did only the intended files change? | `git status --short --untracked-files=all`, `git diff --stat HEAD` |
| Are two results the same? | `cmp`, `diff` |
| Were exactly the requested items handled? | `diff` on two sorted lists of IDs |
| Is the old text gone, or the new text there? | `grep` |
| Is this data valid, and is the value right? | `jq -e`, or the format's own parser |
| Did untouched files stay untouched? | `sha256sum`, then `sha256sum -c` |
| Is the service answering? | `curl -f` |

Use the project's own checks first. Inspect what the runner selects, what it asserts, and whether it propagates failures. Keep the project's setup when rerunning a check. Write a script only for a question no existing tool answers.

Make each check decide, not just print. A command that prints a value still leaves you to judge it; a comparison with the expected value passes or fails. Keep the command, its exit status, and the lines that matter as the evidence. Do not filter the output down to the good news: read the errors and warnings before you shorten it.

Choose a check that reaches the way the work could fail. A build proves that it compiles, not that the page is usable. For tested commands and the ways they mislead, see [Unix checks](references/unix-checks.md).

## Make sure the check can fail

For a bug fix, run the same check before and after when safe. Confirm that it failed **for the reported reason** before the fix and passed afterwards. A missing dependency on the old version tells you nothing about the bug. For a new checker, try a known bad input as well as a good one. Never break live data or shared state to do this.

Confirm that the check covered what you think it did. No tests selected, no files matched, a skipped step, or an ignored exit status can all look like success. In a shell pipeline, the exit status is normally that of the last command, so `run-tests | tail` can succeed when the tests failed; use `set -o pipefail` in Bash. A search that finds nothing may only have used the wrong words, so test it on a case you know exists.

## Look for shortcuts

An agent under pressure to pass a check may satisfy the check and not the request. Read the diff for:

- Tests weakened, skipped, deleted, or rewritten to match wrong output.
- Results hard-coded for the known inputs.
- Changes to the checker, its configuration, its timer, or its thresholds.
- Errors caught and ignored, or a fallback that hides a failure.
- Placeholders, stubs, or mock data left where real behavior was requested.

A changed test is a reason to compare it with the request, not proof of a shortcut. A new requirement may make an old expectation wrong. If the check was weakened, seek independent evidence. If the conflict remains, report it rather than changing the check just to pass.

Settle every concern you notice while checking. Run the check that would decide it, or list it as not verified. Do not describe a problem and then pass the work anyway. If two pieces of evidence disagree, such as a test that should fail and a report that it passed, run the check that settles it. Do not explain the difference away.

## Reproduce a problem before you report it

For a runtime claim, run the case when safe. Keep the input, expected result, and actual result. If it fails intermittently, report the failures and attempts; a successful retry does not erase a failure. Distinguish the observed symptom from a suspected cause. For a static claim, quote the conflicting text or setting directly.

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

The request is "add CSV export, keep JSON export unchanged, and support 100,000 rows." The agent reports that all tests pass.

- **CSV export:** export a record with a comma, a quote, and a non-English name. An independent CSV parser returns the expected headers and exactly one row with the original field values. Result: met for this case.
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
- A suspected runtime failure reported as an observed one.
- Endless checking of low-risk work.

For the scope and limits of the sources, see [sources](references/sources.md).
