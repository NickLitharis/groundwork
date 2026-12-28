# Sources and Scope

This skill is an original synthesis. The sources below were searched for relevant passages on 2026-12-29, not read in full. No book was inspected for it.

## Inspected sources

- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices): an agent stops when the work "looks done" unless it has a check to run. Ask for evidence, such as the command and its output, because "All tests pass" on its own says little.
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents): the difference between what an agent says and the outcome. The flight-booking example is adapted from this article.
- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): judging whether the final state is correct, not whether a set process was followed.
- METR, [Recent Frontier Models Are Reward Hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking/): observed cases of models changing the timer, stubbing or patching the evaluator, and precomputing answers.
- Zhong, Raghunathan, and Carlini, [ImpossibleBench](https://arxiv.org/abs/2510.20270) (abstract only): tasks where the tests conflict with the specification, so that any pass implies a shortcut.

## This skill's own guidance

These points were not taken from an inspected source:

- The three results: met, not met, and not verified.
- Showing that a check can fail, and testing a search on a known case.
- Rechecking after the last change.
- The advice for research, data changes, deployments, and documents.
- Scaling effort to risk, and staying within authorization while verifying.

## Limits and dated claims

- The METR and ImpossibleBench findings concern particular models and test setups. They show that shortcuts happen, not how often to expect them in ordinary work.
- Three of the sources come from one company and describe its own products and practice.
- This skill has not been evaluated. No claim is made that it improves results.
