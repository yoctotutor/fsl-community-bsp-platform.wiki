
***
# CORAL DEV I.MX8MQ Yocto setup

### Install Build dependencies in Ubuntu 18.04

`sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm python3-subunit mesa-common-dev zstd liblz4-tool`

### Install repo utility:

` mkdir ~/bin`

 `curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo`

 `chmod a+x ~/bin/repo`

### Download BSP Source:

`PATH=${PATH}:~/bin`

`mkdir yoctotutor`

`cd yoctotutor`

`repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b kirkstone`

`repo sync`

### Clone meta-clang 

`git clone https://github.com/kraj/meta-clang.git sources/meta-clang -b kirkstone`

###  Clone meta-coral

`git clone https://github.com/mirzak/meta-coral.git sources/meta-coral -b kirkstone`

### Setup Envoirments

`MACHINE=coral-dev DISTRO=fslc-xwayland source ./setup-environment build`

### Add meta-clang and meta-coral-bsp to "bblayers.conf"

`echo 'BBLAYERS += "${BSPDIR}/sources/meta-clang"' >> conf/bblayers.conf`

`echo 'BBLAYERS += "${BSPDIR}/sources/meta-coral/meta-coral-bsp"' >> conf/bblayers.conf`

### Build yocto
#### build basic image

`bitbake core-image-base`

#### build multimedia image

`bitbake fsl-image-multimedia-full`









***
***
***

references:
https://github.com/yoctotutor/fsl-community-bsp-platform/

https://github.com/mirzak/meta-coral/wiki/Quick-start-guide


