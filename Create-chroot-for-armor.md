### Create chroot environment for kodi compilation with armhf architecture:

```
sudo apt-get install schroot debootstrap
sudo debootstrap --variant=buildd --arch armhf focal /home/chroot/focal-armhf http://ports.ubuntu.com/ubuntu-ports
sudo cp /etc/resolv.conf /home/chroot/focal-armhf/etc/resolv.conf
sudo cp /etc/apt/sources.list /home/chroot/focal-armhf/etc/apt/
```

### Create file for schroot:
```
sudo vim /etc/schroot/chroot.d/focal_armhf.conf
[focal_armhf]
description=Ubuntu focal
type=directory
directory=/home/chroot/focal-armhf
personality=linux
root-users=odroid,kodi
users=odroid,kodi
preserve-environment=true
```

### Install sudo and other dependencies:
```
schroot -c focal_armhf -u root
# inside chroot as root
apt-get update
apt-get install locales
dpkg-reconfigure locales
#choose 159 (en_US-UTF8)
apt-get install sudo
exit
```

```
#chroot as regular odroid user
schroot -c focal_armhf
sudo apt-get install build-essential git binutils gcc g++ autopoint autoconf automake gettext autotools-dev cmake curl default-jre devscripts wget vim quilt jq
```