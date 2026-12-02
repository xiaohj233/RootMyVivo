# Licensing notice

This repository is a fork of [`zenyxx-xd/RootMyVivo`](https://github.com/zenyxx-xd/RootMyVivo)
and is kept for personal use and for submitting changes back upstream.
It is **not** a re-licensing of the upstream project.

## Upstream

`zenyxx-xd/RootMyVivo` ships **no license file**, so by default all rights are
reserved by its author. Nothing in this fork changes that. Baseline permission
to use, copy, or redistribute the upstream code must come from the upstream
author, not from this fork.

## `lkm/` - GPL-2.0

Everything under `lkm/` is a port of
[`DONGDERS/DirtyFalg-vr`](https://github.com/DONGDERS/DirtyFalg-vr), which is
GPL-2.0. The full license text is kept at [`lkm/LICENSE`](lkm/LICENSE), and the
provenance chain is documented in the file header of `lkm/dfroot.c`:

```
diabl0w/DFRoot            GPL-2.0
  mitschud/DirtyFrag      GPL-2.0
     DONGDERS/DirtyFalg-vr GPL-2.0
        lkm/dfroot.c (this fork)
```

The GPL-2.0 scope covers `lkm/` only. It does not extend to the rest of this
repository - see below.

## Why the rest is not GPL

`libdfroot.so` is a standalone PIE executable, launched via `ProcessBuilder`
with command-line arguments. It is not loaded as a JNI library and shares no
symbols with the Kotlin layer (`readelf -d` shows only `libc`/`libdl`/`liblog`;
`nm -D --defined-only` exports nothing). The two components communicate only
through argv and sockets, which is mere aggregation rather than a derived work.

## Releases

Binary releases built from this fork are published for convenience. The exact
source they were built from is the commit tagged in each release. If you need
the source for a given APK, see the release notes for the commit SHA.

## Fourth-party components

The `ko` binaries under `app/src/main/jni/ko/` predate `lkm/` - upstream has
been shipping compiled `.ko` files without accompanying source since v1.3.3.
This fork does not claim any license for those upstream binaries.
