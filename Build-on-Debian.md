In the following operation we are supposing to work with Linux Debian distro with support to **OpenGL ES 2.0**.

Other dependencies

```
sudo apt-get install libglu1 libglu1-mesa libglu1-mesa-dev libgles2-mesa libgles2-mesa-dev libfreetype6-dev libxi-dev libxxf86vm1 libxxf86vm-dev libxcursor1 libxcursor-dev doxygen
```

**FEDLibrary** - *http://sourceforge.net/projects/fedlibrary/*
```
git clone git://git.code.sf.net/p/fedlibrary/git fedlibrary
cd fedlibrary 
mkdir build 
cd build
cmake ../ -DFORCE_PIC=ON 
make 
make install 
ldconfig 
cd ../../ 
```

**GLFW** - *http://www.glfw.org/*
```
sudo apt-get install libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev llibxxf86vm-dev
sudo apt-get install libgles2-mesa-dev

git clone https://github.com/glfw/glfw.git glfw 
cd glfw 
git checkout 3.0.4
mkdir build 
cd build
cmake ../ -DGLFW_BUILD_DOCS=OFF -DCMAKE_C_FLAGS:STRING="-DLINUX=1 -fPIC -O3 -DNDEBUG" 
make 
make install 
ldconfig 
cd ../../ 
```

**OpenGL Mathematics (GLM)** - *http://glm.g-truc.net/0.9.5/index.html*
```
wget http://softlayer-ams.dl.sourceforge.net/project/ogl-math/glm-0.9.5.4/glm-0.9.5.4.zip
unzip glm-0.9.5.4.zip 
cp -R glm/glm /usr/include/ 
```

**FreeImage** - *http://freeimage.sourceforge.net/*
```
wget https://master.dl.sourceforge.net/project/freeimage/Source%20Distribution/3.18.0/FreeImage3180.zip
unzip FreeImage3180.zip 
cd FreeImage 
vi Makefile.gnu
```
Add --std=c++11 to CXXFLAGS in order to force C++11 then save the file.
```
make 
make install 
ldconfig
cd .. 
```

**libsigc++** - *https://wiki.linuxfromscratch.org/blfs/wiki/libsigc++*
```
wget http://ftp.gnome.org/pub/GNOME/sources/libsigc++/2.3/libsigc++-2.3.1.tar.xz
unxz libsigc++-2.3.1.tar.xz
tar xvf  libsigc++-2.3.1.tar
cd libsigc++-2.3.1
./configure --disable-shared –-enable-static --with-pic –-with-gnu-ld --disable-documentation  
make 
make install 
cp sigc++config.h /usr/local/include/sigc++-2.0/
ldconfig 
cd .. 
```

**libgles++** - *here you are*
```
sudo apt-get install libfreetype-dev
sudo apt-get install libdevil-dev                  # Required only if USE_DEVIL=ON

git clone https://github.com/fe-dagostino/libglespp.git libgles++
cd libgles++ 
mkdir build 
cd build
cmake ../ -DFORCE_PIC=ON -DTARGET_NV_CARD=ON -DUSE_FREEIMAGE=ON -DUSE_AVCPP=OFF -DBUILD_GLPLAYER=OFF -DBUILD_GLES_GUI=ON 
make 
make install 
ldconfig 
cd ../../ 
```