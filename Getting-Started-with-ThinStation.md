## Choosing a build environment

Choose a build environment for [ThinStation](https://thinstation.org/).

- [[DevStation|DevStation-Setup]] is a preconfigured system installed from the 7.4.1 ISO.
- A Fedora Linux host can build ThinStation directly.
- On Windows, use Fedora Linux 44 under WSL 2.

## Setting up Fedora on WSL 2

From an administrator PowerShell window, install the [official Fedora WSL image](https://fedoraproject.org/misc/).

```powershell
wsl --install -d FedoraLinux-44
```

Restart Windows if prompted. If Fedora does not open automatically, launch it with `wsl -d FedoraLinux-44`. Complete Fedora’s first-run account setup, then run the clone commands below from your Linux home directory.

## Cloning the ThinStation Git repository

From a Fedora shell, install Git and clone the current stable branch.

```bash
sudo dnf install git
git clone --depth 1 --branch 7.4-Stable https://github.com/Thinstation/thinstation-ng.git
```

## Building a boot image
Enter the [chroot](https://en.wikipedia.org/wiki/Chroot) building environment as _root_ :
```
cd thinstation-ng
sudo ./setup-chroot
```
You'll always launch this before creating a new build or iso.
 
The first run may take a few minutes. See the [README](https://github.com/Thinstation/thinstation-ng/blob/7.4-Stable/README.md#getting-started) for the build steps.

Let’s move on with building your first ThinStation boot image (always as _root_ in chroot environment):
```
cd /build
./build --savedir
```
This will again take some time (up to a few minutes, depending on your system). Afterwards in the subdirectory `boot-images/grub`, you will find an ISO, and also the contents of the ISO for copying to removable media. You could now go and [[boot|Deployment]] either of these, but they probably will be of no real use to you, as the default config is very generic. Most people getting into ThinStation usually need a very specific result, so we need to edit the configs to make something tailored to your environment.

## What’s next?
After having seen how to build ThinStation boot images, it is time for you to adapt the configuration to your requirements. This involves
* deciding how to **[[deploy|Deployment]]** ThinStation (how to boot up your thin clients),
* analyzing the **target hardware** (where your boot image is intended to be run on),
* choosing the **applications** (or protocols) to be used by the end user and
* for each application defining the **parameters** (details on how it should operate). See [[here|Configuration]] for further instructions.

From time to time you will want to [[update your repository|Updating-your-repository]].
