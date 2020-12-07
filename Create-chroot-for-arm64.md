To avoid installing a lot of dependencies for compilation
### Download latest image:
```
wget https://odroid.in/ubuntu_20.04lts/n2/ubuntu-20.04-4.9-minimal-odroid-n2-20200715.img.xz
sudo apt-get install xz-utils kpartx
unxz ubuntu-20.04-4.9-minimal-odroid-n2-20200715.img.xz
kpartx -a -v ubuntu-20.04-4.9-minimal-odroid-n2-20200715.img
mount /dev/mapper/loop0p2 /media/usb4/
cd /media/usb4/
cp -ra * /home/chroot/focal

vim vim /etc/schroot/chroot.d/focal.conf
[focal]
description=Ubuntu focal
type=directory
directory=/home/chroot/focal
personality=linux
root-users=odroid,kodi
users=odroid,kodi
preserve-environment=true


schroot -c focal
sudo apt-get install build-essential git binutils gcc g++ autopoint autoconf automake gettext autotools-dev cmake curl default-jre devscripts wget vim quilt jq
```