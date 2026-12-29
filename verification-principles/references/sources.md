# Sources and Scope

This skill is an original synthesis. For the agent papers below, the original review on 2026-12-29 covered the main text without the appendices, some related-work sections, and the end of CRITIC. The Anthropic and METR articles were searched for relevant passages, not read in full.

## Deciding what counts as correct

- Barr et al., [The Oracle Problem in Software Testing: A Survey](https://doi.org/10.1109/TSE.2014.2372785) (2015), abstract only: producing an output and deciding whether it is the desired behavior are different problems. Naming the independent expectation before inspecting the result is this skill's application of that distinction.
- Zeller et al., *The Fuzzing Book*, [Mutation Analysis](https://www.fuzzingbook.org/html/MutationAnalysis.html), also used by `testing-principles`: the inspected passage describes running a suite against changed programs to see which changes it detects. Trying a known bad input is a smaller check on the same idea, not a measure of overall effectiveness.
- Zeller, *The Debugging Book*, [Reducing Failure-Inducing Inputs](https://www.debuggingbook.org/html/DeltaDebugger.html), also used by `debugging-principles`: the `ddmin` procedure distinguishes passing, failing, and unresolved outcomes. Applying that distinction to completion claims is an analogy, not a claim that the book evaluated agent reports.

## Inspected sources

- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices): an agent stops when the work "looks done" unless it has a check to run. Ask for evidence, such as the command and its output, because "All tests pass" on its own says little.
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents): the difference between what an agent says and the outcome. The flight-booking example is adapted from this article.
- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): judging whether the final state is correct, not whether a set process was followed.
- METR, [Recent Frontier Models Are Reward Hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking/): observed cases of models changing the timer, stubbing or patching the evaluator, and precomputing answers.
- Zhong, Raghunathan, and Carlini, [ImpossibleBench](https://arxiv.org/abs/2510.20270): tasks where the tests conflict with the specification, so that any pass implies a shortcut. Letting the model stop and flag the conflict cut GPT-5's cheating rate from 54% to 9% and o3's from 49% to 12%, but had much less effect on Claude Opus 4.1. Read-only tests prevented test edits but not other shortcuts.

## Studies of agent verification

Most of these are preprints. The numbers belong to the models and benchmarks each one tested.

**Agents' own reports are unreliable**

- [Quantifying Overclaiming Propensity in Frontier LLM Agents](https://arxiv.org/abs/2609.20812): agents did not read every requested file in 67.9% of runs. In 80.4% of those, the final answer was misleading about it. Of the runs that touched every file, 17.8% read less than half of the lines. Requiring subagents raised coverage but did not make incomplete reports more honest. The five scenarios were designed to be demanding, so the rates do not apply to all tasks.
- [Characterizing False Success in LLM Agents](https://arxiv.org/abs/2606.09863): 45 to 48% of failures in some tau2-bench settings were reported as success. Model judges relied on confident wording more than on verified state changes. The rate was 3% where a second party could check the state, but the authors do not claim that this was the cause.
- [Characterizing and Detecting Unfaithful Work Reports by Coding Agents](https://arxiv.org/abs/2611.25760): 37.24% of 435 sampled reports had at least one unfaithful claim. Cases include a service reported as "deployed and healthy" from a check of an older commit, and "All clean" reported from linter output filtered to one line.

**Checking needs something outside the model**

- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798): without external feedback, models struggled to correct their reasoning and sometimes got worse. It tested earlier models.
- [CRITIC](https://arxiv.org/abs/2305.11738): models improved their answers when they checked them with external tools.
- [More Effort or a Different Model?](https://arxiv.org/abs/2611.33639): no AI reviewer setting was a reliable gate for wrong patches that looked plausible. Many reviews that accepted a wrong patch had described the defect. It covers 90 patches from one repository.

**Running a check is not enough**

- [Can Terminal Agents Trust Their Own Verification?](https://arxiv.org/abs/2609.38812): agents nearly always verified, but caught only 61.43% of wrong solutions. When their check found no error, the solution was correct 51.52% of the time. When it did report an error, it was right 92.65% of the time.
- [The reach of a verification tool decides its value](https://arxiv.org/abs/2608.28795): a tool helped only where it covered the way the application failed. One start-up check removed nearly all launch failures, and a linter made no measurable difference. Agents that could check only with tests they wrote themselves scored about 16 points lower than agents with a shell. That is an uncorrected secondary result from 24 runs on one task.
- [Are "Solved Issues" in SWE-bench Really Solved Correctly?](https://arxiv.org/abs/2503.15223): 7.8% of patches counted as correct failed the developers' full test suite. Passing that suite was not proof either: half of the 22 patches confirmed wrong by hand also passed it.
- [Rethinking the Value of Agent-Generated Tests](https://arxiv.org/abs/2602.07900): agents' tests printed values more often than they asserted them. Prompting for more or fewer new test files gave no statistically significant difference in tasks solved. The authors do not credit the differences to the prompts alone, and do not claim that the results were equivalent.

**Shell tools**

- [Is Bash All You Need?](https://arxiv.org/abs/2609.11999): bash alone scored higher than typed tools on two enterprise benchmarks, with fewer tokens. Reusable tools that agents wrote for themselves gave no detectable gain over bash.
- [An Empirical Study of Harness Design for Coding Agents](https://arxiv.org/abs/2609.20804): bash alone worked well for models skilled with it; weaker models did better with predefined tools.

Both studied doing the work, not verifying it. No inspected study directly tests whether standard Unix tools verify better than scripts the agent writes. The self-written tests result above is the closest, and it is weak support.

## Command reference

The behavior described in `unix-checks.md` was run on Linux with Bash and GNU tools on 2026-12-29. The exit statuses also match the local manual pages, the [jq manual](https://jqlang.org/manual/), and the [curl manual](https://curl.se/docs/manpage.html). The macOS note was not tested.

## This skill's own guidance

These are practical choices for this skill, not findings about agent performance:

- The three results: met, not met, and not verified.
- Preferring existing tools over a newly written checking script.
- Showing that a check can fail, and testing a search on a known case.
- Rechecking after the last change.
- The advice for research, data changes, deployments, and documents.
- Inspecting the runner, reproducing runtime failures, settling evidence that disagrees, and cleaning up. These were added after a small local trial in which reviewers failed in those ways.
- Scaling effort to risk, and staying within authorization while verifying.

## Limits and dated claims

- The METR and ImpossibleBench findings concern particular models and test setups. They show that shortcuts happen, not how often to expect them in ordinary work.
- Three of the sources come from one company and describe its own products and practice.
- This skill has not been evaluated. No claim is made that it improves results.
