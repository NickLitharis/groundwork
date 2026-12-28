---
name: textuality-principles
description: Use when designing a file format, wire protocol, or record or log format, or deciding text versus binary for data that programs or people exchange. Favors readable formats unless a measured need says otherwise.
---

# Make data formats readable first

A data format is an interface that outlives its first implementation. Start with a representation that a person can read, edit with ordinary tools, and inspect when something goes wrong. Move away from text only when a measured need demands it.

## Default to text for interchange

Text streams are easy for people to read, write, and edit without special tools. Format designs can usually be made transparent in this way. Choose text as the default for configuration, logs, and interchange between programs, and document any fields that a person may need to edit by hand.

## Let limited formats enforce boundaries

Text formats discourage elaborate, densely encoded structure. That limitation helps encapsulation: a program is less likely to expose its internal state to another program when the format cannot carry it easily. Treat a format's limits as a feature when they keep components apart.

## Pause before designing a binary format

A complex binary format or protocol is a strong signal to stop and reconsider. Before committing to binary for speed, measure the text version. If size is the concern, compression on a text stream is often a cleaner answer than a binary layout. A binary device file replaced by plain text, with negligible speed penalty, is one example of this trade-off.

## Keep the format's own rules consistent

Use one convention for delimiters, escaping, comments, and versioning across a format family. Delimiter-separated, record-based, and key-value styles are all common. Choose the simplest that the data needs and document its rules.

Use an existing format, such as JSON or CSV, and its standard library before inventing one. Do not build or split such formats by hand: a comma or quote inside a value will break the result.

State the character encoding and use UTF-8 unless a consumer requires something else. Name it explicitly when reading and writing, because the platform default can differ between machines. For line-based formats, state the line ending and accept both LF and CRLF when reading, unless the format forbids it. Reject invalid bytes in data you store or process, with an error that gives their position. When the output is only for display, a visible replacement character is acceptable. Never drop invalid bytes silently.

## Watch for these failure modes

- Binary formats chosen for speed without a measurement.
- Text formats with undocumented delimiters or escape rules, which break when data contains the delimiter.
- Text read or written with the platform's default encoding, which garbles names on another machine.
- A hand-written parser or writer for a format that already has a library.
- Format changes that are not versioned, leaving readers unable to distinguish old and new data.
- Formats that carry internal implementation details that callers then depend on.

For the scope and limits of the sources, see [sources](references/sources.md).
