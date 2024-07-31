# Dependencies
_Note: On Microsoft Windows and Apple macOS, this approach will be automatically done for you by CMake, so please skip this step._

## Automatic
The easiest approach is by running the `/sh/prepare.sh` script from the root of the project with root privileges:<br>

```sh
root# sh ./sh/prepare.sh
```

This shell script will automatically check and install all dependencies via the package manager the system is using.
The following package managers are available:
 - apt-get   (Debian, Ubuntu, Pop!_OS, Mint, etc.)
 - pacman    (Arch, Artix, Arco, Manjaro, etc.)
 - dnf       (Fedora)
 - pkg       (FreeBSD, (perhaps Termux as well))
 - pkg_add   (OpenBSD)
 - pkgin     (NetBSD)

_Note: Gentoo Linux and CentOS Linux are some examples of distributions that are not compatible for automatic dependencies install._

## Manual
If your distribution does not have one of the aforementioned package managers, you will have to manually install the following packages:
 - gcc
 - make      (for Linux based systems)
 - gmake     (for BSD based systems)
 - libconfig (dev)
 - gtk3      (dev)
 - glib2     (dev)

_Note: Different systems may have different package names!_

# Setting up a CMake project

In the root directory of the project, run the following command:
```sh
foo$ cmake -S . -B build
```
`-S` takes the path for the project root directory (in this case, the current directory) and `-B` takes the path for the CMake project build directory (in this case, a new directory named 'build').

This will set up the CMake project directory along with pulling the required dependencies for Microsoft Windows and Apple macOS.

# Building the project
To build the project, run one of the following commands, in the root directory of the project:
```sh
# custom number of threads
foo$ cmake --build build -j=5 # 5 is an arbitrary number, less-or-equal the number of threads in your system

# *nix with all threads:
foo$ cmake --build build -j=$(nproc)

# MS Windows with all threads:
foo$ @echo off
foo$ for /f %A in ('wmic cpu get NumberOfLogicalProcessors /value ^| find "="') do set %A
foo$ cmake --build build -j=%NumberOfLogicalProcessors%
foo$ @echo on

# single threaded compilation
foo$ cmake --build build
```

# Installing the project
To install the project, run the following command with root privileges, in the root directory of the project:
```sh
root# cmake --build build --target install
```