# Sources and Scope

This skill is an original synthesis of the transparency and repair material in the sources below.

## Inspected sources

- Eric S. Raymond, *The Art of Unix Programming* (2003), [full text, archive.org](https://archive.org/stream/ost-computer-science-the_art_of_unix_programming-1/the_art_of_unix_programming%20(1)_djvu.txt):
  - Chapter 1, "Philosophy": Rule of Transparency, Rule of Repair, and Rule of Robustness, including the Postel passage and the McIlroy response.
  - Chapter 6, "Transparency": "The Zen of Transparency" (abstraction versus visibility).
  - The section headings of Chapter 6 were reviewed. The case studies (audacity, GCC, kmail, and others) were not inspected, so this skill makes no claim based on them.

## Book-derived principles

- Designing for visibility to make inspection and debugging easier.
- Minimizing unnecessary abstraction over the data being manipulated.
- Failing noisily and as soon as possible when repair is not possible.

## Limits and dated claims

- The chapter's examples are Unix-era programs. The principles are general; the specifics are dated.
- The Postel passage concerns network protocols. The advice to avoid lenient implementations is general.

## Modern application

- Failure-noise guidance applies to services and libraries alike. Its relation to retries, timeouts, and recovery is not covered here.
- "Let a running program show its state" is this skill's own guidance, extending the Rule of Transparency. Its advice on status commands, log content, and identifiers was not taken from an inspected source.
- Inspectability is applied to logs, traces, and stored state as one design concern. The book does not discuss specific observability products.
