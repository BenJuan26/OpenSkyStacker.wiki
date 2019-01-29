# Dependencies

OpenSkyStacker depends on these packages:

* Qt5
* OpenCV 3
* LibRaw
* cfitsio and CCfits

## macOS

```
brew install qt opencv libraw ccfits
```

## Debian-like (Debian, Ubuntu, Mint)

```
sudo apt-get install qt5-default libraw-dev libccfits-dev cmake build-essential
wget https://github.com/opencv/opencv/archive/3.3.0.tar.gz -O opencv-3.3.0.tar.gz
tar -zxvf opencv-3.3.0.tar.gz && cd opencv-3.3.0 && mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr ..
make && sudo make install && sudo ldconfig && cd ..
```

## CentOS, RHEL

```bash
sudo yum groupinstall "Development Tools"
sudo yum install qt5-qtbase-devel LibRaw-devel wget

# Download, build, and install opencv
wget https://github.com/opencv/opencv/archive/3.3.0.tar.gz -O opencv-3.3.0.tar.gz
tar -zxvf opencv-3.3.0.tar.gz && cd opencv-3.3.0 && mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr -D OPENCV_LIB_INSTALL_PATH=lib64 ..
make && sudo make install && sudo ldconfig && cd ..

# Download, build, and install cfitsio
wget http://heasarc.gsfc.nasa.gov/FTP/software/fitsio/c/cfitsio3420.tar.gz
tar -zxvf cfitsio3420.tar.gz && cd cfitsio
./configure --prefix=/usr --libdir=/usr/lib64 && make shared && sudo make install && cd ..

# Download, build, and install ccfits
wget https://heasarc.gsfc.nasa.gov/docs/software/fitsio/ccfits/CCfits-2.5.tar.gz
tar -zxvf CCfits-2.5.tar.gz && cd CCfits
./configure --prefix=/usr --libdir=/usr/lib64 && make && sudo make install && cd ..
```

# Building

This project uses `qmake` to generate Makefiles and `make` to compile. In most cases you can simply run:

```
qmake && make && make install
```

In some cases you will need to set `PREFIX` and `LIBDIR` for compilation and installation to work correctly. They default to `/usr/local` and `/usr/local/lib` respectively, but can be overridden. Example:

```
qmake PREFIX=/usr LIBDIR=/usr/lib64
```

Once everything is compiled and installed, you should be able to run `openskystacker` for the GUI application and `openskystacker-cl` for the command line application.

# FOCAS object files

Precompiled objects of the FOCAS functions have been provided for Windows, Mac, and Linux. If the object files don't work for you, you need to recompile them from the FORTRAN files provided.

```
cd libstacker/src/3rdparty/focas
gfortran -c diff.f
gfortran -c h12.f
gfortran -c hfti.f
```

If you get a compilation error about PIC, add `-fPIC` to the above commands.

There were originally plans to port these functions to C++, which was nearly completed but halted due to difficulties porting the manipulation of array memory addresses (see [issue #23](https://github.com/BenJuan26/OpenSkyStacker/issues/23)).

# Releasing for Mac

Qt provides the somewhat-helpful `macdeployqt` program to deploy Qt apps for Mac. However, it's not perfect: in my experience it doesn't correctly change the absolute paths of some libraries. For that reason, two scripts are provided for deploying on Mac: [mac_deploy.sh](https://github.com/BenJuan26/OpenSkyStacker/blob/master/openskystacker/scripts/mac_deploy.sh) and [create-dmg.sh](https://github.com/BenJuan26/OpenSkyStacker/blob/master/openskystacker/scripts/create-dmg.sh). The former will run `macdeployqt` and fix anything it may have missed, and the latter will create a pretty DMG image ready for release.

```
cd openskystacker/scripts
./mac_deploy.sh
./create_dmg.sh
```
