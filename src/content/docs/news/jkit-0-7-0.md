---
title: "jkit 0.7.0: Gradle and Maven toolchains, links that survive upgrades, and install --dry-run"
description: jkit 0.7.0 lists its JDKs for Gradle and Maven toolchains and keeps them current, adds ~/.jkit/current/ links for IDEs, previews installs with --dry-run, and resumes broken downloads.
date: 2026-12-09T01:30:42Z
authors: adrian
tags: [release]
version: "0.7.0"
excerpt: Gradle and Maven toolchains that see jkit's JDKs, links that survive upgrades, install --dry-run, and downloads that resume.
---

jkit 0.7.0 is out. Update with `jkit self-update`, or with your package manager.

## Gradle and Maven toolchains: `jkit toolchains`

Toolchains pick the JDK a build compiles and tests with, but they don't know about
`~/.jkit/tools/jdk`, and folders listed by hand go stale at the next `jkit upgrade`.

```bash
jkit toolchains --maven      # every installed JDK in ~/.m2/toolchains.xml
jkit toolchains --gradle     # their folders in org.gradle.java.installations.paths
```

jkit writes its entries between two marker comments in `toolchains.xml`, and into
`~/.gradle/gradle.properties` (or `$GRADLE_USER_HOME`); entries of your own stay as they are.
From then on `install`, `upgrade`, `remove`, `prune` and `sync` keep them current and say so.
`jkit toolchains` alone shows whether each file is current, `--dry-run` shows what would change,
`--remove` takes jkit's entries out again, and `jkit doctor` warns about a file that lists JDKs
that are gone. [More](/reference/commands/toolchains/)

## Links that survive upgrades: `~/.jkit/current/`

One link per release points at its newest build: `current/jdk/21`, `current/jdk/21-zulu`,
`current/maven/3.9`, `current/gradle/8.14`, `current/sbt/1`. Point an IDE's JDK,
`org.gradle.java.home` or a script at one, and `jkit upgrade` plus `jkit prune` don't break it.
Commands that change installs keep the links current and print each one they change;
`jkit doctor` warns about one that went out of date, and `jkit prune --links` fixes only those.
[IDEs](/guides/ides/)

## `jkit install --dry-run`

`jkit install --dry-run` (`-n`) shows which build would be installed, from which host, and what
would check it: the publisher's signature, or the checksum and its algorithm. A build with nothing
to check says it would be refused. Nothing is downloaded. `jkit sync` takes `-n` too.
[More](/reference/commands/install/)

## Downloads that resume

A broken download goes on from where it stopped, as long as the server still serves the same
file; the checksum and signature are still checked on the whole file. On a slow link,
`JKIT_NETWORK_MIN_SPEED` sets the slowest average speed a download may keep up (32 KB/s by
default, `0` for none). [Settings](/reference/configuration/)

## Stricter versions

- **A vendor goes after the version, with a space.** `jkit install jdk@21.0.5-amzn` used to
  install Temurin 21.0.5. It's now refused with the form that works: `jdk@21.0.5 corretto`. In a
  project file, `jdk = "21-zulu"` is skipped with a warning that gives the long form to write.
- **A release pin never picks an early-access build.** `jdk = "25"` wants a release of 25, even
  with `25-ea+30` installed; write `"25-ea"` to pin early access.
- **`lts` in a project file is skipped**, since teammates would get different JDKs once a new LTS
  comes out. `jkit pin jdk@lts` writes the newest LTS's number.
- **`.sdkmanrc` versions of Maven, Gradle and sbt are exact**, as SDKMAN reads them, and Mandrel's
  and Liberica NIK's release ids are read. A `jkit.toml` now warns about each pin in the folder's
  `.sdkmanrc`, `.tool-versions` or `.java-version` that it hides.

[Project files](/reference/project-files/)

## Coming from SDKMAN, mise or jenv

`jkit use jdk 21` says the version goes after `@`, and an SDKMAN id gets the form that works
(`jdk@21.0.5 temurin` for `21.0.5-tem`). The command words other tools use get jkit's command for
them: `jkit uninstall` points to `jkit remove`, `ls` to `list`, `global` and `default` to
`use … --global`, `local` to `pin`, and `current` and `which` to `status`.
[Migrating](/guides/migrating/)

## Safer `remove` and `self-update`

- `jkit remove` refuses a build a running program uses (a `java`, a Gradle daemon, `mvn`), as
  `jkit prune` already did; `--force` removes it anyway.
- `jkit self-update` keeps the old binary as `jkit.old` on Linux and macOS, and says how to go
  back. A jkit from Nix, Scoop or another package manager is left to that package manager.

## Fixes

- GraalVM Community builds get their real version: foojay lists interim builds with a garbled one
  (25.4.4.1 for 25.0.4.1.1). `jkit doctor` points out a build 0.6.0 installed under such a version.
- After `export JAVA_HOME=…` by hand, `java` and `JAVA_HOME` no longer drift apart when jkit
  switches another tool, and the first global default reaches `java` in the shell it ran in.
- The zsh hook no longer runs `compinit`: jkit's completion registers once yours has run.
- `jkit exec -- java @opts.txt` passes the argument file to `java` as it is.
- `jkit hook --install` checks that `jkit` is on `PATH`, and `jkit doctor` says when bash's login
  profile doesn't load `~/.bashrc`, as over ssh and in macOS Terminal.

jkit's winget submission is still waiting on review, so on Windows use the `.msi` or the `.zip`
until `winget install AdrianDeLeon.jkit` finds it.

All changes are in [What's new](/whats-new/#070).
