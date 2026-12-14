Welcome to the ThinStation wiki! 

Visit the [ThinStation homepage](https://www.thinstation.org/) for an overview. Find the Installer ISO and source release on [Downloads](https://www.thinstation.org/downloads/), or follow the [appliance walkthrough](https://www.thinstation.org/appliance/) to package an application as a bootable image.

See [[Getting Started with ThinStation|Getting-Started-with-ThinStation]] for build instructions.

Visit [Support](https://www.thinstation.org/support/) to contribute a fix, report a bug, or [make an optional donation](https://www.thinstation.org/support/#donate). For [custom work](https://www.thinstation.org/support/#custom-work), ThinStation maintainer Donald A. Cupp Jr. can help turn your application stack into a bootable appliance, from immutable image design and persistent storage to packaging and deployment.

The outline on the right side is just a selection of topics. For all wiki pages click on “Pages”.

ThinStation is a basic and small, yet very powerful, Open Source [thin client](http://en.wikipedia.org/wiki/Thin_client) operating system supporting all major connectivity protocols: [Citrix](http://citrix.com/) ICA, [Redhat](http://www.spice-space.org/) Spice, [NoMachine](http://nomachine.com/) NX, [2X](http://2x.com/) ThinClient, [Microsoft](http://microsoft.com/) Windows terminal services (RDP, via RDesktop/FreeRDP), [VMWare](http://www.vmware.com/products/horizon-view) Horizon View, [Cendio](http://cendio.com/) ThinLinc, [Tarantella](http://en.wikipedia.org/wiki/Tarantella,_Inc), [X](http://xorg.freedesktop.org/wiki/), [telnet](http://en.wikipedia.org/wiki/Telnet), [tn5250](http://en.wikipedia.org/wiki/Tn5250), [VMS](http://en.wikipedia.org/wiki/OpenVMS) terminal and [SSH](http://en.wikipedia.org/wiki/Secure_Shell) (No special configuration of the application servers is needed to use ThinStation).

ThinStation is mainly intended for schoolroom, office, company or department use, but can be used at home (eg. for a silent PC in the bedroom that 'runs' XP on your workstation in the back room).

While ThinStation is based on Linux, users may actually never see Linux at all. If you decide to connect directly to a Microsoft Windows, Citrix or Unix server, the user will feel that they are running directly on the server. But, you can also have a local Desktop interface (with a local Browser & other tools).

ThinStation supports a Microsoft Windows-only environment and REQUIRES NO UNIX/Linux KNOWLEDGE.

ThinStation runs on ordinary PC hardware (64 bit i686 class). You may either reuse older computers or save a lot of time on workstation administration. Or both! An old Core2Duo with 2GB of RAM or better can be a perfectly useful workstation. And you don't need a hard disk - you can boot off the network and even have a silent workstation. Workstation devices (floppy/HD/CD/USB) and printers (LPT/USB) are supported.

ThinStation 7.4 uses GRUB for local boot from optical discs, USB drives, and internal storage. DevStation uses iPXE by default for diskless network boot on BIOS and x86-64 UEFI, including with Secure Boot enabled. See [[Deployment]] for setup instructions. Prebuilt images and a Live CD are available. The thin client configuration can be local or centralized to simplify management.