---
name: configuration-principles
description: >-
  Use when adding settings to a program: where they live (files, environment, flags), how they override each other, which behavior to expose, or how scripts override them. Not a configuration framework.
---

# Put each setting where its lifetime belongs

Configuration is part of a program's interface, and it is easy to add too much of it. Decide for each setting how long it should last and who should control it, then choose the mechanism that matches. Keep the precedence rules simple enough to state in one sentence.

## Match the mechanism to the setting's lifetime

Unless the program or its platform already defines an order, use this one. Each source overrides those above it:

1. Built-in defaults.
2. System-wide configuration files.
3. The user's configuration files.
4. The project's configuration files, if the tool has them.
5. Environment variables.
6. Command-line switches and arguments.

Support only the sources the program needs. Treat the environment as one source: a program receives a single merged environment and usually cannot tell which values the system set and which the user set. A project file may come from someone else's repository, so do not let it silently enable code execution or redirect credentials.

Choose the location by how often the setting changes:

- A setting that changes on almost every run belongs on the command line.
- A setting a user keeps stable across sessions belongs in a user run-control file.
- A setting that describes the environment (paths, deployment mode) belongs in environment variables or system files.
- A credential belongs in a secret store, or in a file only the program's user can read. Environment variables are inherited by child processes and can appear in crash dumps and debug output, so use them for credentials only when the platform supplies secrets that way. Do not take credentials as command-line arguments, which other users may see in the process list.

## Make scripted behavior predictable

Provide a command-line override for settings that scripts need to pin. For example, in GNU Make, `make CFLAGS=-O2` overrides the environment and ordinary makefile assignments for `CFLAGS`.

Batch tools that act as filters or generators are usually fully configured by command-line options. Interactive programs with persistent state often rely on files and environment variables, with few options on each run. Match the pattern to how the tool is used.

## Expose fewer, better-chosen settings

Every setting is a branch in the program's behavior and a combination to test and document. Add a setting only when a real user needs to choose between behaviors that cannot be decided from context. Prefer a sensible default, and make the default's behavior visible.

## Watch for these failure modes

- A setting exposed in three places (file, environment, flag) with unclear precedence.
- Environment variables that silently override files, so a user's edits appear to have no effect.
- Settings that change behavior in ways the program does not report.
- Configuration that cannot be overridden for a single run, which makes scripted use fragile.

For the scope and limits of the sources, see [sources](references/sources.md). Related disciplines: [interface](../interface-principles/SKILL.md) for command-line design, [minilanguage-generation](../minilanguage-generation-principles/SKILL.md) when configuration becomes a language, [portability](../portability-principles/SKILL.md) for settings that differ across platforms.
