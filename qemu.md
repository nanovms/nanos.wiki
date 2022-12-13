qemu qemu qemu

We've found a variety of issues with different version of qemu and our best advice is to use the very latest bleeding edge of qemu if possible. That means 7.2.

This page will serve as a way to keep track of known issues with qemu.

__qemu 7.2__

Anything less than qemu 7.2 does not have AVX or AVX2 support. That means on arm macs some programs will not work unless you upgade to 7.2.

__All qemu versions__

* The host port forwarding feature is not highly reliable, you may experience packet drops if there is sustained incoming network traffic to be forwarded to the guest (e.g. when running web server performance tests with a high number of concurrent requests)

__qemu 3.x__

* TCG has an issue w/casting floats (particularly with javascript) https://github.com/nanovms/ops/issues/403

__qemu 2.11.1__ (stock ubuntu bionic and below)
* performance sucks

* there is a known issue with node running without KVM on 2.11.1 (ubuntu bionic 18.04) https://github.com/nanovms/ops/issues/1022#issuecomment-834787147
 
__< qemu 2.9__
* you might get an error "pcie-root-port' is not a valid device model name" - please upgrade 2.9 or later


## Known Operating System Default Installs

CentOS Linux release 7.5.1804 (Core)

Qemu version: 2.0.0
