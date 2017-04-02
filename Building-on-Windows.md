# Building on Windows

Windows is generally giving me a rather hard time so I figured I should keep track of how to configure all of the dependencies, project structure, etc.

## Building/Linking LibRaw

After much frustration, I figured out how to correctly build LibRaw for MinGW and link it properly.

* Download `LibRaw-0.18.2.zip` from LibRaw's [download page](https://www.libraw.org/download) and extract it. From my experience, `LibRaw-0.18.2-Win32.zip` doesn't seem to work.
* Open the Qt command prompt, `Qt 5.8 for Desktop (MinGW 5.3.0 32 bit)`.
* `cd` to the LibRaw base directory and run:
```
mingw32-make -f Makefile.mingw
```
* The option `-DLIBRAW_NODLL` should already be specified, and it's necessary so that LibRaw builds to `lib/libraw.a` and not `bin/libraw.dll`.
* Make sure that `LIBRAW_NODLL` is defined in the code referencing LibRaw, or you'll get linker errors.
* Make sure that the compiled `libraw.a` is correctly linked in OpenSkyStacker's `.pro` file.
* Make sure `libws2_32` is properly linked in OpenSkyStacker's `.pro` file. I was getting linker errors without it because LibRaw depends on it.

If you need to perform additional steps, open an issue and we'll add them to the wiki.

## Building the HFTI functions from Fortran

Right now it's looking like it'll be much easier to use the existing version of HFTI instead of trying to port it to C++. Building and linking it isn't too difficult.

HFTI is included in the FOCAS package, whose source can be found [here](http://iraf.noao.edu/iraf/ftp/pub/fitz/focas-linux.tar.gz). Gfortran is used to compile, and it can be found [here](https://gcc.gnu.org/wiki/GFortranBinaries). The three files are then compiled:

```
gfortran -c hfti.f
gfortran -c h12.f
gfortran -c diff.f
```

This will create `.o` files for each Fortran subroutine, which is then linked into the project and can be called from C++.