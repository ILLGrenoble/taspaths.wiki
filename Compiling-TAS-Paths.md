## On *GNU/Linux*
- Install all required software for building (see list of external dependencies below):
  - On [*Ubuntu*](https://ubuntu.com): `sudo apt install git wget build-essential cmake libboost-all-dev qtbase5-dev libqt5svg5-dev libcgal-dev libqhull-dev libqcustomplot-dev swig libpython3-dev`.
  - On [*Fedora*](https://getfedora.org): `sudo dnf install git wget gcc cmake boost-devel qt5-qtbase-devel qt5-qtsvg-devel CGAL-devel qhull-devel qcustomplot-qt5-devel swig python3-devel`.
- Clone the source repository: `git clone https://github.com/ILLGrenoble/taspaths`.
- Go to the repository's root directory: `cd taspaths`.
- Get the external dependencies: `./setup/get_libs.sh`.
- Rebuild the latest versions of libraries with possible C++20 issues (see below): `./setup/rebuild_libs.sh`.
- Get the external licenses (for a release package): `./setup/get_3rdparty_licenses.sh`.
- Build *TAS-Paths* using: `./setup/release_build.sh`.
- Optionally create a package on *Ubuntu* using `./setup/deb/mk.sh`.
- The application can be started via `./build/taspaths`.

## On *Mac*
- Install the [*Homebrew*](https://brew.sh) package manager.
- Install all required software for building: `brew install git wget gcc cmake boost boost-python3 qt@5 cgal qhull swig python`.
- Clone the source repository: `git clone https://github.com/ILLGrenoble/taspaths`.
- Go to the repository's root directory: `cd taspaths`.
- Get the external dependencies: `./setup/get_libs.sh`.
- Rebuild the latest versions of libraries with possible C++20 issues (see below): `./setup/rebuild_libs.sh`.
- Get the external licenses (for a release package): `./setup/get_3rdparty_licenses.sh`.
- Build *TAS-Paths* using: `./setup/release_build.sh`.
- Optionally create a package using `./setup/osx/mk.sh`.
- The application can be started via `./build/taspaths`.

<!--
### For *MinGW* using *Fedora*
- Install all required software for building: `dnf install mingw64-gcc mingw64-gcc-c++ mingw64-boost mingw64-qt5-qtbase-devel mingw64-qt5-qtsvg mingw64-python3`.
-->
