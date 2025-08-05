# steps
```
mkdir rk3588-ros && cd rk3588-ros && mkdir source download
export TOPDIR=`pwd`
cd source && repo init -u  https://github.com/Nettoysfkf/manifest.git -m default.xml
repo sync
cd ../download
# rsync -a --info=progress2 /workdir/ddk/2025-project/yocto-5.0.7/build-x86/downloads  .
cd ../source/poky
. oe-init-build-env ../../build-rk3588-ros
bitbake-layers add-layer ../source/meta-openembedded/meta-oe
bitbake-layers add-layer ../source/meta-openembedded/meta-python
bitbake-layers add-layer ../source/meta-openembedded/meta-networking
bitbake-layers add-layer ../source/meta-openembedded/meta-filesystems
bitbake-layers add-layer ../source/meta-openembedded/meta-initramfs
bitbake-layers add-layer ../source/meta-openembedded/meta-perl
bitbake-layers add-layer ../source/meta-openembedded/meta-multimedia
bitbake-layers add-layer ../source/meta-openembedded/meta-gnome
bitbake-layers add-layer ../source/meta-openembedded/meta-xfce
bitbake-layers add-layer ../source/meta-openembedded/meta-webserver
bitbake-layers add-layer ../source/meta-qt5
bitbake-layers add-layer ../source/meta-clang
bitbake-layers add-layer ../source/meta-rockchip
bitbake-layers add-layer ../source/meta-rk-opengl
bitbake-layers add-layer ../source/meta-ros/meta-ros-common
bitbake-layers add-layer ../source/meta-ros/meta-ros2
bitbake-layers add-layer ../source/meta-ros/meta-ros2-humble
echo "MACHINE = \"rk3588-toybrick-opengl\"" >> conf/local.conf
echo "DL_DIR = \"${TOPDIR}/downloads\"" >> conf/local.conf
```
