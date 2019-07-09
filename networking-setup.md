networking setup -

**Do NOT use any of this if you aren't planning on hacking nanos proper. Please use https://github.com/nanovms/ops instead.**

  this is also quite sad, and took me alot more time than it should of. there are a variety of setup things
  and an unhelpful script that gets run. my preferred setup is to bridge the external network to the guest,
  so that it can run dhcp and appears as another local network device. there are other options. to do the
  bridgy thing:

    - create a linux bridge device
    - attach your external ethernet to the bridge
    - transfer your ip address to the bridge device
    - create a tap device
    - attach the tap to the bridge
    - run qemu pointing at the tap

  I've got this distilled down into a script that I run once after a
  reboot of the host, its checked in as 'networking_setup' in the top
  level of the master branch. Ian is working on some framework that
  takes care of this that we need to integrate at some point.


       brctl addbr bridge                <- your system may not have brctl installed. apparently there are multiple competing tools :(
       tunctl                            <- I guess ditto for tunctl
       brctl addif bridge tap0
       ip addr flush enp0s31f6           <- name of your external interface
       brctl addif bridge enp0s31f6
       ifconfig bridge 192.168.42.66     <- your assigned ip address
       ip link set enp0s31f6 promisc on  <- change interface name
       ip link set tap0 promisc on
       ip link set bridge promisc on
       route add default gw 192.168.42.1 <- change default router

  we could write some more stuff around this to get this information from the environment and
  interact with the kernel directly, but again Ian has someone already looking at cleaning this
  up, so we're trying to get by for the moment
