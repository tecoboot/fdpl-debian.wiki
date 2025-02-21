Welcome to the fdpl-debian wiki!

## Q&A


### Why does't run FDPL Debian not run on Alix?
Alix has an AMD Geode CPU, which does't support i686 instruction set. Debian stopped support for i586. See 
[posting](https://lists.debian.org/debian-devel-announce/2016/05/msg00001.html).


### What is minimim disk size?
FDBL Debian should run well on a 4GB disk.

### What systems are supported?
There is no support for FDBL Debian :-).

It was shown that FDBL Debian Bookworm amd64 and i386 did run well in VMware Fusion and PC Engines APU / APU2 boards.


### What is the difference with a standard Debian ISO image?
FDBL Debian is a custom Debian Live Build, configured for headless devices. Firmware for APU is included. During build, a number of (network) utilities are installed. The build and installation scripts are included. The Live Build result is a tarball, that can be installed on an USB stick. Tarball size is somewhat reduced.

Any Debian package can be installed with APT package manager, just like any other Debian system.

It is easy to clone and modify FDBL Debian.
 


