# interactor-remesh-guest

A remesher, simplifier and level-of-detail builder for avatar meshes that runs as a sandbox guest and works on flat arrays.

## What it is for

`remesh.elf` takes positions, indices and textures as flat arrays and returns new ones: a voxel remesh, a simplified mesh, a level-of-detail chain with its error in metres, a texture atlas, and the skin weights and blendshapes carried back onto the new surface. It has no filesystem, sockets or host objects, so any editor with the sandbox host runs it unchanged. It is the remesh stage of RFD66606-2284's mobile avatar variant, and it runs meshoptimizer at the revision `guest/remesh/CITATION.cff` pins.

## Build and run

```sh
tools/build.sh --precision double --out build
```

This writes one ELF for the precision, single or double, with a list of the commits it was built against and the licences of what is linked into it. It finds `contract-runtime-guest` and `repository-riscv64-sysroot` through `GUEST_RUNTIME_ROOT` and `RISCV64_SYSROOT`, or under `WEFT_ROOT`, the goal manifest's workspace. `MESHOPTIMIZER_DIR` names a meshoptimizer checkout at the commit in `guest/remesh/CITATION.cff`.

The build script compiles the guest with the riscv64 toolchain and, given the sandbox host's probe, runs each gate clean and against its planted defect. Its header names the paths it reads from the environment.

```sh
pixi exec -s clangxx -s lld -s cmake -s ninja -- tests/remesh/build.sh
```

## Status

The `guest` workflow builds both precisions and releases them from `main`. The gates are run by hand and need a sandbox host.

## Licence

MIT; see LICENSE.
