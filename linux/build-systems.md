# Build Systems: Yocto, Buildroot & Cross-Compilation

## Q: Yocto vs Buildroot — which and why? (a very common senior question)
| | Buildroot | Yocto / OpenEmbedded |
|---|---|---|
| Model | make + Kconfig, builds one image | bitbake, recipes, layers, package feeds |
| Learning curve | a day | weeks |
| Build time | ~30 min | hours (first), then sstate cache |
| Output | rootfs image, no package manager by default | image **and** RPM/deb/ipk feeds |
| Incremental updates | rebuild the image | package updates possible |
| Customization | patches + `br2-external` tree | layers, `.bbappend`, no forking upstream |
| Best for | small, fixed, single-purpose devices | complex products, long life, many variants, BSP vendors |
Honest answer: Buildroot when the device is simple and the team is small; Yocto when you
have a vendor BSP, multiple product variants, license compliance obligations, and a
multi-year maintenance horizon. Both are reproducible; neither is "better".

## Q: Yocto vocabulary you must get right
- **BitBake** — the task executor. **Recipe (`.bb`)** — how to fetch/patch/configure/build/
  package one component. **`.bbappend`** — modify a recipe from another layer *without
  editing it*. **Layer** (`meta-*`) — a collection of recipes/config with a `layer.conf`,
  added to `bblayers.conf`. **Machine** (`MACHINE=`) — the board. **Distro** (`DISTRO=`) —
  policy (libc, init system, features). **Image recipe** — what goes in the rootfs.
- Recipe variables: `SRC_URI`, `SRCREV`, `LICENSE`, `LIC_FILES_CHKSUM`, `DEPENDS`
  (build-time), `RDEPENDS` (runtime), `inherit` (classes: `autotools`, `cmake`, `systemd`,
  `kernel`, `module`), `do_fetch/do_configure/do_compile/do_install/do_deploy`,
  `FILES:${PN}`, `PACKAGECONFIG`.
- **sstate cache** and `DL_DIR` — share these across a team/CI or you'll rebuild the world.
- `devtool modify/add/finish` — the sane way to hack on a component.
- `bitbake -c menuconfig virtual/kernel`, `bitbake -e recipe | grep ^VAR` (why is this
  variable that value?), `bitbake -g` for dependency graphs, `oe-pkgdata-util`.

## Q: Write a trivial Yocto recipe
```bitbake
SUMMARY = "My daemon"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=..."
SRC_URI = "git://git.example.com/app.git;protocol=https;branch=main \
           file://app.service"
SRCREV = "a1b2c3..."
S = "${WORKDIR}/git"
inherit cmake systemd
SYSTEMD_SERVICE:${PN} = "app.service"
DEPENDS = "zlib"
RDEPENDS:${PN} = "bash"
```

## Q: Buildroot basics
`make menuconfig` → `make` produces `output/images/`. `defconfig` files under `configs/`;
keep your customization in a **`br2-external`** tree (your own packages, board files,
post-build/post-image scripts, rootfs overlay) so you never fork Buildroot itself.
`make savedefconfig`, `make linux-menuconfig`, `make sdk`, `make graph-depends`.
Note Buildroot's rule: **no incremental rebuild guarantees** after config changes — when in
doubt, clean.

## Q: What is a cross toolchain / SDK?
Compiler + binutils + libc + sysroot targeting a different architecture.
`aarch64-linux-gnu-gcc --sysroot=/path/to/sysroot`. Yocto: `bitbake meta-toolchain` or
`-c populate_sdk` produces an installer with an `environment-setup-*` script that sets
`CC`, `CXX`, `CFLAGS`, `PKG_CONFIG_SYSROOT_DIR`, `OE_CMAKE_TOOLCHAIN_FILE`.
Buildroot: `make sdk`. CMake wants a **toolchain file**; autotools wants `--host=`;
Meson wants a cross file.
Naming: `arch-vendor-os-abi` → `arm-none-eabi` (bare metal), `arm-linux-gnueabihf`
(32-bit hard-float Linux), `aarch64-linux-gnu`, `arm-linux-musleabihf`.

## Q: Common cross-compile failures
- Host headers/libs leaking in (missing `--sysroot`, `pkg-config` pointing at the host).
- `configure` tries to **run** a target binary → `ac_cv_*` cache variables or `--host` set
  properly.
- ABI mismatch: soft-float vs hard-float, `-march`/`-mfpu` differences, `_FILE_OFFSET_BITS`.
- libc version skew: built against glibc 2.36, target has 2.31 → `GLIBC_2.34 not found`.
- Different libc entirely (musl vs glibc). `file`, `readelf -h`, `readelf -d` diagnose it.
- Wrong `CMAKE_FIND_ROOT_PATH` so CMake finds host libraries.

## Q: Make / CMake questions
Make: targets, prerequisites, recipes (tabs!), `$@ $< $^`, pattern rules, `.PHONY`,
automatic dependency generation (`-MMD -MP`), parallel `-j` and why missing dependencies
break it. CMake: `add_executable`, `target_link_libraries(app PRIVATE foo)`,
`target_include_directories`, `PUBLIC/PRIVATE/INTERFACE` (usage requirements),
out-of-source builds, `CMAKE_TOOLCHAIN_FILE`, `CMAKE_BUILD_TYPE`, `find_package`,
`ExternalProject`/`FetchContent`. Ninja for speed, `ccache` for rebuilds.

## Q: How do you version and reproduce a firmware build?
Pin every source revision (SRCREV / git submodules / Buildroot hashes), record the git
describe of your manifest in the image and print it at boot, archive the toolchain (or
build in a container), keep the `.map`/symbol files and the SBOM, and make CI the only
thing that produces release artifacts. Yocto's `buildhistory` and license manifests exist
for exactly this; so does `SOURCE_DATE_EPOCH` for reproducible builds.

## Q: Licensing — why does your build system care?
GPL/LGPL obligations mean you must be able to produce the corresponding sources and, for
LGPL, allow relinking. Yocto tracks `LICENSE` per recipe and can generate license
manifests and source archives (`archiver` class), and `INCOMPATIBLE_LICENSE` blocks GPLv3
for products that need it. Mentioning this in an interview is a strong senior signal.

## Q: Where does the kernel fit?
Yocto: `linux-yocto` or a vendor recipe; configure with `.cfg` fragments and
`defconfig` in a `.bbappend`; out-of-tree modules via `inherit module`.
Buildroot: `BR2_LINUX_KERNEL_*` options, kernel patches in your external tree.
Never hand-edit `.config` on the build machine and call it done — commit fragments.

See also: [boot.md](boot.md), [linux-basics.md](linux-basics.md), [kernel-modules.md](kernel-modules.md)
