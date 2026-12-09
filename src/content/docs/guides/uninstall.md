---
title: Uninstalling jkit
description: Remove jkit's shell hook, everything it installed, and the jkit binary itself, and know what jkit never touched.
sidebar:
  order: 10
  label: Uninstall
---

This guide removes jkit completely. It takes three steps, because jkit keeps everything in one
folder and changes only one file outside it, unless you asked it to write more.

```bash
jkit hook --uninstall          # take the hook out of your shell's startup file
jkit toolchains --maven --gradle --remove   # only if you ran jkit toolchains
rm -rf ~/.jkit                 # every install, link, cached list and setting
brew uninstall jkit            # or the command for how you installed it (below)
```

Do them in this order: the first steps need jkit. On Windows, run `jkit env --uninstall` first if
you ran `jkit env --install` ([below](#windows-user-environment)), then take the hook line out of
your PowerShell `$PROFILE` by hand ([below](#1-remove-the-shell-hook)).

## 1. Remove the shell hook

```console
$ jkit hook --uninstall
removed the jkit hook from ~/.bashrc
  file   ~/.bashrc updated
  open shells keep the hook until they exit
```

It takes out only the marked block that `jkit hook --install` added, and nothing else in the
file. For fish, it deletes `~/.config/fish/conf.d/jkit.fish`, which is jkit's own file.

- Without a shell name it uses your login shell (`$SHELL`). If you added the hook for more than
  one shell, run it for each: `jkit hook zsh --uninstall`, `jkit hook fish --uninstall`.
- If you added the hook by hand (`eval "$(jkit hook bash)"` in your startup file), jkit says which
  line loads it; remove that line yourself.
- **PowerShell:** `jkit hook --install` doesn't edit PowerShell profiles, so neither does
  `--uninstall`. Open your profile (`notepad $PROFILE`) and delete the
  `jkit hook pwsh | Out-String | Invoke-Expression` line.
- **Git Bash:** jkit has no hook there, but an older jkit's `jkit hook --install` may have added a
  block to Git Bash's `~/.bashrc`; `jkit hook bash --uninstall` takes it out.

Shells that are already open keep the hook until you close them.

### Windows user environment

If you ran `jkit env --install`, undo it while jkit is still there:

```powershell
jkit env --uninstall
```

It removes only what `--install` set (the `*_HOME` variables naming jkit's global links, and
their `bin` folders in your user `PATH`), and puts back a `*_HOME` of your own that `--install`
replaced, kept in `JKIT_SAVED_<TOOL>`, unless that folder no longer exists. Each change is
printed.

### Toolchains files

If you ran `jkit toolchains --maven` or `--gradle`, take jkit's entries out of
`~/.m2/toolchains.xml` and `gradle.properties` while jkit is still there:

```bash
jkit toolchains --maven --gradle --remove
```

It removes only jkit's block (Maven) and jkit's paths and marker comment (Gradle), and leaves your
own entries and the rest of each file as they were. `jkit toolchains` without a flag shows
whether either file has jkit's entries.

## 2. Remove jkit's folder

Every JDK, Maven, Gradle and sbt jkit installed, the global links, the cached version lists and
`config.toml` live in one folder:

```bash
rm -rf ~/.jkit
```

If you set `JKIT_HOME`, delete that folder instead, and remove the `export JKIT_HOME=…` line from
your profile. On Windows the folder is `%USERPROFILE%\.jkit`.

This can't be undone; any version you want again has to be downloaded again. If you want to keep
one JDK, copy its folder out of `~/.jkit/tools/jdk/` first.

## 3. Remove the jkit binary

Use the same tool you installed it with:

| Installed with | Remove with |
|---|---|
| Homebrew | `brew uninstall jkit` (and `brew untap adriandeleon/tap` if nothing else uses the tap) |
| apt | `sudo apt remove jkit` |
| dnf (an `.rpm`) | `sudo dnf remove jkit` |
| winget | `winget uninstall AdrianDeLeon.jkit` |
| the Windows `.msi` | uninstall jkit in Settings → Apps (or `msiexec /x jkit-<version>-windows-x64.msi`): this takes jkit's folder off `PATH` again |
| a `.tar.gz` or `.zip` | delete the `jkit` (or `jkit.exe`) you put on `PATH`, for example `sudo rm /usr/local/bin/jkit`, and the `jkit.old` a `jkit self-update` leaves next to it; on Windows, also `vcruntime140.dll`, `vcruntime140_1.dll` and any `jkit.exe.old` or `jkit.exe.1.old` next to it |

If you added the Vitrina apt repository only for jkit, you can remove it too:

```bash
sudo rm /etc/apt/sources.list.d/vitrina.sources /etc/apt/keyrings/vitrina.asc
sudo apt update
```

Not sure how it was installed? `which -a jkit` (or `where.exe jkit` on Windows) shows where it
is: under `/opt/homebrew`, `/usr/local/Cellar` or `/home/linuxbrew` it's Homebrew, in `/usr/bin`
a Linux package.

## Things you may have set up yourself

jkit didn't make these, so it can't undo them, but they point into `~/.jkit` and stop working
once it's gone:

- **IDE settings** that point at `~/.jkit/global/jdk`, `~/.jkit/current/` or a folder under
  `~/.jkit/tools/`.
- **Windows environment variables** you set by hand: a `JAVA_HOME` set to
  `%USERPROFILE%\.jkit\global\jdk`, and `%JAVA_HOME%\bin` in your user `Path`. (What
  `jkit env --install` set, `jkit env --uninstall` removes.)
- **Build tool settings** you wrote by hand: `org.gradle.java.home`, paths of your own in
  `org.gradle.java.installations.paths`, or `jdkHome` entries outside jkit's block in
  `~/.m2/toolchains.xml` that point into `~/.jkit` (see [Build tools](/guides/build-tools/)).
- **Your settings for jkit** in your profile or CI: `JKIT_*` variables, and `jkit exec` or
  `jkit sync` steps in scripts and pipelines.
- **Project files**: `jkit.toml` files you committed stay in their repositories. They're harmless
  without jkit; delete them if no one on the project uses jkit.

## What jkit never touched

jkit writes only inside `~/.jkit` (or `JKIT_HOME`), plus the hook block in your shell's startup
file (or fish's `conf.d/jkit.fish`), the `jkit.toml` files you asked it to write with
`jkit pin`, its own entries in `~/.m2/toolchains.xml` and `gradle.properties` after
`jkit toolchains`, and on Windows the user environment variables `jkit env --install` sets. While a command runs, the hook also uses a temporary file in your temp folder, which
it deletes right after.

It never changes:

- JDKs installed another way: OS packages, `/usr/lib/jvm`, `/Library/Java/JavaVirtualMachines`,
  `update-alternatives`, `/usr/bin/java`.
- Other tools' folders: `~/.sdkman`, `~/.asdf`, `~/.jenv`, mise's folders.
- Build tool caches and settings: `~/.m2`, `~/.gradle`, `~/.ivy2`, `~/.sbt`, apart from the
  toolchains entries above. Dependencies and wrapper downloads your builds made stay there.
- System-wide settings, or other users' files.

So after these three steps, your machine is as it was before jkit, apart from those caches your
builds filled.
