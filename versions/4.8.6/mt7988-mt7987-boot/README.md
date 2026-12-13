# GL-BE14000/GL-BE10000 Bootloader

For normal operating-system firmware upgrades, see
[Install the firmware](../GL-BE10000_FIRMWARE_GUIDE.md#install-the-firmware).
This README covers building and installing the bootloader images.

This directory is a shared bootloader SDK for GL-BE10000 (MT7987) and
GL-BE14000 (MT7988). It contains U-Boot 2025.04-rc3 and the MediaTek TF-A
snapshot `atf-20250304-5ea9f9736`. Select the model by using its defconfig;
do not copy or modify the SDK to build the other model. The bootloader is
built separately from the OpenWrt firmware in the parent directory.

| Model | Build name | SoC | U-Boot defconfig | TF-A defconfig | Output directory |
| --- | --- | --- | --- | --- | --- |
| GL-BE10000 | `gl_be10000` | MT7987 | `Uboot-upstream/configs/gl_be10000_defconfig` | `atf-20250304-5ea9f9736/configs/gl_be10000_defconfig` | `atf-20250304-5ea9f9736/build/mt7987/release/` |
| GL-BE14000 | `gl_be14000` | MT7988 | `Uboot-upstream/configs/gl_be14000_defconfig` | `atf-20250304-5ea9f9736/configs/gl_be14000_defconfig` | `atf-20250304-5ea9f9736/build/mt7988/release/` |

## Build Environment

The supported build environment for this release is **Ubuntu 22.04 on an
x86-64 Linux host**. Use the Docker build below when the host runs another
Linux distribution or a newer compiler. In particular, do not work around
compiler failures by disabling warnings-as-errors in TF-A; use the documented
environment so that real build errors remain visible.

The source must be on a case-sensitive Linux filesystem. On Windows, clone the
repository inside the WSL2 Linux filesystem (for example, under `~/src`), not
under `/mnt/c`, and run Docker from WSL2. A container does not make a
case-insensitive host bind mount case-sensitive. Native Windows and macOS
builds are not supported.

The platform DRAM and eFuse objects supplied with the TF-A snapshot are
retained under the corresponding `mt7987` and `mt7988` platform directories as
build inputs.

### Recommended: Build with Docker

Docker packages the tested Ubuntu release, cross compiler, Python alias and
other host tools. The Dockerfile is included at
`versions/4.8.6/mt7988-mt7987-boot/Dockerfile`. From the repository root, run:

```sh
BOOT_DIR="$PWD/versions/4.8.6/mt7988-mt7987-boot"
BOOT_MODEL=gl_be10000 # Use gl_be14000 for GL-BE14000.
BOOT_SOC=mt7987       # Use mt7988 for GL-BE14000.

docker build \
  --file "$BOOT_DIR/Dockerfile" \
  --tag gl-mt7988-mt7987-boot:ubuntu-22.04 \
  "$BOOT_DIR"

docker run --rm \
  --user "$(id -u):$(id -g)" \
  --env HOME=/tmp \
  --env BOOT_MODEL="$BOOT_MODEL" \
  --volume "$BOOT_DIR:/work" \
  --workdir /work \
  gl-mt7988-mt7987-boot:ubuntu-22.04 \
  bash -lc '
    set -euo pipefail
    make -C Uboot-upstream "${BOOT_MODEL}_defconfig"
    make -C Uboot-upstream -j"$(nproc)"
    cp Uboot-upstream/u-boot.bin atf-20250304-5ea9f9736/u-boot.bin
    make -C atf-20250304-5ea9f9736 "${BOOT_MODEL}_defconfig"
    make -C atf-20250304-5ea9f9736 -j"$(nproc)"
  '
```

The first command downloads the Ubuntu base image and packages, so it requires
network access. The actual bootloader build uses only the checked-out source
and can be repeated with the cached image while offline. Build artifacts remain
in the source directory and are owned by the invoking host user.

After a successful build, verify the expected files:

```sh
test -s Uboot-upstream/u-boot.bin
test -s "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/fip.bin"
test -s "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/bl2.img"
sha256sum \
  "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/fip.bin" \
  "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/bl2.img"
```

### Native Ubuntu 22.04 Build

Docker is recommended but not required on a matching Ubuntu 22.04 x86-64
host. Install the same dependencies used by the container:

```sh
sudo apt update
sudo apt install --no-install-recommends \
  bc bison build-essential ca-certificates device-tree-compiler flex \
  gcc-aarch64-linux-gnu libssl-dev python3 python3-pyelftools \
  python-is-python3 swig
```

Then follow the U-Boot and TF-A commands below. `python-is-python3` is required
because the TF-A configuration tooling invokes `python`, not `python3`.

## Select the Model

Run from this directory and select exactly one model:

```sh
# GL-BE10000
BOOT_MODEL=gl_be10000
BOOT_SOC=mt7987

# GL-BE14000 (use these values instead)
# BOOT_MODEL=gl_be14000
# BOOT_SOC=mt7988
```

The same source tree and commands build both models. Only `BOOT_MODEL` and the
corresponding output directory change.

## Build U-Boot

Run from this directory:

```sh
export CROSS_COMPILE=aarch64-linux-gnu-
make -C Uboot-upstream "${BOOT_MODEL}_defconfig"
make -C Uboot-upstream -j"$(nproc)"
```

The output is `Uboot-upstream/u-boot.bin`.

## Build TF-A

Run from this directory after building U-Boot:

```sh
cp Uboot-upstream/u-boot.bin atf-20250304-5ea9f9736/u-boot.bin
make -C atf-20250304-5ea9f9736 "${BOOT_MODEL}_defconfig"
make -C atf-20250304-5ea9f9736 -j"$(nproc)"
```

The boot images are:

```text
atf-20250304-5ea9f9736/build/$BOOT_SOC/release/fip.bin
atf-20250304-5ea9f9736/build/$BOOT_SOC/release/bl2.img
```

## Image Purpose and Supported Hardware

| Build output | Contents | Installation target |
| --- | --- | --- |
| `Uboot-upstream/u-boot.bin` | Raw U-Boot payload (BL33). | Input to the TF-A build. |
| `atf-20250304-5ea9f9736/build/<soc>/release/fip.bin` | TF-A FIP containing BL31 and the U-Boot BL33 payload. | Upload to `/uboot.html`, or use the serial `mtkupgrade fip` operation. |
| `atf-20250304-5ea9f9736/build/<soc>/release/bl2.img` | First-stage boot image; initializes DRAM and loads FIP. | The separate serial `mtkupgrade bl2` operation. |

Use `mt7987` for `<soc>` when building GL-BE10000 and `mt7988` for
GL-BE14000.

### GL-BE10000 Hardware Profile

- SoC: MT7987; DDR4; SPI NAND with the TF-A `4K+256` page/OOB format.
- U-Boot configuration: `gl_be10000_defconfig`; device tree:
  `Uboot-upstream/arch/arm/dts/gl-be10000.dts`.
- TF-A configuration: `atf-20250304-5ea9f9736/configs/gl_be10000_defconfig`.
- The boot partitions are `bl2` (offset `0x0`, size `0x100000`),
  `u-boot-env` (offset `0x100000`, size `0x80000`), and `fip` (offset
  `0x580000`, size `0x300000`). Preserve the intervening `factory` partition.

### GL-BE14000 Hardware Profile

- SoC: MT7988; eMMC; TF-A uses the DDR combination configuration,
  automatic DRAM size detection, DDR3 2133 / DDR4 2666 settings.
- U-Boot configuration: `gl_be14000_defconfig`; device tree:
  `Uboot-upstream/arch/arm/dts/gl-be14000-emmc.dts`.
- TF-A configuration: `atf-20250304-5ea9f9736/configs/gl_be14000_defconfig`.
- The upgrade implementation uses eMMC device 0. FIP is written to the GPT
  partition named `fip` in the user area. BL2 is written at offset 0 of
  eMMC hardware partition 1 (Linux `mmcblk0boot0`), with a 1 MiB limit;
  the command also configures the eMMC boot options.
- The U-Boot environment uses eMMC user-area offset `0x400000`, size
  `0x80000`. Preserve the existing GPT and factory/device-specific data.
  Do not assume that FIP has a fixed Linux partition number.

This source release identifies hardware through the board configurations and
device tree; it does not enumerate PCB revision numbers. Check the model and
PCB revision printed on the device/board and match its storage and DRAM to this
profile before installing. A different flash geometry, boot layout, DRAM type,
or secure-boot configuration requires a matching build. The source does not
establish compatibility with every PCB revision or with secure-boot-fused units.
Do not use GL-BE10000 images on GL-BE14000 or vice versa.

Boot images are not sysupgrade images. OpenWrt `sysupgrade` and the normal
GL.iNet firmware upgrade page install the operating-system firmware; they do
not install these boot images. The U-Boot recovery server is a separate program
running before Linux. Its **U-BOOT UPDATE** page is the installation interface
described below.

## Install FIP Using the U-Boot Web Interface

This method updates FIP, including U-Boot and BL31. It preserves the installed
BL2. Use the serial procedure below when BL2 must also be replaced.

### Prepare the Image and PC

1. Build U-Boot and TF-A using the instructions above. Use the `fip.bin`
   produced for this model and this hardware profile.
2. Record the checksums on the build PC:

   ```sh
   sha256sum "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/fip.bin"
   md5sum "atf-20250304-5ea9f9736/build/$BOOT_SOC/release/fip.bin"
   ```

   SHA256 identifies the image in the installation record. MD5 is used only
   to compare with the uploaded-file checksum displayed by the Web page.
3. Prepare a PC with an Ethernet port, Ethernet cable, and Chrome or Edge.
   Connect it directly to a router LAN port. Configure the PC Ethernet adapter
   with static IPv4 address `192.168.1.2` and subnet mask
   `255.255.255.0`; no gateway or DNS is needed on this direct link.
   Disable other connections that route `192.168.1.0/24`.
4. Keep a known-good boot image for this exact device and stable power available.
   A failed bootloader write can prevent both normal boot and Web recovery.

### Enter Recovery and Install

1. Power off the router. Hold the **Reset** button, apply power, and continue
   holding Reset during startup until the router enters U-Boot recovery mode;
   then release it. Follow the device's recovery indication. A Reset press
   after Linux starts invokes a different operation.
2. Open `http://192.168.1.1/uboot.html`. Confirm that the page says
   **U-BOOT UPDATE**, rather than the ordinary firmware update page.
3. Select the model's TF-A **`fip.bin`**. Do not select the raw
   `Uboot-upstream/u-boot.bin`, `bl2.img`, a sysupgrade image, or a
   whole-flash image. Renaming a file to `.bin` does not change its format.
4. Click **Upload**. Compare the displayed file size and MD5 with your local
   file and wait for the upload to finish. The page checks the FIP structure
   and embedded U-Boot compatible strings for these builds, but this does not
   establish compatibility with every PCB revision or secure-boot configuration.
5. Click **Update** after the page confirms the upload. Wait for successful
   completion and the router's automatic restart. Keep power connected
   throughout the write; do not restart or submit another update while flashing.
6. Restore the PC's normal network settings when finished.

The Web implementation checks the FIP header and, for these builds, runs the
same FIP/U-Boot compatibility check as the serial upgrader. It writes the
`fip` target through the model's storage writer, which reads back the written
data for verification. The `/uboot.html` operation does **not** write BL2.
This is why the file to upload here is the complete `fip.bin`, despite the
page being named "U-Boot update".

## Install Through the Serial Console and TFTP

Use this method for BL2 or FIP installation through the console.

### Tools and Connection

Place the model's `fip.bin` and `bl2.img` in the PC's TFTP root
(`192.168.1.2/24`, using the filenames in the table below), then connect the
serial console at **115200 baud, 8N1, no flow control**, interrupt autoboot,
and run the corresponding `mtkupgrade` command at the U-Boot prompt.

### Check the Existing Bootloader and Storage

At the U-Boot prompt, run the common checks:

```text
version
help mtkupgrade
printenv ipaddr serverip
```

For GL-BE10000, inspect the SPI NAND partitions:

```text
mtd list
```

Confirm that the named `bl2` and `fip` partitions match the GL-BE10000 NAND
layout above.

For GL-BE14000, inspect eMMC:

```text
mmc dev 0 0
mmc info
mmc part
```

Confirm eMMC device 0 and a GPT partition named `fip`.
The commands below require an existing working bootloader with the MediaTek
`mtkupgrade` command and the stated storage layout. They are not a BootROM
recovery procedure for a device whose bootloader no longer runs.

### Choose the Operation

Run **one** of the following interactive commands at the U-Boot prompt:

| Model | Operation | Command | TFTP filename to enter |
| --- | --- | --- | --- |
| GL-BE10000 | Install the complete FIP (BL31 and U-Boot). | `mtkupgrade fip` | `fip-be10000.bin` |
| GL-BE10000 | Install BL2. | `mtkupgrade bl2` | `bl2-be10000.img` |
| GL-BE14000 | Install the complete FIP (BL31 and U-Boot). | `mtkupgrade fip` | `fip-be14000.bin` |
| GL-BE14000 | Install BL2. | `mtkupgrade bl2` | `bl2-be14000.img` |

Select **TFTP client** from the load-method menu. Enter U-Boot address
`192.168.1.1`, server address `192.168.1.2`, mask `255.255.255.0`
if requested, and the filename in the table. For a complete boot-chain
installation, install the matching FIP first, then BL2 from the same TF-A build,
checking success after each operation before rebooting.

The console FIP path may erase the stored U-Boot environment through its
post-upgrade action. Record custom environment values before upgrading; after
reboot, check the defaults and restore only values appropriate for this board.

Wait for `ATF FIP upgrade completed!` or `ATF BL2 upgrade completed!`,
as applicable, and ensure no image
validation, erase, write, or readback-verification error precedes it.
Then run:

```text
reset
```

Preserve the factory/calibration data, operating-system partitions, partition
table and boot environment unless the selected operation explicitly resets it.
A partition-table or whole-device image write is not required for these steps.
BL2 replacement is sensitive to DRAM and storage compatibility; do not proceed
after any validation or write failure.


## Source References

- `Uboot-upstream/configs/gl_be10000_defconfig`,
  `Uboot-upstream/configs/gl_be14000_defconfig` and the board device trees above.
- `Uboot-upstream/failsafe/failsafe.c` and
  `Uboot-upstream/failsafe/fsdata/uboot.html`: Web upload format and write target.
- `Uboot-upstream/board/mediatek/common/bootmenu_mtd.c`,
  `bootmenu_mtd_common.c`, `bootmenu_mmc.c` and `bootmenu_mmc_common.c`:
  model-specific upgrade targets and storage writes.
- `Uboot-upstream/board/mediatek/common/cmd_mtkupgrade.c` and
  `load_data.c`: interactive upgrade and TFTP prompts.

Copyright and license notices are preserved in the supplied source files,
`Uboot-upstream/Licenses/`, and `atf-20250304-5ea9f9736/license.rst`.
