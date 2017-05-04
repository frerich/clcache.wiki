This page discusses various approaches for integrating clcache into your build process. In principle, it's possible to use the Python script as is, but many forms of integration benefit from using a binary build of clcache.

### Installing an executable file via Chocolatey

If you have [Chocolatey](https://chocolatey.org) installed, this is the easiest way to install clcache. Simply run

```dos
choco install clcache
```

The package is automatically generated using AppVeyor by the [ESSS/clcache-builder project](https://github.com/ESSS/clcache-builder).

### Installing an executable via PyInstaller

You can also generate a self-contained `clcache.exe` file yourself using [PyInstaller](http://www.pyinstaller.org). If you don't have it already, installing PyInstaller is usually a matter of running

```dos
pip install pyinstaller
```

Afterwards, you can generate an executable by running

```dos
pyinstaller clcache.py
```

This will put the resulting `clcache.exe` binary and all its dependencies into
a `dist\clcache` subdirectory. 

*Note:* The `--onefile` argument to PyInstaller will make it generate a single monolithic executable file which is very convenient, but also slows things down. See the [[Caveats]] wiki page for some further discussion

### Generic Integration

A generic approach to integrating clcache into a build process is to

1. generate an executable build as discussed above
2. rename `clcache.exe` to `cl.exe`
3. _prepend_ the directory in which `clcache.exe` is stored to the `PATH` environment variable

This way, most build systems will pick up clcache transparently by calling `cl.exe` as before, and clcache will forward calls to the original compiler as needed by scanning the `PATH` environment variable for another executable named `cl.exe`.

### Integration for Visual Studio

Some users have reported (see e.g. [#18](../issues/18)) that in order to make Visual Studio pick up `clcache`, the original compiler binary needs to be moved out of the way and replaced with an executable file as discussed above:

1. Rename `cl.exe` to e.g. `cl_original.exe`
2. Rename `cl.exe.config` to e.g. `cl_original.exe.config`
3. Copy the generated `clcache.exe` file to `cl.exe`
4. Set `CLCACHE_CL` environment variable to point to `cl_original.exe`.

The last step will tell clcache that the original compiler to forward calls to is no longer available using the default name.

### Integration via wrapper batch file

This method is especially handy when there are multiple Python installations on a system (but Chocolatey is not available), or when hacking on the clcache source code:

Create a file `clcache.bat` and put it in a directory mentioned in the `PATH` environment variable (e.g. `%HOME%\bin`):

```dos
@echo off
@setlocal
rem this is a good place for clcache environment variables
set CLCACHE_HARDLINK=1
C:\Python35\python.exe C:\clcache\clcache.py %*
```

Now set your compiler to `clcache.bat` in the build system, e.g. for [CMake](http://cmake.org)

```dos
set CC=clcache.bat
set CXX=clcache.bat
cmake ..
nmake
```

Check stats via `clcache.bat -s`, clear cache `clcache.bat -C` and so on.
