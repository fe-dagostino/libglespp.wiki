In the following operation we are supposing to work with an ARM device that supports **hard float** *https://wiki.debian.org/ArmHardFloatPort* and **neon** *http://www.arm.com/products/processors/technologies/neon.php* also supposing to have **EGL** and **OpenGL ES 2.0**.

**FEDLibrary** - *http://sourceforge.net/projects/fedlibrary/*
```
git clone git://git.code.sf.net/p/fedlibrary/git fedlibrary
cd fedlibrary 
git checkout v3.2.0
mkdir build 
cd build
cmake ../ -DHAVE_NEON=ON -DHAVE_HARD_FLOAT=ON -DFORCE_PIC=ON 
make 
make install 
ldconfig 
cd ../../ 
```

**GLFW** - *http://www.glfw.org/*
```
sudo apt-get install libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev llibxxf86vm-dev


git clone https://github.com/glfw/glfw.git glfw 
cd glfw 
git checkout 3.0.4
mkdir build 
cd build
cmake ../ -DGLFW_USE_EGL=ON -DGLFW_CLIENT_LIBRARY=glesv2 -DGLFW_BUILD_DOCS=OFF   -DCMAKE_C_FLAGS:STRING="-DLINUX=1 -mfpu=neon -mfloat-abi=hard -fPIC -O3 -DNDEBUG" 
make 
make install 
ldconfig 
cd ../../ 
```

**OpenGL Mathematics (GLM)** - *http://glm.g-truc.net/0.9.9/index.html*
```
wget http://softlayer-ams.dl.sourceforge.net/project/ogl-math/glm-0.9.9.8/glm-0.9.9.8.zip
unzip glm-0.9.9.8.zip 
cp -R glm/glm /usr/include/ 
```

**FreeImage** - *http://freeimage.sourceforge.net/*
```
You can optimize this library using -mfloat-abi=hard option, do not use neon or you will get link error.

wget http://garr.dl.sourceforge.net/project/freeimage/Source%20Distribution/3.18.0/FreeImage3180.zip 
unzip FreeImage3180.zip 
cd FreeImage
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
./configure --disable-shared –-enable-static --with-pic –-with-gnu-ld --disable-documentation CXXFLAGS='-mfpu=neon -mfloat-abi=hard' 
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
cmake ../  -DHAVE_NEON=ON -DHAVE_HARD_FLOAT=ON -DFORCE_PIC=ON -DHAVE_OPENGL_ES_API=ON -DTARGET_NV_CARD=ON -DUSE_FREEIMAGE=ON -DUSE_AVCPP=OFF -DBUILD_GLPLAYER=OFF -DBUILD_GLES_GUI=ON 
make 
make install 
ldconfig 
cd ../../ 
```