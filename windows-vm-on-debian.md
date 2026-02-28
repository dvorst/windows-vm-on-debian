# Install virt-manager with GPU passthrough on Debian Forky
- [Install virt-manager with GPU passthrough on Debian Forky](#install-virt-manager-with-gpu-passthrough-on-debian-forky)
  - [Install Virt-manager](#install-virt-manager)
  - [Setup GPU passthrough](#setup-gpu-passthrough)
  - [Install Looking glass](#install-looking-glass)
    - [Windows VM](#windows-vm)
    - [Debian](#debian)

## Install Virt-manager
Debian docs:
https://www.debian.org/doc/manuals/debian-handbook/sect.virtualization.en.html
https://wiki.debian.org/KVM

**virt-manager**: Can create and manage virtual machines, it uses QEMU & KVM.

**KVM**: Kernel-based Virtual Machine
Kernel module that provides most of the infrastructure that can be used by a virtualizer, but it is not a virtualizer by itself

**QEMU**: Quick Emulator
Can emulate different computer architectures and run guest operating systems on a host machine.
With KVM, it can emulate hardware at near-native speeds.

1.  **Install virt-manager**
    NOTE: Debian doc mentions to install `libvirt-clients libvirt-daemon-system virtinst` but those are already listed as a dependency of virt-manager and thus do not have to be manually installed (virtinst is replaced by virt-install).
    ```bash
    sudo apt install -y virt-manager
    ``` 
    ```bash
    Installing:
      virt-manager

    Installing dependencies:
      gir1.2-ayatanaappindicator3-0.1  libopeniscsiusr                  libvirt-daemon-driver-nodedev          libvirt0
      gir1.2-gtk-vnc-2.0               libosinfo-1.0-0                  libvirt-daemon-driver-nwfilter         mdevctl
      gir1.2-gtksource-4               libosinfo-l10n                   libvirt-daemon-driver-qemu             netcat-openbsd
      gir1.2-libosinfo-1.0             libphodav-3.0-0                  libvirt-daemon-driver-secret           open-iscsi
      gir1.2-libvirt-glib-1.0          libphodav-3.0-common             libvirt-daemon-driver-storage          osinfo-db
      gir1.2-spiceclientglib-2.0       libspice-client-glib-2.0-8       libvirt-daemon-driver-storage-disk     passt
      gir1.2-spiceclientgtk-3.0        libspice-client-gtk-3.0-5        libvirt-daemon-driver-storage-iscsi    python3-libvirt
      iptables                         libtpms0                         libvirt-daemon-driver-storage-logical  python3-libxml2
      libburn4t64                      libusbredirhost1t64              libvirt-daemon-driver-storage-mpath    spice-client-glib-usb-acl-helper
      libgtk-vnc-2.0-0                 libvirt-clients                  libvirt-daemon-driver-storage-scsi     swtpm
      libgvnc-1.0-0                    libvirt-common                   libvirt-daemon-lock                    swtpm-libs
      libip6tc2                        libvirt-daemon                   libvirt-daemon-log                     swtpm-tools
      libisns0t64                      libvirt-daemon-common            libvirt-daemon-plugin-lockd            systemd-container
      libisoburn1t64                   libvirt-daemon-config-network    libvirt-daemon-system                  virt-install
      libisofs6t64                     libvirt-daemon-config-nwfilter   libvirt-glib-1.0-0                     xorriso
      libjte2                          libvirt-daemon-driver-interface  libvirt-glib-1.0-data
      libnss-mymachines                libvirt-daemon-driver-network    libvirt-l10n

    Suggested packages:
      firewalld                  libvirt-daemon-driver-storage-gluster       libvirt-daemon-driver-vbox  numad        python3-guestfs
      libvirt-clients-qemu       libvirt-daemon-driver-storage-iscsi-direct  libvirt-daemon-driver-xen   nfs-common   xorriso-tcltk
      libvirt-login-shell        libvirt-daemon-driver-storage-rbd           auditd                      trousers     jigit
      libvirt-daemon-driver-lxc  libvirt-daemon-driver-storage-zfs           systemtap                   virt-viewer  cdck
    ```

2.  **add user to libvirt group**
    ```bash
    sudo usermod -aG libvirt $USER
    ```

3.  **Set up Windows VM**

4.  **Install driver to share data with vm**
    Install the driver:
    ```bash
    sudo apt install virtiofsd
    ```
    Then download the [ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.285-1/), mount it to the Windows VM and run the installer.


## Setup GPU passthrough
You need 2 GPUs on your system for this, one for Debian to use, the other to be passed through to the VM.
https://github.com/HarbourHeading/KVM-GPU-Passthrough

**IOMMU** (Input–Output Memory Management Unit): isolates and maps device memory access, enabling secure PCI passthrough to VMS.

**VFIO** (Virtual Function I/O): lets you pass physical hardware (like a GPU) directly from host to VM.

1.  **Get IDs of GPU** (and its audio device)
    ```bash
    lspci -nn
    ```
    ``` bash
    IOMMU Group 12 03:00.0 VGA compatible controller [0300]: NVIDIA Corporation GM206 [GeForce GTX 960] [10de:1401] (rev a1)
    IOMMU Group 12 03:00.1 Audio device [0403]: NVIDIA Corporation GM206 High Definition Audio Controller [10de:0fba] (rev a1)
    ```
    Here the ids are `10de:1401` and `10de:0fba`
  
2.  **Setup IOMMU**
    Enable Intel IOMMU support; IOMMU passthrough (pt); and bind the device automatically to vfio at boot, run:
    ```bash
    sudo nano /etc/default/grub
    ```
    And add the following to `GRUB_CMDLINE_LINUX_DEFAULT`, replace the device ids with yours
    ```bash
    intel_iommu=on iommu=pt vfio-pci.ids=10de:1401,10de:0fba
    ```

3.  **Enable vfio module**
    First see which modules exist:
    ```bash
    find /lib/modules/$(uname -r)/ -type f -name '*.ko*' | grep -i vfio
    ```
    The output should be something like this:
    ```bash
    /lib/modules/6.17.13+deb14-amd64/kernel/drivers/vfio/mdev/mdev.ko.xz
    /lib/modules/6.17.13+deb14-amd64/kernel/drivers/vfio/pci/vfio-pci-core.ko.xz
    /lib/modules/6.17.13+deb14-amd64/kernel/drivers/vfio/pci/vfio-pci.ko.xz
    /lib/modules/6.17.13+deb14-amd64/kernel/drivers/vfio/vfio.ko.xz
    /lib/modules/6.17.13+deb14-amd64/kernel/drivers/vfio/vfio_iommu_type1.ko.xz
    ```

    create vfio config and add modules to start these at boot
    ```bash
    sudo nano /etc/modules-load.d/vfio.conf
    ```
    Add the vfio modules based on the previous output
    ```bash
    vfio
    vfio_pci
    vfio_iommu_type1
    ```
    
4.  **Isolate gpu**
    ```bash
    sudo nano /etc/modprobe.d/vfio.conf
    ```
    add this, replace the ids
    ```bash
    options vfio-pci ids=10de:1401,10de:0fba
    ```

5.  **Update grub and ramfs, then reboot**
    ```bash
    sudo update-grub
    sudo update-initramfs -u
    sudo reboot
    ```

6.  **Verify Intel IOMMU support**
    run:
    ```bash
    sudo journalctl -k | grep -i iommu
    ```
    It should contain a line with `DMAR: IOMMU enabled`

7.  **Verify device is using vfio driver**
    run:
    ```bash
    lspci -k
    ```
    The previously found device IDs should have `Kernel driver in use: vfio-pci`

## Install Looking glass
Allows to view the screen when gpu passthrough is set up
https://github.com/gnif/LookingGlass

NOTE: Normally the VM is called `guest` and the OS that runs it (Debian in this case) is the `host`. The looking glass documentation confusingly uses `host` instead of `guest` to refer to the Windows VM.

### Windows VM
1.  Download the [Windows Host Binary](https://looking-glass.io/downloads)
2.  Copy (drag & drop) the zip/exe to windows VM
3.  Install it

### Debian

1.  Download https://looking-glass.io/downloads > Source
    NOTE: Don't download the git repo, as it is missing stuff

2.  unpack it

3.  Check if pulseaudio or pipewire is used on your system, run:
    ```bash
    pactl info
    ```
    Pipewire if output is: `Server Name: PulseAudio (on PipeWire 1.x.x)`
    PulseAudio if: `Server Name: pulseaudio`
    
    *Assuming pipewire is installed*
    

4.  Check if wayland or x11 is used, run:
    ```bash
    echo $XDG_SESSION_TYPE
    ```
    *assuming X11 is used*

5.  Run make, see (https://looking-glass.io/docs/B7/build/#building) for help on missing dependencies
    NOTE: gcc, g++ are included in apt package `build-essential`
    ```bash
    # go to unzipped folder
    cd $HOME/Downloads/looking-glass-B7/
    mkdir client/build
    cd client/build
    cmake -DENABLE_WAYLAND=no -DENABLE_PULSEAUDIO=no ../
    make
    ```

6.  cmake command has to be run multiple times to see which packages are missing.
    These had to be installed for me:
    ```bash
    sudo apt install \
      nettle-dev \
      libspice-protocol-dev \
      libgmp-dev \
      pkg-config \
      libxi-dev \
      libxinerama-dev \
      libxss-dev \
      libxcursor-dev \
      libxpresent-dev \
      libxkbcommon-dev \
      libpipewire-0.3-dev \
      libpulse-dev \
      libsamplerate0-dev \
      binutils-dev
    ```

7.  The compiled binary `looking-glass-client` should be located at `looking-glass-B7/client/build/`
    Run the binary, to see if there are no missing dependencies. In my case i needed to install:
    ```bash
    sudo apt install \

    ```

8.  Install the binary:
    ```bash
    sudo make install
    ```

