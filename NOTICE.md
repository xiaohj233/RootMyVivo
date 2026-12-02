# Licensing notice

This repository is a fork of [`zenyxx-xd/RootMyVivo`](https://github.com/zenyxx-xd/RootMyVivo).
It exists to test a fix and to send that fix back upstream. It is not a
relicensing of anything.

## The upstream project has no license

`zenyxx-xd/RootMyVivo` ships no `LICENSE` file and its READMEs contain no
licensing or credits section, so by default its author reserves all rights.
That is a gap in the upstream project, and this fork cannot close it.

**Nothing here grants you any right to the upstream code.** If you need
permission to use, modify, or redistribute it, ask the upstream author.

## Where GPL-2.0 code actually is

The native layer is derived from [`diabl0w/DFRoot`](https://github.com/diabl0w/DFRoot),
which is GPL-2.0. Measured against DFRoot's `app/src/main/jni/`:

| File | Relation to DFRoot |
|---|---|
| `aes256.h` | byte-identical |
| `splicehelper.c` | byte-identical |
| `include.inc` | byte-identical |
| `dfexp.c` | modified, 58.7% of lines shared |
| `elf_parser.c` | modified, 58.5% of lines shared |
| `bootstrap.c` | modified, 43.3% of lines shared |
| `libcxx.S` | modified |
| `lkm/dfroot.c` | port of `DONGDERS/DirtyFalg-vr` (GPL-2.0) |

`dfexp.c`'s own header says it is written "on top of DFRoot sources"
("поверх исходников DFRoot"). The GPL-2.0 obligation for this code belongs to
whoever distributes it, and this fork does distribute it: binaries built from
these sources are published in Releases, and the corresponding source is the
tag each release names.

The full GPL-2.0 text is kept at [`lkm/LICENSE`](lkm/LICENSE). It is not at the
repository root because the root also contains upstream code that this fork has
no standing to license.

## DFRoot is itself assembled

DFRoot credits [`lsposed/lspromise`](https://github.com/lsposed/lspromise),
[`polygraphene/DFReroot`](https://github.com/polygraphene/DFReroot), and
[`combeng6th/DirtyInit`](https://github.com/combeng6th/DirtyInit). Its ability to
be GPL-2.0 depends on those projects. This fork takes no position on that chain
beyond saying the GPL-2.0 text applies to the files listed above.

## The Kotlin layer

`app/src/main/java/` is upstream work. It calls the native binary through
`ProcessBuilder`, but it is not copied from DFRoot's `ExploitRunner.java` - the
two differ in language and structure while sharing an argv contract. This fork
makes no claim about its licensing either way.

## What this fork does claim

Only the files this fork actually wrote, and only to the extent they are new:
the W1c changes in `lkm/dfroot.c`, the `--vr-auto`/`--vr-off` handling in
`dfexp.c`, `lkm/Makefile`, `lkm/README.md`, and the two `tools/` scripts.
Nothing else.
