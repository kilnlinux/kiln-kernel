<div align="center">

# linux-kiln

**The [Kiln Linux](https://github.com/kilnlinux/Kiln-Linux) kernel: Arch's kernel, built with Clang ThinLTO for modern CPUs.**

[GPL-2.0](https://www.kernel.org/doc/html/latest/process/license-rules.html) kernel · [0BSD](LICENSE) packaging · x86-64-v3

</div>

> [!NOTE]
> No benchmarks yet. `linux-kiln` is built to be faster, but Kiln publishes no
> speed claims until there are reproducible measurements to back them.

## What it is

`linux-kiln` is Arch Linux's official `linux` package with three changes, and
nothing else:

| Change | Why |
|---|---|
| Built with **Clang/LLVM** instead of GCC | Needed for ThinLTO |
| **ThinLTO** (link-time optimisation across the whole kernel) | Lets the compiler optimise across files |
| Compiled for **x86-64-v3** (`-march=x86-64-v3`) | Uses AVX2 and other instructions every CPU from about 2015 has |

Same source, same patches, same configuration as Arch's kernel otherwise. The
build follows Arch's kernel releases, including security updates.

### Will it run on my CPU?

It needs an **x86-64-v3** CPU: Intel Haswell (4th gen Core, 2013) or newer, or
any AMD Ryzen. Check with:

```sh
/lib/ld-linux-x86-64.so.2 --help | grep 'x86-64-v3 (supported'
```

On an older CPU it will not boot. Kiln's installer checks this and only installs
`linux-kiln` where it works, and always keeps the stock `linux` kernel as a
fallback in the boot menu.

### DKMS modules (NVIDIA and others)

Out-of-tree modules for a Clang-built kernel must be built with Clang too.
`linux-kiln-headers` depends on `clang`, `llvm` and `lld`, so DKMS has what it
needs.

## Getting it

On Kiln Linux, `linux-kiln` comes from Kiln's signed `[kiln]` package
repository and updates with the rest of the system (`sudo pacman -Syu`, or
Kiln Hub's Updates page). To add it as a kernel, use Kiln Hub's Kernels page, or:

```sh
distroctl kernel install linux-kiln
```

## Maintaining it

Every Arch kernel release, including security fixes:

```sh
./sync.sh          # regenerate PKGBUILD and config from Arch's linux package
git diff           # review what changed upstream
git commit -am "Update to <version>"
```

`sync.sh` refuses to run if Arch's PKGBUILD has changed in a way its edits no
longer match, instead of producing a half-modified kernel. Then, from the
[Kiln Linux](https://github.com/kilnlinux/Kiln-Linux) repository (this repo is
its `packages/linux-kiln` submodule):

```sh
git -C packages/linux-kiln pull
sudo make packages ONLY=linux-kiln   # clean-chroot build, over an hour
make publish                          # sign and upload to the [kiln] repository
```

Never edit `PKGBUILD` by hand: change `sync.sh` so the change survives the next
update.

## Files

```
PKGBUILD        generated from Arch's linux package by sync.sh
config.x86_64   Arch's kernel configuration (ThinLTO is switched on at build time)
keys/pgp/       public keys of the kernel maintainers who sign the source
sync.sh         regenerates the above from Arch's packaging
```

## License

The packaging in this repository (`PKGBUILD`, `sync.sh`) is derived from Arch
Linux's `linux` package and, like it, is under the [0BSD licence](LICENSE).
The Linux kernel it builds is under the GNU GPL version 2.

Kiln Linux is not affiliated with or endorsed by Arch Linux.
