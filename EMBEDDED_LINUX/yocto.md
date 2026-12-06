---
layout: default
title: Yocto Project
---

# Yocto Project

- [General Notes](#general-notes)
- [Tutorial](#tutorial)
- [Basic bitbake commands](#basic-bitbake-commands)
- [Image Installation Features](#image-installation-features)
- [Package Management](#package-management)
- [External Source Recipe (CMake example)](#external-source-recipe)
- [SDK Building](#sdk-building)
- [Tests](#tests)
- [Miscellaneous Notes](#miscellaneous-notes)

---

## General Notes

[The Yocto Project](https://www.yoctoproject.org/)

- At the start, source the build environment: `source oe-init-build-env <build-dir>`.
- 2 important commands:
  - `bitbake-layers create-layer ../meta-toto`
  - `bitbake-layers add-layer ../meta-toto`
- 2 main images:
  - `bitbake core-image-minimal` (the strict minimum to boot)
  - `bitbake core-image-base` (minimal + peripherals)

## Tutorial

### Yocto Project #1: Base Image

- Look up the desired Yocto version.
- `git clone` into a directory and install the required tools.
- `cd poky`
- `source oe-init-build-env`
- `build/conf/bblayers.conf` contains the meta-layers to build into the kernel.
- In `local.conf`, define the target (`qemux86` for the emulator).
- `bitbake core-image-base` (build).
- Image available in `tmp/deploy/qemux86-64` (emulator).
- From `build`, run:
  - `runqemu qemux86-64`

### Yocto Project #2: Base Image with BSP for the iMX233 Eval Board

- `-b kirkstone` — lets you specify the poky distro when cloning a BSP meta-layer.
- `source oe-init-build-env`
- Add the BSP meta-layers to `bblayers.conf` in `build/conf`.
- Choose the machine in `local.conf` under `build/conf` (check the manufacturer's
  meta-layer for the SoC, or the 3rd-party meta-layer for the eval board!).
- Add `ACCEPT_FSL_EULA = "1"` to `local.conf`.
- `bitbake core-image-base`
- Look in `build/tmp/deploy/image...` for the generated files:
  - `xxx.dtb` (device tree blob)
  - `uboot.sb` (U-Boot)
  - `uImage` (kernel image)
- Extract `xxx.rootfs.wic.gz`, then `dd` it.
- On Windows, flash directly from the `wic.gz` with Balena Etcher.
- Burn the SD card (Balena Etcher with the extracted `wic`, or always with `dd` on
  the `wic`).
- `uImage` and the device tree go in the boot partition, the rootfs in root,
  U-Boot in partition 1.

### Yocto Project #3: Linux Boot Process

- N/A

### Yocto Project #4: Linux Driver

- Launch VS Code with the C/C++ extension.
- Create a simple template with a kernel-object Makefile.
- `make`
- `lsmod`
- `sudo insmod kernel_driver.ko`
- Check `dmesg | tail`
- `sudo rmmod` to remove the module.
- Copy a `recipes-kernel` template from `meta-skeleton` into the 3rd-party
  meta-layer.
- `LICENSE = "CLOSED"` in the `*.bb`.
- Add `SRC_URI` = Makefile + C file, and `RPROVIDES` = kernel object name without
  the `.ko`.
- Keep the Makefile proposed by the skeleton.
- Source the build env, then `bitbake test_recipe`.
- Add `IMAGE_INSTALL_append += "test_recipe"` and
  `KERNEL_MODULE_AUTOLOAD += "test_driver"` to `local.conf`.
- `bitbake core-image-base`
- Command to add the recipe meta-layer to `bblayers.conf` automatically:
  - `bitbake-layers create-layer ../meta-quad`
  - `bitbake-layers add-layer ../meta-quad` (updates `bblayers.conf`)
- Flash the SD card and test.

### Yocto Project #5: GUI Linux Image using Arago

- N/A

### Yocto Project #6: Embedded Linux Application with Yocto Project and Qt

Embedded Linux application with Yocto Project and Qt for a user application:

- Ubuntu machine.
- Create the workspace directory.
- Write a hello-world for the sake of it.
- Test the app standalone:

  ```bash
  gcc xxx.c -o xxx
  ./xxx
  ```

- `git clone` the Yocto Project.
- Create a meta-layer:

  ```bash
  ./oe-init-build-env
  bitbake-layers create-layer ../meta-quad
  bitbake-layers add-layer ../meta-quad
  cd conf
  ```

- Check `bblayers.conf`.
- `cd meta-quad`
- `mkdir recipes-quad`
- Write the app's `*.bb` (`LICENSE = "CLOSED"`).
- Copy the C program into the recipe.
- Add `SRC_URI` in the `*.bb`, and also `S = "${WORKDIR}"`.
- Add `do_compile` and `do_install`:

  ```bash
  do_compile{
      ${CC} myCapp.c -o myCapp
  }
  do_install{
      install -d ${D}${bindir}
      install -m 0775 myCapp ${D}${bindir}/
  }
  bitbake myCapp
  ```

- Add the recipe to the kernel image:
  - `IMAGE_INSTALL_append += "myCapp"` in the `local.conf` file.
- Build the image:
  - `bitbake tisdk-base-image`
  - Delete `build/tmp` if there are errors.

  ```bash
  unxz ./xxx.rootfs.wic.xz
  sudo dd if=./xxx.wic of=/dev/sdb bs=1M \
     iflag=fullblock oflag=direct conv=fsync status=progress
  ```

- Check the application in the `bin` directory on the SD card.
- Put it on the target, test.

- `touch myQT.cpp` then `touch myQT.pro`
- In the `.pro` file:
  - `TEMPLATE = app`
  - `TARGET = myQT`
  - `INCLUDEPATH += .`
  - `QT += gui widgets`
  - `DEFINES += QT_DEPRECATED_WARNINGS`
  - `SOURCE += myQT.cpp`
- `qmake` then `make`.
- Run it on the host machine to test.
- `meta-quad/recipes-software`, then add the source and project file.
- Add `DEPENDS += " qtbase wayland "` to the `*.bb`.
- Add `inherit qmake` to the `*.bb`.
- `FILES_${PN} += "${bindir}/myQT"`
- `bitbake tisdk-base-image`
- Flash and test.

## Basic bitbake commands

Some usefull build commands exposed by bitbake commandline:

- Build a full image
```
bitbake core-image-minimal
```
- Build a toto app recipe (e.g in meta-toto)
```
bitbake toto
```
- Build a toto recipe only for one step (-c option)
```
bitbake -c cleanstate toto  # clean artefacts + cache
bitbake -c cleanall toto    # clean artefacts + cache + downloaded sources
```
- -D option to add debug info
- -s option to list buildable recipes
- -g option to create graphviz graphs
- Kernel configure
```
bitbake -c kernel_configme virtual/kernel  # Touch the .config file
bitbake -c menuconfig virtual/kernel       # Open the TUI kernel config
```
- Kernel building and deploy
```
bitbake -c compile virtual/kernel
bitbake -c deploy virtual/kernel  # Image available in tmp/deploy/images
```
- Build SDK
```
bitbake meta-toolchain
```
- Run the testimage on core-image-base
```
bitbake -c testimage core-image-base
```

## Image Installation Features

- To add a recipe (e.g from a meta-toto/ layer) in the image rootfs, need to add this in the .bb file: `IMAGE_INSTALL_append = " toto"`
- We can also pimp the image rootfs with some features, either in local.conf (`EXTRA_IMAGE_FEATURES += "<...>"`) or in toto-image.bb (`IMAGE_FEATURES += "<...>"`)
- List of some usefull image features [here](https://docs.yoctoproject.org/4.1.2/ref-manual/features.html#image-features)
- Fragments can be added (configuration for build e.g `sstate-mirror-cdn`), to see the list hit `bitbake-config-build list-fragments`

## Package Management

- Most used packages are RPM (dnf install / dnf update), and for a more optimized packages, use IPK instead (opkg command).
- Artefacts sits at tmp/deploy/rpm.
- Steps before use the package toto:
    - Build toto (appears in deploy folder)
    - Run `bitbake package-index` to build metadata
    - In local.conf : `EXTRA_IMAGE_FEATURES += "package-management ssh-server-dropbear"`
    - Point the target at your HTTP server: DNF needs a .repo file in /etc/yum.repos.d/ pointing to your host's IP and port (e.g., [http://192.168.1.50:8000/](http://192.168.1.50:8000/)...)
    - From tmp/deploy/rpm (or a published copy), start a server such as python3 -m http.server 8000
    - Verification: Open http://<host-ip>:8000/ from another machine or curl -I http://<host-ip>:8000/ from the target and get HTTP 200
    - `dnf install toto` from the target

## External Source Recipe (CMake example)

- The first way to integrate a recipe is to integrate the sources locally (see in example tutorial), somewhere in files/ subdirectory, but the most portable and professional way to add sources to a recipe is to add external sources from either a git repository or a tarball.
- External projects based on Make, Autotools or CMake can be linked to the recipe.
- CMake example:
    - Specify SRC_URI in the .bb file (URL to the tarball or Git repo of the CMake project),
    - `inherit cmake` to be added to use cmake the parent class,
    - Add SRC_URI[md5sum] also.


## SDK Building

- Purpose is to build the toolchain that could be used to develop applications outside Yocto environment, e.g on other host machine
- Bitbake commands:
```
bitbake meta-toolcahin  # basic one, build the SDK, available in tmp/deploy/sdk
bitbake -c populate_sdk <distro-recipe-name>  # More advanced command to append the lib described in the recipe
```
- SDK can be installed with a shell script at this loation : /opt/poky/<yocto-version>
- To use and develop with it, source the env script and then compile app with $CC var :
```
$CC toto.c -o toto
```

## Tests

1. Unit Test (ptest)
    - Create a .bb recipe in the meta-layer to hold a test script (bash, python) to inject test vector value to the unit we want to test. Specify inheritance to ptest class in the .bb file.
    - To add in the local.conf
    ```
    IMAGE_INSTALL_append = " app_to_test"
    DISTRO_FEATURES_append = " ptest ptest-pkgs"
    EXTRA_IMAGE_FEATURES += "ptest-pkgs"
    ```
    - To run the test (e.g via SSH)
    ```
    ssh root@<IPAddressTarget> ptest-runner app_to_test
    ```
2. Test image (testimage)
    - inherits to testimage in the .bb file
    - Some python tests available under meta/lib/oeqa

## Miscellaneous Notes

- Kernel overlay (module, driver) goes in `recipes-kernel`.
- Image overlay goes in `meta/recipes-core`.
- App goes in `recipes-apps`.
- QEMU BSP goes in `meta-yocto-bsp`.
- Raspberry Pi BSP goes in `meta-raspberrypi`.

### Best practice for custom layers

- recipes-core/ for config files overlays, scripts etc...
- recipes-bsp/ for peripheral activation e.g
- recipes-kernel/ for adding autoloaded module in the kernel
- recipes-core/images to specialize an image which inherits from e.g core-image-base or core-image-minimal

### Overlay loading

Load an overlay in `local.conf`:

```bash
RPI_EXTRA_CONFIG:append = "\nenable_uart=1\ndtoverlay=disable-bt\ndtoverlay=dht11,gpiopin=4\n"
RPI_KERNEL_DEVICETREE_OVERLAYS:append = " overlays/dht11.dtbo"
```

### Project tree

Typical layer tree:

```bash
meta-mystation/
├── conf/
│   └── layer.conf                 # priority, recipe patterns
├── recipes-apps/
│   └── sensord/
│       ├── sensord_1.0.bb
│       └── files/
│           ├── sensord.c
│           └── sensord.service     # (bonus systemd)
├── recipes-kernel/
│   └── linux/
│       ├── linux-raspberrypi_%.bbappend
│       └── files/
│           └── dht11.cfg           # kernel config fragment
└── recipes-core/
    └── images/
        └── mystation-image.bb      # final image
```

[Back to Embedded Linux](./)
