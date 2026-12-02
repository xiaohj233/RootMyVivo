# `lkm/` - out-of-tree LKM for the W1c fix

Source for the kernel module that ships prebuilt at
`app/src/main/jni/ko/dfroot-android15-6.6.ko`.

## License

This directory is a port of
[`DONGDERS/DirtyFalg-vr`](https://github.com/DONGDERS/DirtyFalg-vr)
(GPL-2.0). The full license text is in [`LICENSE`](LICENSE). Provenance, in
`dfroot.c`'s file header:

```
diabl0w/DFRoot             GPL-2.0
  mitschud/DirtyFrag       GPL-2.0
    DONGDERS/DirtyFalg-vr  GPL-2.0
      lkm/dfroot.c         (this directory)
```

The GPL-2.0 scope covers this directory only. The rest of the repository is
unaffected: `libdfroot.so` is a standalone PIE executable invoked through
`ProcessBuilder`, not a JNI library, and it shares no symbols with the Kotlin
layer (`readelf -d` lists only `libc`/`libdl`/`liblog`; `nm -D --defined-only`
is empty). Source and binary are separate programs talking over argv and a
socket, which is aggregation rather than a derived work.

## Build

`make` with an Android NDK toolchain, or let
`.github/workflows/build-native.yml` do it and diff the artifact against the
committed `.ko`.
