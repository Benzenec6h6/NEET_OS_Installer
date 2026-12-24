# NEET_OS Live Installer

Live installer image builder and flashing utility for [NEET_OS](https://github.com/Benzenec6h6/NEET_OS).

> **Note:** UEFI boot only (Legacy BIOS / CSM is not supported).

## Download & Verify

Pre-built images (`neet-live-image.img.zst`) are distributed via GitHub Releases (if available), or you can build one yourself with Nix (see below).

## Flashing to a USB Drive

### From a downloaded image

```sh
# Replace /dev/sdX with your target USB device!
# WARNING: All data on the target device will be erased.
zstdcat neet-live-image.img.zst | sudo dd of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

### Build & flash with Nix Flakes

```sh
# Build the image (outputs result/neet-live-image.img.zst)
nix build .#installer

# Flash directly to a USB drive
nix run .#flash -- /dev/sdX
```

## Trying in a VM (QEMU / UEFI)

Decompress the image first:

```sh
zstd -d neet-live-image.img.zst
```

Boot it with QEMU + OVMF (paths to `OVMF_CODE.fd` / `OVMF_VARS.fd` vary by distribution):

```sh
# Copy OVMF_VARS.fd to a writable file
cp /path/to/OVMF_VARS.fd ./OVMF_VARS.fd
chmod 600 ./OVMF_VARS.fd

qemu-system-x86_64 \
  -enable-kvm -cpu host -m 2048 -smp 2 \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/path/to/OVMF_CODE.fd \
  -drive if=pflash,format=raw,unit=1,file=./OVMF_VARS.fd \
  -drive file=neet-live-image.img,format=raw,if=virtio,snapshot=on \
  -nic user,model=virtio-net-pci
```

> `snapshot=on` discards writes on exit so the downloaded image stays unmodified.

## Live Environment Details

- **Auto-login:** Automatically logs in as `neet` on tty (passwordless; `root` also has no initial password).
- **Keyboard layout:** `jp106` (configured in `flake.nix`).
- **Networking:** `iwd` and `dhcpcd` are enabled.
- **SSH:** `openssh` is installed with `PermitRootLogin = yes`, but **not started at boot** (`startOnBoot = false`). Start it manually if needed.
- **Included tools:** `cryptsetup`, `gptfdisk`, `parted`, `util-linux`, `dosfstools`, `e2fsprogs`, `btrfs-progs`, `squashfs-tools`, `sbctl`, `efibootmgr`, `git`, `vim`, `curl`.
- **Root filesystem:** Read-only SquashFS (`PARTLABEL=NEET_LIVE`) combined with a `tmpfs` overlay in RAM. Changes are lost on reboot.
