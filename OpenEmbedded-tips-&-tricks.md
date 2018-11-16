# Introduction
Beauty of OpenEmbedded is in many things among which:
 1. Layers which may add new packages, scripts configs to underlying layers or equally well modify pretty much everything defined in underlying layers.
 2. `local.conf` file used for fine-tuning existing build. Again it allows to specify or override settings otherwise provided by used recipes.

And here we'll provide some interesting and useful examples.

## Select different toolchain components
By default OE will use Binutils and GCC defined in openembedded-core:
 - Binutils: https://github.com/openembedded/openembedded-core/tree/master/meta/recipes-devtools/binutils
 - GCC: https://github.com/openembedded/openembedded-core/tree/master/meta/recipes-devtools/gcc

These are upstream releases (version depend on OE branch is used, in master it will be the most recent release) with a couple of patches with critical fixes on top of them.

But there might be a need to use a different component version. In case of ARC we have our forks of both Binutils and GCC on GitHub which differ from upstream releases by some amount of not yet upstreamed or not yet accepted in upstream changes. This is especially interesting in between releases of upstream tools as we may have quite a few changes with important fixes which are essentially not yet a part of the upstream release and not yet pack-ported a separate patches to OE.

So to use ARC tools just mention in your `conf/local.conf`:
```
BINUVERSION = "arc"
GCCVERSION = "arc"
```

Note it's perfectly possible to specify only `BINUVERSION` or `GCCVERSION`.

## Use systemd instead of SystemV init

Again in your `conf/local.conf` add:
```
DISTRO_FEATURES_append = " systemd"
DISTRO_FEATURES_BACKFILL_CONSIDERED += "sysvinit"
VIRTUAL-RUNTIME_init_manager = "systemd"
VIRTUAL-RUNTIME_initscripts = "systemd-compat-units"
```

Note that in OE `systemd` requires support of `cgroups` in the Linux kernel, otherwise on boot you'll see:
```
Freeing unused kernel memory: 23176K
This architecture does not have kernel memory protection.
[!!!!!!] Failed to mount API filesystems, freezing.
```

To enable support of `cgroups` in the kernel fire-up kernel configuration utility `bitbake virtual/kernel -c menuconfig` and select at least `CONFIG_CGROUPS`.