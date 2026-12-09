---
title: Maven, Gradle and sbt
description: Install and switch Maven, Gradle and sbt with jkit, use the Maven and Gradle wrappers and sbt's launcher with a jkit JDK, and let Gradle and Maven toolchains find jkit's JDKs.
sidebar:
  order: 4
  label: Build tools
---

This guide covers the build tools: installing Maven, Gradle and sbt with jkit, how jkit works with
the wrappers many projects ship (`./mvnw`, `./gradlew`), and how Gradle and Maven toolchains can
use the JDKs jkit installs. It's for Java and Scala developers who already know their build tool.

## Installing and switching

Maven, Gradle and sbt work like JDKs, without vendors:

```bash
jkit search maven               # versions available (also: gradle, sbt)
jkit search maven@3.9           # only 3.9.x
jkit install maven              # newest Maven
jkit install gradle@8.14        # newest 8.14.x
jkit install sbt@1.10
jkit use gradle@9 --global      # the default for new shells
jkit use maven@3.9              # this shell only
jkit pin gradle@8.14            # this project (jkit.toml)
```

The first version of each tool you install becomes its global default. The hook then sets
`MAVEN_HOME`, `GRADLE_HOME` or `SBT_HOME` and puts the tool's `bin` folder on `PATH`, so `mvn`,
`gradle` and `sbt` run the version jkit picked, on the JDK in `JAVA_HOME`. In a shell with the
hook, a first install sets the variable and `PATH` right away, and says so.

`jkit upgrade` stays within a Maven or Gradle minor release: a global Maven 3.9.9 moves to the
newest 3.9.x (3.9.11, say), not to 3.10. To move to a new minor release, install it and make it
the default (`jkit use maven@3.10 --global`). sbt, like the JDK, stays within its major version.
`jkit prune` counts a build as superseded the same way.

Where they come from, and how they're checked:

| Tool | Source | Check |
|---|---|---|
| Maven | Maven Central (`apache-maven-<version>-bin.zip`) | its checksum; from 3.9.0, also the release manager's OpenPGP signature, which must be good. Very old releases with only a SHA-1 checksum install with a warning, marked unverified. |
| Gradle | services.gradle.org | its SHA-256 checksum. Gradle publishes no signatures. |
| sbt | sbt's GitHub releases (versions listed from Maven Central); 1.3.0 and later | its checksum and OpenPGP signature |

Release candidates and milestones are hidden unless you add `--pre` (`jkit search maven --pre`,
`jkit install maven@4 --pre`). An exact pre-release version (`maven@4.0.0-rc-4`, say) asks for it
by itself. See [Security](/reference/security/) for how downloads are checked.

