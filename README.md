# Sprout: Patched Dependencies

Currently, sprout requires some patched dependencies to work around usage of simd.

Both `moxcms` and `simd-adler32` are used for the image library for the splash screen feature.

## moxcms

- Removed NEON, SSE, and AVX support.
- Patch to build with cargo workspace.

## simd-adler2

- Made compilation function on UEFI targets.
- Patch to build with cargo workspace.
