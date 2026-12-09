---
title: jkit install
description: Download, check and install a JDK, GraalVM, Maven, Gradle or sbt version, making the first one of each tool the default.
sidebar:
  order: 2
---

Resolves a version, downloads it, checks it, and installs it under `~/.jkit/tools/`. It never
prompts.

## Usage

```text
jkit install [-hnV] [--allow-unverified] [--fx] [--json] [--no-default]
             [--offline] [--pre] [--refresh] <tool>[@version] [<vendor>]
```

## What it does

1. **Resolves the version.** It asks the tool's source for the newest build that matches, from the
   vendor you typed or else your default vendor (`jdk.vendor`, Temurin unless you changed it). It
   never picks another vendor: if yours has no matching build, it fails and lists the vendors that
   have that version; when none has it, the hint says so and names the newest build of that
   release. `@lts` becomes the newest long-term-support release (with a vendor, that vendor's
   newest LTS release). If the vendor stopped updating the release (openjdk and GraalVM CE publish
   only its first updates), it warns and says where the newest build is. See
   [how a version resolves](/reference/versions-and-vendors/#how-a-version-resolves).
2. **Stops if it's already installed**, saying so (exit code 0).
3. **Downloads it** over HTTPS, with a progress bar when attached to a terminal; without one (a CI
   log), a progress line at each quarter and at least every 30 seconds. A download that, 30 seconds
   in, would take more than 10 more minutes reconnects once. A download that breaks off goes on
   from where it stopped (an HTTP Range request), as long as the server named the file's version
   (ETag or Last-Modified) and still serves it; the checks below are on the whole file. A download
   slower on average than `JKIT_NETWORK_MIN_SPEED` (32 KB/s by default), or one that stalls,
   fails. A build jkit would refuse for its signature is refused before the download.
4. **Checks it** against the checksum its source publishes and, for Temurin, Microsoft, Corretto,
   Maven 3.9.0+ and sbt, the publisher's OpenPGP signature. A download with no checksum, or a
   signature that is missing or isn't by the publisher's key, is refused unless you pass
   `--allow-unverified` (Corretto's signature stands in for its missing checksum). A signature
   that doesn't match always stops it. A build checked by its checksum alone says
   `checksum checked (sha256)`. See [Security](/reference/security/).
5. **Unpacks and checks the archive** in `~/.jkit/tmp/`, then moves it into
   `~/.jkit/tools/<tool>/<version>[-<vendor>]` in one step.
6. **Makes it the default** if it's the first install of that tool: it points
   `~/.jkit/global/<tool>` at it, as `jkit use … --global` would. `--no-default` skips this. Later
   installs never change the default; jkit prints the command that would. In a shell with the
   hook, a first install also sets `JAVA_HOME` (or the tool's `*_HOME`) right away, and says so.
7. **Updates the links in `~/.jkit/current/`**: the release's link (`current/jdk/21`,
   `current/maven/3.9`) now points at the new build, if it is the newest of its release. The first
   install makes `current/` and says so. Early-access builds get no link. See
   [`current/`](/reference/files-and-folders/#current).
8. **Updates the toolchains files** that list jkit's JDKs, after a JDK install (see
   [`jkit toolchains`](/reference/commands/toolchains/)).

Every change is printed: the global link, the links in `current/`, variables set in this shell, a
toolchains file updated, and what the check found.
The "installed → folder" line names the new folder; `--json` also lists the folder created and the
cache files written. Pre-releases are left out unless you pass `--pre` or name an exact
pre-release version (`maven@4.0.0-rc-4`); for a JDK release that has only early-access builds so
far (`jkit install jdk@28` before its release), the error says to add `--pre`.

The first `jkit install graalvm` sets the default `graalvm`, not the default `jdk`. Installing a
GraalVM-based JDK doesn't count as the first `jdk` install either.

Parallel installs (two terminals, CI jobs sharing a home) download side by side; a second
install of the same build waits for the first, and downloads only if that one failed.

Ctrl-C, SIGTERM or SIGHUP during a download deletes the partial file and says so; nothing
half-installed is left in `tools/` or `tmp/`. See [Exit codes](/reference/exit-codes/#signals).

The vendor goes after the version, with a space: `jkit install jdk@21.0.5-amzn`, as SDKMAN writes
it, is refused (exit code 2) with `jdk@21.0.5 corretto` as the hint, and so is JavaFX written that
way (`jdk@21-zulu-fx`). A CRaC build (`jdk@17.0.13-crac`) is refused: jkit doesn't install those.
A version typed after a space (`jkit install jdk 21`) is refused with `jdk@21` as the hint.

### `--dry-run`

`jkit install … --dry-run` (or `-n`) resolves the version as above and shows which build would be
installed, from which host, and what would check it (the publisher's signature, the checksum and
its algorithm), or that it would be refused because there is nothing to check it with. It
downloads nothing and changes nothing outside the version-list cache. Whether the signature
itself is good is known only once the real install fetches it.

## Options

| Option | Description |
| --- | --- |
| `<tool>[@version]` | `jdk`, `graalvm`, `maven`, `gradle` or `sbt`; `@21`, `@21.0.5`, `@lts` or `@latest` (the default). |
| `<vendor>` | A JDK vendor, such as `temurin`, `zulu`, `corretto` (see `jkit search jdk`). JDK and GraalVM only. |
| `--allow-unverified` | Install even when the download has no published checksum, or its publisher's signature can't be checked (it can't be fetched or read, or isn't by a key jkit has). The install is marked unverified and says why. A signature that doesn't match still stops it. |
| `--fx` | A JavaFX build. |
| `-n`, `--dry-run` | Show which build would be installed and how it would be checked; download nothing. |
| `--no-default` | Don't make it the default, even when it's the first of its tool. |
| `--pre` | Allow pre-releases. |
| `--offline` | Never contact the network; use cached version lists only (what `jkit search … --offline` would show). An install still needs to download, so this fails unless the version is already installed. When the cache can't answer, the error names the search that fills it. |
| `--refresh` | Fetch version lists again instead of using the cache. |
| `--json` | Print one JSON document on stdout instead of text. |
| `-h`, `--help` | Show help and exit. |
| `-V`, `--version` | Print jkit's version and exit. |

## Examples

The first JDK becomes the default:

```console
$ jkit install jdk@21
downloading jdk 21.0.13.1+2 temurin from github.com
installed jdk 21.0.13.1+2 temurin → ~/.jkit/tools/jdk/21.0.13.1+2-temurin
  link   ~/.jkit/global/jdk → ~/.jkit/tools/jdk/21.0.13.1+2-temurin
  set    JAVA_HOME=~/.jkit/global/jdk
  PATH   + ~/.jkit/global/jdk/bin
  folder ~/.jkit/current created
  signature checked: signed by Adoptium (key 843C48A565F8F04B)
  new shells with the jkit hook: JAVA_HOME=~/.jkit/global/jdk, PATH includes ~/.jkit/global/jdk/bin
  it's the default jdk now (the first one installed); to clear it: jkit reset jdk --global
  made ~/.jkit/current with a link per release to its newest build (2 links, e.g. current/jdk/21): point an IDE or Gradle there and it follows jkit upgrade
```

A second JDK doesn't change the default:

```console
$ jkit install jdk@17 zulu
downloading jdk 17.0.21.1+2 zulu from cdn.azul.com
installed jdk 17.0.21.1+2 zulu → ~/.jkit/tools/jdk/17.0.21.1+2-zulu
  link   ~/.jkit/current/jdk/17-zulu → ~/.jkit/tools/jdk/17.0.21.1+2-zulu
  link   ~/.jkit/current/jdk/17 → ~/.jkit/tools/jdk/17.0.21.1+2-zulu
  checksum checked (sha256)
  make it the default: jkit use jdk@17 zulu --global
```

Build tools:

```console
$ jkit install maven@3.9
downloading maven 3.9.16 from repo.maven.apache.org
installed maven 3.9.16 → ~/.jkit/tools/maven/3.9.16
  link   ~/.jkit/global/maven → ~/.jkit/tools/maven/3.9.16
  set    MAVEN_HOME=~/.jkit/global/maven
  PATH   + ~/.jkit/global/maven/bin
  link   ~/.jkit/current/maven/3.9 → ~/.jkit/tools/maven/3.9.16
  signature checked: signed by Apache Maven (Slawomir Jaranowski, key 9EB80E92EB2135B1)
  new shells with the jkit hook: MAVEN_HOME=~/.jkit/global/maven, PATH includes ~/.jkit/global/maven/bin
  it's the default maven now (the first one installed); to clear it: jkit reset maven --global
```

What an install would do, without downloading:

```console
$ jkit install jdk@21 --dry-run
would install jdk 21.0.13.1+2 temurin from github.com
  would check: Adoptium's signature and sha256 checksum
  would be the default jdk (the first one installed)
$ jkit install maven@3.0 -n
would install maven 3.0.5 from repo.maven.apache.org
  would check: sha1 checksum (catches a broken download, not a tampered one)
```

More:

```bash
jkit install jdk                     # newest JDK from your default vendor
jkit install jdk@lts zulu            # newest LTS release from Zulu
jkit install jdk@21.0.5 corretto     # newest 21.0.5 build from Corretto
jkit install jdk@21 zulu --fx        # with JavaFX
jkit install graalvm@25              # GraalVM Community 25, for GRAALVM_HOME
jkit install gradle@8.14
jkit install sbt
jkit install jdk@21 --no-default     # in CI: don't touch the global default
```

When the vendor has no matching build:

```console
$ jkit install jdk@8 microsoft
error: microsoft has no build matching jdk@8 for linux-x64
  available from: bisheng, corretto, dragonwell, kona, liberica, openjdk, openlogic, semeru, temurin, trava, zulu
```

When the vendor stopped updating the release:

```console
$ jkit install jdk@21 openjdk
warning: openjdk stopped updating 21 at 21.0.2+13; the newest 21 is 21.0.13.1+5 (corretto, dragonwell, kona, …): jkit install jdk@21
downloading jdk 21.0.2+13 openjdk from download.java.net
installed jdk 21.0.2+13 openjdk → ~/.jkit/tools/jdk/21.0.2+13-openjdk
  checksum checked (sha256)
  make it the default: jkit use jdk@21 openjdk --global
```

## Exit codes

| Code | When |
| --- | --- |
| `0` | Installed, or already installed; with `--dry-run`, also when the install would be refused. |
| `1` | No matching build, a download or check failed, a download with no checksum or a signature jkit can't check without `--allow-unverified`, or `--offline` when it needs to download. |
| `2` | Unknown tool or vendor, a version that isn't one (also with a vendor in it: `jdk@21.0.5-amzn`), a version after a space (`jdk 21`), a vendor on Maven, Gradle or sbt, or a non-GraalVM vendor for `graalvm`. |

## JSON

`--json` prints `status` (`installed` or `already-installed`), `dryRun`, `verified`, `signedBy`,
`behind` (when the vendor stopped updating the release, else null), the install object, `changes`
and `notes`. With `--dry-run`, `status` is `would-install` or `would-refuse`, with the build's
`url`, `signedBy`, `checksumAlgorithm` and `wouldBeDefault`. See
[`jkit install` in JSON output](/reference/json/#jkit-install).

## See also

- [`jkit search`](/reference/commands/search/) to see what exists
- [`jkit use`](/reference/commands/use/) to switch, [`jkit upgrade`](/reference/commands/upgrade/)
  to update
- [`jkit pin`](/reference/commands/pin/) and [`jkit sync`](/reference/commands/sync/) for projects
- [Security](/reference/security/) for what is checked
