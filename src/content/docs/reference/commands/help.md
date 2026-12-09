---
title: jkit help
description: Show jkit's list of commands, or the usage and options of one command.
sidebar:
  order: 22
---

Shows help. With no command it lists every command with a one-line summary, as `jkit --help`
does; with a command it prints that command's usage and options, as `jkit <command> --help` does.

## Usage

```text
jkit help [-h] [COMMAND]
```

```bash
jkit help             # every command
jkit help install     # the same as jkit install --help
```

The list of commands, also from `jkit` with no command, ends with where to start:

```text
Start here:
  jkit hook --install      once, so that jkit can switch versions in your shell
  jkit install jdk@21      then, in a new shell; the first JDK is the default
  jkit status              what's active here, and why

jkit <command> --help for each command; docs: https://jkit-project.dev
```

It changes nothing and never uses the network.

## See also

- [Getting help](/help/getting-help/)
- [`jkit doctor`](/reference/commands/doctor/)