Each Maven release is signed by whichever Apache release manager cut it, and jkit has the keys of
the ones who signed 3.9.0 and later. A release by someone new is refused until a jkit release adds
their key: `jkit self-update`, then try again. `--allow-unverified` installs it on the checksum
alone, marked unverified. See [Troubleshooting](/help/troubleshooting/#signature-missing-or-by-an-unknown-key).

## Projects with a wrapper

Many projects ship the Maven Wrapper (`mvnw`) or the Gradle Wrapper (`gradlew`). The wrapper
names the exact Maven or Gradle version in the repository and downloads it on first use, into
`~/.m2/wrapper` or `~/.gradle/wrapper`. jkit doesn't replace that, and doesn't need to: keep
using the wrapper, and let jkit supply the JDK.

Both wrappers run on the JDK in `JAVA_HOME` (or the `java` on `PATH` when it's unset), which is
exactly what jkit sets. So in a wrapper project, pin only the JDK:

```toml title="jkit.toml"
[tools]
jdk = "21"
```

```bash
./mvnw verify                          # with the hook: the project's JDK
jkit exec -- ./gradlew build           # without the hook (scripts, CI)
jkit exec jdk@17 -- ./gradlew build    # try another JDK for one run
```

You don't need Maven or Gradle installed through jkit at all for these projects. You need one
once to create a wrapper in a new project:

```bash
jkit exec gradle@9 -- gradle wrapper       # writes gradlew and gradle/wrapper/
jkit exec maven@3.9 -- mvn -N wrapper:wrapper
```

`jkit exec` with a tool named before `--` uses that version for one command, even if it isn't
the global one. It must be installed (`jkit install gradle@9` first).

Not every build-tool version runs on every JDK: an old Gradle may fail to start on a new JDK.
If a wrapper project breaks after you change the JDK, pin a JDK that its Gradle version
supports, or upgrade the wrapper.

## sbt: the launcher and the build's version

sbt has two versions. The one jkit installs is the **launcher**: the `sbt` command. Each build
names the sbt version it runs on in `project/build.properties`:

```ini title="project/build.properties"
sbt.version=1.10.7
```

The launcher reads that and downloads that sbt itself. So `sbt = "1.10"` in `jkit.toml` picks the
launcher only; the build still runs on whatever `project/build.properties` says. Any recent
launcher can start older builds, so most people install one launcher and leave it:

```bash
jkit install sbt
```

Like the wrappers, sbt runs on the JDK in `JAVA_HOME`, so pin the JDK in `jkit.toml` as for any
other project.

## Gradle toolchains

A Gradle build can ask for a JDK version that differs from the one Gradle itself runs on:

```kotlin title="build.gradle.kts"
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

Gradle then looks for a matching JDK on the machine. It finds the JDK it's running on (the one in
`JAVA_HOME`), but it doesn't look in `~/.jkit`. `jkit toolchains --gradle` tells it where jkit's
JDKs are:

```console
$ jkit toolchains --gradle
wrote jkit's 2 JDKs to ~/.gradle/gradle.properties
  file   ~/.gradle/gradle.properties updated
```

It writes every installed JDK's folder to `org.gradle.java.installations.paths` in
`gradle.properties`, under a marker comment:

```properties title="~/.gradle/gradle.properties"
# jkit toolchains: jkit rewrites the paths under /home/you/.jkit/tools/jdk on the next line; your own paths stay
org.gradle.java.installations.paths=/opt/jdk-17,/home/you/.jkit/tools/jdk/21.0.13.1+2-temurin,/home/you/.jkit/tools/jdk/17.0.21.1+2-zulu
```

- The file is `gradle.properties` in `$GRADLE_USER_HOME` when that is set, else in
  `~/.gradle`. On Windows, `%USERPROFILE%\.gradle`.
- Paths of your own in the property (`/opt/jdk-17` above) stay, ahead of jkit's. The rest of the
  file isn't touched.
- From then on, `jkit install`, `upgrade`, `remove`, `prune` and `sync` rewrite jkit's paths
  whenever the set of JDKs changes, and list the file with their other changes. Nothing to do
  after an upgrade.
- Early-access JDKs are listed too (only Maven's file leaves them out).

To see what it would write first, add `--dry-run`. `jkit toolchains` without a flag only shows
whether each file lists jkit's JDKs and is current. `jkit toolchains --gradle --remove` takes
jkit's paths and the marker out again, and leaves the rest of the file as it was. `jkit doctor`
warns when the file lists JDKs that are gone. See [`jkit toolchains`](/reference/commands/toolchains/).

If the build applies the foojay toolchains resolver plugin, Gradle downloads a JDK it can't find
into its own folder. With jkit's JDKs listed, it uses those first.

### The JDK Gradle runs on

`org.gradle.java.home` picks the JDK that runs Gradle itself, instead of `JAVA_HOME`. Point it at a
link in `~/.jkit/current/jdk/`, not at a folder under `tools/`: `current/jdk/21` always points at
the newest installed 21 (your default vendor's, if you have one), so `jkit upgrade` and
`jkit prune` don't break it.

```properties title="gradle.properties"
org.gradle.java.home=/home/you/.jkit/current/jdk/21
```

Use absolute paths: Gradle doesn't expand `~`. `current/jdk/21-zulu` names one vendor's 21.

## Maven toolchains

The Maven Toolchains Plugin (and plugins that support toolchains, such as the compiler and
surefire plugins) picks a JDK from `~/.m2/toolchains.xml`. `jkit toolchains --maven` lists jkit's
JDKs there:

```console
$ jkit toolchains --maven
wrote jkit's 2 JDKs to ~/.m2/toolchains.xml
  file   ~/.m2/toolchains.xml created
```

jkit writes one entry per JDK between two marker comments, and never touches anything outside
them:

```xml title="~/.m2/toolchains.xml"
<?xml version="1.0" encoding="UTF-8"?>
<toolchains>
  <!-- your own entries stay as they are -->
  <!-- jkit toolchains: begin. jkit rewrites the entries from here to the end marker -->
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>21</version>
      <vendor>temurin</vendor>
    </provides>
    <configuration>
      <jdkHome>/home/you/.jkit/tools/jdk/21.0.13.1+2-temurin</jdkHome>
    </configuration>
  </toolchain>
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>17</version>
      <vendor>zulu</vendor>
    </provides>
    <configuration>
      <jdkHome>/home/you/.jkit/tools/jdk/17.0.21.1+2-zulu</jdkHome>
    </configuration>
  </toolchain>
  <!-- jkit toolchains: end -->
</toolchains>
```

- `<version>` is the feature release (`21`, `17`), so `<version>21</version>` and `[21,22)`
  requirements match. `<vendor>` is jkit's vendor name, as `jkit list` shows it.
- When two entries match, Maven takes the first. jkit lists the newest release first and, within
  a release, your default vendor's JDK (`config.toml`'s `jdk.vendor`) first, as `jkit use` would
  pick it.
- Early-access JDKs are left out: `<version>28</version>` would match a `[17,)` requirement ahead
  of the releases.
- Entries you wrote yourself stay as they are, and Maven still reads them first if they come
  before the block. One that points into `~/.jkit/tools/jdk` gets a warning: its folder is gone,
  or jkit's block lists it too. Either way you can remove it.
- As for Gradle, `install`, `upgrade`, `remove`, `prune` and `sync` keep the block current from
  then on, `--dry-run` shows what would change, `--remove` takes the block out again, and
  `jkit doctor` warns about a file that lists JDKs that are gone.

Maven itself still runs on the JDK in `JAVA_HOME`.

## IDEs

IDEs run Maven and Gradle with a JDK of their own choosing. Point them at a jkit JDK as described
in [IDEs](/guides/ides/).
