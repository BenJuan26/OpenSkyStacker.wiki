## Dependencies

This software depends on Qt5, OpenCV, and LibRaw. On Debian-like Linux distros, these can be installed by:

```
sudo apt-get install qt5-default libopencv-dev libraw-dev
```

On Mac, these can be installed using Homebrew:

```
brew install qt opencv libraw
```

## Building

Use `qmake` to generate the `Makefile`:

```
qmake qt=qt5
```

Then use `make` to build OpenSkyStacker:

```
make
```

This will compile the program to the `bin/` directory.

## Releasing for Mac

Qt provides the somewhat-helpful `macdeployqt` program to deploy Qt apps for Mac. However, it's not perfect: in my experience it doesn't correctly change the absolute paths of some libraries. For that reason, two scripts are provided for deploying on Mac: [mac_deploy.sh](src/mac_deploy.sh) and [create_dmg.sh](src/create_dmg.sh). The former will run `macdeployqt` and fix anything it may have missed, and the latter will create a pretty DMG image ready for release.

```
cd src
./mac_deploy.sh
./create_dmg.sh
```
