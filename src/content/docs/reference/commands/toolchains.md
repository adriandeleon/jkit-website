---
title: jkit toolchains
description: List jkit's JDKs in Maven's ~/.m2/toolchains.xml and Gradle's gradle.properties, and keep them current as JDKs are installed and removed.
sidebar:
  order: 16
---

Lists jkit's JDKs in Maven's and Gradle's toolchains files, so a build that asks for a JDK 17 or 21
finds jkit's. Once a file has jkit's entries, `install`, `upgrade`, `remove`, `prune` and `sync`
keep them current. Entries of your own stay as they are.

## Usage

```text
jkit toolchains [-hnV] [--gradle] [--json] [--maven] [--remove]
```

## What it does

Without `--maven` or `--gradle`, it only shows, for each file, whether it lists jkit's JDKs and
whether they are the ones installed now, with the command that fixes it. It changes nothing: a
file of a build tool you don't use isn't written behind your back.

| Flag | File | What jkit writes |
| --- | --- | --- |
| `--maven` | `~/.m2/toolchains.xml` | One `<toolchain>` per JDK, between two marker comments |
| `--gradle` | `gradle.properties` in `$GRADLE_USER_HOME`, else `~/.gradle/gradle.properties` | The JDK folders in `org.gradle.java.installations.paths`, under a marker comment |

The JDKs are every JDK and GraalVM build in `~/.jkit/tools/jdk`, newest release first, with
`config.toml`'s default vendor first within a release, then plain builds before JavaFX ones, then
the newest build first. Maven takes the first entry that matches a build's requirement, so that
order makes it pick what `jkit use` would. Early-access JDKs are left out of `toolchains.xml`:
there `<version>28</version>` would match a `[17,)` requirement ahead of the releases.

**Maven.** Each entry gives the feature release as `<version>` (`21`, as Maven's guide writes it)
and jkit's vendor name as `<vendor>` (`temurin`, `zulu`). jkit's entries go between
`<!-- jkit toolchains: begin … -->` and `<!-- jkit toolchains: end -->`; only that part is ever
rewritten, so your own entries, comments and formatting stay byte for byte. A missing file is
created. A file with no `</toolchains>`, or with the markers twice or out of order, is refused
and nothing changes. An entry of your own that points into `~/.jkit/tools/jdk` stays, with a
warning: one whose folder is gone is stale, and one that still exists is also in jkit's part
(Maven reads the file top to bottom, so yours above it still wins).

**Gradle.** jkit owns the paths in `org.gradle.java.installations.paths` that are under
`~/.jkit/tools/jdk`; other paths in it (a JDK in `/opt`) stay, in their order, ahead of jkit's.
The marker comment goes on the line above the property. Other settings, such as
`org.gradle.java.installations.auto-detect`, aren't touched.

`--remove` takes jkit's entries and markers out of the files named, and nothing else, not even a
file that ends up empty. `-n`, `--dry-run` shows what would change, and for a write lists the JDKs
each file would get.

Every file written is printed as a change. Symbolic links to the files stay links. It never uses
the network.

### Kept current

After `install`, `upgrade`, `remove`, `prune` or `sync` adds or removes a JDK, jkit rewrites each
toolchains file that has its marker, and prints it with the command's other changes (`file
~/.m2/toolchains.xml updated`). A file without the marker is never touched. A refresh that fails
(a file made read-only, say) is a warning under the command's output, not a failed install.
`prune --dry-run` and `sync --dry-run` name the files they would update.

[`jkit doctor`](/reference/commands/doctor/) warns about a file whose jkit entries aren't the JDKs
installed now, and about entries of your own that point at a jkit JDK that is gone.

## Options

| Option | Description |
| --- | --- |
| `--maven` | Write jkit's JDKs to `~/.m2/toolchains.xml`. |
| `--gradle` | Write jkit's JDKs to `gradle.properties` in `GRADLE_USER_HOME` (default `~/.gradle`). |
| `--remove` | Take jkit's entries out of the files named. Needs `--maven`, `--gradle` or both. |
| `-n`, `--dry-run` | Show what would change; change nothing. |
| `--json` | Print one JSON document on stdout instead of text. |
| `-h`, `--help` | Show help and exit. |
| `-V`, `--version` | Print jkit's version and exit. |

## Examples

Where things stand:

```console
$ jkit toolchains
maven   ~/.m2/toolchains.xml isn't there; to list jkit's 2 JDKs in it: jkit toolchains --maven
gradle  ~/.gradle/gradle.properties has no entries jkit keeps current; to add jkit's 2 JDKs: jkit toolchains --gradle
```

Both files:

```console
$ jkit toolchains --maven --gradle
wrote jkit's 2 JDKs to ~/.m2/toolchains.xml
wrote jkit's 2 JDKs to ~/.gradle/gradle.properties
  folder ~/.m2 created
  file   ~/.m2/toolchains.xml created
  file   ~/.gradle/gradle.properties updated
$ jkit toolchains
maven   ~/.m2/toolchains.xml lists jkit's 2 JDKs, up to date
gradle  ~/.gradle/gradle.properties lists jkit's 2 JDKs, up to date
```

What Gradle gets:

```properties title="~/.gradle/gradle.properties"
# jkit toolchains: jkit rewrites the paths under /home/you/.jkit/tools/jdk on the next line; your own paths stay
org.gradle.java.installations.paths=/home/you/.jkit/tools/jdk/21.0.13.1+2-temurin,/home/you/.jkit/tools/jdk/17.0.21.1+2-zulu
```

A later removal keeps them current:

```console
$ jkit remove jdk@17 zulu
removed jdk 17.0.21.1+2 zulu
  folder ~/.jkit/tools/jdk/17.0.21.1+2-zulu deleted
  file   ~/.m2/toolchains.xml updated
  file   ~/.gradle/gradle.properties updated
  link   ~/.jkit/current/jdk/17 removed
  link   ~/.jkit/current/jdk/17-zulu removed
```

Taking jkit's entries out again:

```console
$ jkit toolchains --gradle --remove
removed jkit's entries from ~/.gradle/gradle.properties
  file   ~/.gradle/gradle.properties updated
```

More:

```bash
jkit toolchains --maven --dry-run          # which JDKs it would list, and whether it creates the file
jkit toolchains --maven --gradle --remove  # before uninstalling jkit
```

## Exit codes

| Code | When |
| --- | --- |
| `0` | Shown, written, removed, or nothing to change. |
| `1` | A file jkit can't edit safely (no `</toolchains>`, markers twice or out of order) or can't write, or `--remove` without `--maven` or `--gradle`. |
| `2` | An unknown option. |

## JSON

`--json` prints `op` (`show`, `write` or `remove`), the `jdks` in the order the files list them,
and per file whether it existed, had jkit's entries (`managed`) and listed exactly those JDKs
(`current`), the `action` taken, and `warnings` about entries of your own. See
[`jkit toolchains` in JSON output](/reference/json/#jkit-toolchains).

## See also

- [Build tools](/guides/build-tools/#gradle-toolchains), for Gradle and Maven toolchains with jkit
- [`jkit doctor`](/reference/commands/doctor/)
- [Uninstall](/guides/uninstall/)
