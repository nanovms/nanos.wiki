## Old steps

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

## Steps for building a ubuntu chroot for arm64

```
[wip]

sudo apt install qemu-efi

dd if=/dev/zero of=flash1.img bs=1M count=64
dd if=/dev/zero of=flash0.img bs=1M count=64
dd if=/usr/share/qemu-efi-aarch64/QEMU_EFI.fd of=flash0.img conv=notrunc

cp /usr/share/AAVMF/AAVMF_CODE.fd flash1.img
```

## Steps for building a ubuntu chroot for riscv64

Install opensbi binaries:

```
sudo apt install opensbi
```

Download this Ubuntu 22.04.1 image and make a qcow2 image from it:

```
mkdir rv-qemu
cd rv-qemu
wget https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.1-preinstalled-server-riscv64+unmatched.img.xz
unxz ubuntu-22.04.1-preinstalled-server-riscv64+unmatched.img.xz.xz
qemu-img convert -f raw ubuntu-22.04.1-preinstalled-server-riscv64+unmatched.img.xz -O qcow2 jammy-unmatched.qcow2
```

You'll need a recent u-boot image to boot it. Extract one from this debian package:

```
wget http://ftp.us.debian.org/debian/pool/main/u/u-boot/u-boot-omap_2023.01+dfsg-2_armhf.deb
ar -x u-boot-omap_2023.01+dfsg-2_armhf.deb
tar xvf data.tar.xz
```

Start qemu:

```
qemu-system-riscv64 -nographic -machine virt -m 2G -cpu rv64 \
 -bios /usr/lib/riscv64-linux-gnu/opensbi/generic/fw_jump.elf \
 -kernel usr/lib/u-boot/qemu-riscv64_smode/uboot.elf \
 -object rng-random,filename=/dev/urandom,id=rng0 -device virtio-rng-device,rng=rng0 \
 -append "console=ttyS0 rw root=/dev/vda1" \
 -device virtio-blk-device,drive=hd0 -drive file=jammy-unmatched.qcow2,if=none,id=hd0 \
 -device virtio-net-device,netdev=usernet -netdev user,id=usernet,hostfwd=tcp::22222-:22
```

```
mkdir chroot
cd chroot/
mkdir jammy00
export CHROOT=/home/ubuntu/chroot/jammy00
sudo apt update
sudo apt-get install debootstrap
sudo debootstrap --arch riscv64 jammy $CHROOT https://mirrors.ocf.berkeley.edu/ubuntu-ports/
sudo mount -t proc proc $CHROOT/proc
sudo mount -t devpts devpts $CHROOT/dev/pts
sudo chroot $CHROOT /bin/bash --login
```

Once inside the chroot shell, do some setup:

```
echo 'PS1="CHROOT-stretch:\w# "' >> ~/.bashrc
apt-get install locales
dpkg-reconfigure locales
apt-get install vim ssh gcc
apt-get install ca-certificates
apt-get clean
```

Exit the shell, undo the mountpoints and tar up the chroot:

```
<Ctrl-D>
sudo umount $CHROOT/proc
sudo umount $CHROOT/dev/pts
cd jammy00
sudo tar cvfz ../riscv64-target-root.tar.gz .
```

Retrieve the image via scp over qemu usernet:

```
scp -P 22222 ubuntu@localhost:/home/ubuntu/chroot/riscv64\* .
```
