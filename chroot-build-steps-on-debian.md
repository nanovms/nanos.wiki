```
mkdir chroot
cd chroot/
mkdir stretch00
export CHROOT=/share/chroot/stretch00
sudo apt-get install debootstrap
sudo debootstrap --arch amd64 stretch $CHROOT http://ftp.us.debian.org/debian/
sudo mount -t proc proc $CHROOT/proc
sudo mount -t devpts devpts $CHROOT/dev/pts
sudo chroot $CHROOT /bin/bash --login
[now in chroot shell, do some setup]
echo 'PS1="CHROOT-stretch:\w# "' >> ~/.bashrc
apt-get install locales
dpkg-reconfigure locales
apt-get install vim ssh nasm gcc
apt-get install libc6-dev-i386
apt-get install gcc-multilib g++-multilib
apt-get install ca-certificates
apt-get clean

and a little script to jump in and out of chroot:

#!/bin/bash

export CHROOT=/share/chroot/stretch00
sudo mount -t proc proc $CHROOT/proc
sudo mount -t devpts devpts $CHROOT/dev/pts
sudo chroot $CHROOT /bin/bash --login
sudo umount $CHROOT/proc
sudo umount $CHROOT/dev/pts
```
