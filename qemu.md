qemu qemu qemu

We've found a variety of issues with different version of qemu and our best advice is to use the very latest bleeding edge of qemu if possible. That means 4.2.0.

This page will serve as a way to keep track of known issues with prior versions of qemu.

__qemu 3.x__

* TCG has an issue w/casting floats (particularly with javascript) https://github.com/nanovms/ops/issues/403

__qemu 2.11.1__ (stock ubuntu bionic and below)
* performance sucks

__< qemu 2.9__
* you might get an error "pcie-root-port' is not a valid device model name" - please upgrade 2.9 or later