## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* [GCC](https://gcc.gnu.org) and [GNU Make](https://www.gnu.org/software/make) must be installed;
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) to follow the guide [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents

* [Initial install and setup of tools](#initial-install-and-setup-of-tools)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)

## Initial install and setup of tools

On Unix, all these tools can be easily installed and configured on your machine through the package manager of the distribution.

* Debian-based distributions (Ubuntu, Linux Mint, Pop!_OS, etc)
    ```bash
    sudo apt install gcc make git cmake
    ```

* RedHat-based distributions (Fedora)

    ```bash
    sudo dnf install gcc make git cmake
    ```

If you want a newer version of these tools, you can download and build them directly from source code too, but this approach is beyond the scope of this tutorial.

## Download Lua source code, build and install
