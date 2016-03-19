Cinder runs on OpenGL 3.x, but guests running under Workstation natively support OpenGL up to 2.0. To work around this, we'll build experimental support into a fresh install of Ubuntu 15.10.

- [Reference](http://www.mesa3d.org/vmware-guest.html)

```bash
#!/usr/bin/env bash
# OpenGL 3.3 support for Ubuntu 15.10 running within VMWare Workstation 12.0

sudo apt-get install \
	install git-core \
	automake libtool libpthread-stubs0-dev \
	xserver-xorg-dev x11proto-xinerama-dev libx11-xcb-dev \
	libxcb-glx0-dev libxrender-dev && \
sudo apt-get build-dep libgl1-mesa-dri libxcb-glx0-dev

git clone git://anongit.freedesktop.org/git/mesa/mesa
git clone git://anongit.freedesktop.org/git/mesa/vmwgfx
git clone git://anongit.freedesktop.org/git/mesa/drm
git clone git://anongit.freedesktop.org/git/xorg/driver/xf86-video-vmware

export TOP=$PWD
export LIBDIR=/usr/lib/x86_64-linux-gnu

# Build DRM
cd $TOP/drm && \
  ./autogen.sh --prefix=/usr --libdir=${LIBDIR} && \
  make && \
  sudo make install

cd $TOP/mesa && \
  ./autogen.sh --prefix=/usr --libdir=${LIBDIR} --with-gallium-drivers=svga --with-dri-drivers=swrast --enable-xa --disable-dri3 --enable-glx-tls && \
  make && \
  sudo make install

cd $TOP/xf86-video-vmware && \
  ./autogen.sh --prefix=/usr --libdir=${LIBDIR} && \
  make && \
  sudo make install

sudo rm /lib/modules/`uname -r`/kernel/drivers/gpu/drm/vmwgfx.ko* && /
  cd $TOP/vmwgfx && \
  make && \
  sudo make install && \
  sudo depmod -a

sudo update-initramfs -u

echo vmwgfx | sudo tee -a /etc/modules