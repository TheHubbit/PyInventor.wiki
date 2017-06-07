This page is intended to describe the installation of PyInventor and prerequisites in detail.

# macOS
To create 3-D applications with PyInventor one needs setup Xcode, Python and a number of Python packages. The following steps have been tested on macOS Sierra 10.12.

## Install Build Tools and MacPorts
- Install Xcode from App Store
- Install [MacPorts](https://guide.macports.org/chunked/installing.macports.html)
- Install [CMake](https://cmake.org/download/) build tool

## Setup Python 3.6
1. Open command line (found in Launchpad -> Other)
2. Update MacPorts by typing `sudo port -v selfupdate` into command window
3. Install following MacPort packages by typing `sudo port install <package>` and confirm installation of dependent packages: 
   - python36
   - py36-numpy
   - py36-pyside
4. Optional: Packages for interactive console option in the scene graph editor
   - Install MacPort packages:
      - py36-jupyter
      - py36-pip
   - Install qtconsole package: `sudo python3.6 -m pip install qtconsole`
   - If not yet merged, fix issue [issue #221](https://github.com/jupyter/qtconsole/pull/212/files) in qtconsole
     - Run `sudo vi /opt/local/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/qtconsole/rich_jupyter_widget.py`
     - Type `:64`, move to `bytes`, type `cwstr`, move to beginning of `b'jpeg'` in next line, press `x`, type `:wq`

## Build and Install Coin library
1. Download and extract Coin [source code](https://bitbucket.org/Coin3D/coin/get/CMake.zip) (CMake branch)
2. Configure and Build
   - Start CMake (icon on desktop)
   - Browse to where Coin was extracted and select a folder for build files
   - Configure and generate Unix makefiles in CMake interface
   - Open command window and change to build files directory
   - Run `sudo make install` 

## Build and Install PyInventor
1. Download PyInventor [sources](https://github.com/TheHubbit/PyInventor/zipball/master)
2. Change to directory with PyInventor source code
3. Install PyInventor with `sudo python3.6 setup.py install`

# Windows
On Windows you'll need install Visual Studio, Python and extensions. The following steps have been tested with Windows 7 and Visual Studio 2015.

1. Install [Visual Studio](https://www.visualstudio.com/vs/visual-studio-express/)
2. Install [CMake](https://cmake.org/download/) build tool
3. Install [Python 3.6 64 bit](https://www.python.org/ftp/python/3.6.1/python-3.6.1-amd64.exe)
4. Download following pre-compiled packages:
   - [numpy‑1.13.0+mkl‑cp36‑cp36m‑win_amd64.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
   - [scipy‑0.19.0‑cp36‑cp36m‑win_amd64.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
   - [PySide‑1.2.4‑cp36‑cp36m‑win_amd64.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyside)
5. Install all downloaded packages from above with `pip install <path to package>`
6. Optionally install qtconsole for console window in Scene Graph Editor with `pip install qtconsole`

## Build and Install Coin library
1. Download and extract Coin [source code](https://bitbucket.org/Coin3D/coin/get/CMake.zip) (CMake branch)
2. Configure and Build
   - Start CMake (icon on desktop)
   - Browse to where Coin was extracted and select a folder for build files
   - Configure and generate Visual Studio Project in CMake interface
   - Open generated solution and build

## Build and Install PyInventor
1. Download PyInventor [sources](https://github.com/TheHubbit/PyInventor/zipball/master)
2. Open command prompt and change to directory with PyInventor source code
3. Set environment variable pointing to installed Coin libraries: `set COINDIR=<path>`
4. Install PyInventor with `sudo python3.6 setup.py install`
