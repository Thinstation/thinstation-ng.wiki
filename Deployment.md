## Introduction

ThinStation 7.4 uses [GRUB][] for local media and [iPXE][] by default for DevStation network boot.

1. [[CD/DVD|Deployment#booting-from-cd]] with [GRUB][].
2. [[Removable media or internal storage|Deployment#booting-from-removable-media-or-internal-storage]] with [GRUB][].
3. [[Network boot with iPXE|Deployment#booting-from-network-via-pxe]] on BIOS and x86-64 UEFI, including Secure Boot.

[iPXE]: https://ipxe.org/

A comparison:

Medium  | CD/DVD | removable media | internal storage devices | network 
:-------|:---------|:--------------------------|:-----------------|:----
**Initial setup effort** | very low | low | medium | (very) high 
**effort of boot image update** | medium | medium | high (low [[Using-the-hdupdate-package]]) | low 
**massive parallel booting** | no problem | no problem | no problem | network bottleneck 

No matter which way you deploy ThinStation you can always [[fetch configuration files|Configuration#boot-time-configuration]] through the network.

## Booting from CD
A very easy way to boot ThinStation is from CD or DVD.

### Pros and Cons
**Pro:** little setup required; reliable boot process

**Con:** tedious process of (erasing and) writing an optical medium; does not scale (work well) for lots of thin clients (lots of CDs have to be written)

### How to
Fetch the  [ISO](https://en.wikipedia.org/wiki/ISO_9660) image file `thinstation-efi.iso` from the subdirectory `build/boot-images/grub` of you build environment and write it onto a CD or a DVD using any available CD/DVD writing application. Now put this CD/DVD into the thin client optical drive and boot from it.


## Booting from removable media or internal storage
If you plan to boot from either removable media or internal storage devices you will probably be using the same bootloader: [GRUB][].

[GRUB]: http://www.gnu.org/software/grub/

### Pros and Cons
**Pro:** little setup required (only BIOS/UEFI); reliable boot process; scales (works) well for lots of thin clients if you have a stable boot image in place

**Con:** tediuous process of writing the boot image to the drive (USB stick, Compact Flash card, SD card, hard disk) – To avoid this [[use hdupdate|Using-the-hdupdate-package]].

### How to
1. Is your drive *physically* attached to your development system?
  - **Yes**: From inside the chroot environment identify the drive that you want to be bootable.
    `fdisk -l |grep -e "Disk /"`
    will list all block devices attached to the system (e.g. `/dev/sdb`). 
    Then run 
    
    `mkmbrdrv -o /build/boot-images/grub/efi-source -p d:0:boot <drive ex. /dev/sdb>`\
    or\
    `flash <device ex. sdb>`
  - **No**: Maybe use this [[ CD to USB|Making-bootable-media-on-Windows]]
   
2. Put your drive (back) in the thin client and boot from it.

When doing a remote install, consider the local-install package or the installer package for an interactive deployment.

## Booting from network via PXE

DevStation 7.4.1 uses [iPXE][] for network boot. The firmware starts the iPXE loader, and iPXE fetches the ThinStation kernel and initrd over HTTP. DevStation's DNS/DHCP/Router utility configures the defaults below.

### DHCP with a separate server

Set the PXE next server (`siaddr`) to the IP address of the boot server. Set the boot filename for each client architecture.

| Client | Boot filename |
| --- | --- |
| BIOS | `boot/ipxe/undionly.kpxe` |
| x86-64 UEFI, with Secure Boot on or off | `boot/ipxe/snponly-shim.efi` |

Send the same filename in the BOOTP `file` field and DHCP option 67. In dnsmasq, `dhcp-boot` supplies the BOOTP filename, and `dhcp-option-force=67,...` sends option 67. Use the same architecture tags for both rules. PXE DHCP requests do not identify whether Secure Boot is enabled, so use the signed shim for both UEFI modes.

For clients explicitly using UEFI HTTP Boot, advertise the full HTTP URL to the same architecture-appropriate loader. If you hand out a boot filename to clients already running iPXE, match the `iPXE` DHCP user class and give those clients the URL `http://<boot-server>/boot/ipxe/autoexec.ipxe` so they receive the script instead of another copy of the loader.

## Booting from network via iPXE

1. Build ThinStation on `7.4-Stable`.
2. Serve the generated `build/boot-images/grub/efi-source` tree over TFTP and HTTP. From inside the build chroot, the same tree is at `/build/boot-images/grub/efi-source`. This shared build output directory contains the iPXE files under `boot/ipxe/`.
3. Keep the files in their generated locations. In particular, `boot/ipxe/autoexec.ipxe` belongs beside the loaders under `boot/ipxe/`.
4. Boot a client from the network. The shipped script fetches `/boot/vmlinuz` and `/boot/initrd` over HTTP. On UEFI it can use the Fedora shim at `/EFI/BOOT/BOOTX64.EFI` to verify and boot the Fedora kernel under Secure Boot.

If you use a separate iPXE menu, chain to the generated `boot/ipxe/autoexec.ipxe` on the ThinStation boot server. If you serve the fastboot payload from a different location, set `FASTBOOT_URL` in `thinstation.conf.buildtime` to the directory that serves `lib.squash`.
