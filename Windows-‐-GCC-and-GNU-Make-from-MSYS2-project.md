## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* A recent version of ``MSYS2`` must be installed, which can be found at [https://www.msys2.org](https://www.msys2.org);
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) to follow the guide [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents

* [Initial MSYS2 setup](#initial-msys2-setup)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)

## Initial MSYS2 setup

1. Open MSYS2 MinGW64 terminal

    ![open msys2 mingw64 terminal](https://github.com/Blequi/LuaCMake/assets/8090926/2dde7aac-11f0-4482-8afa-dfe78682bf44)

2. Update the system

    ```bash
    pacman -Sy
    ```

    ![update system](https://github.com/Blequi/LuaCMake/assets/8090926/af2477b6-d642-472e-9ad6-c22bdfc4d7f4)

3. Install packages ``mingw-w64-x86_64-gcc`` and ``mingw-w64-x86_64-make``

    ```bash
    pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-make
    ```

    ![install mingw64 packages](https://github.com/Blequi/LuaCMake/assets/8090926/66f17846-b459-48dd-bfbf-2f5fa7685388)


1. Open the system environment variables

    ![env-vars](https://github.com/Blequi/LuaCMake/assets/8090926/786ebe9e-d4e5-45f2-bff0-09d0fec5b974)

2. Assuming you performed the standard install of MSYS2 at ``C:\msys64``, the required C toolchain for the packages ``mingw-w64-x86_64-gcc`` and ``mingw-w64-x86_64-make`` can be found at ``C:\msys64\mingw64\bin``. Therefore, you have to create a new entry to ``C:\msys64\mingw64\bin`` and move it up to the first position on the system Path environment variable.

    ![msys2-env-vars](https://github.com/Blequi/LuaCMake/assets/8090926/72ccd869-b16e-4082-99d6-cf2afc0efd2d)

## Usage

### Download Lua source code, build and install

1. Make sure to perform the [Initial MSYS2 setup](#initial-msys2-setup)
2. Open a new regular command prompt (``cmd.exe``) running as administrator
    ![cmd running as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/b487f695-a04f-4d50-af75-9ac0bebfdc80)

> [!IMPORTANT]
> **DO NOT** use Visual Studio command prompt.

3. Check that ``gcc`` prints its version
    ```cmd
    gcc --version
    ```

4. Check that ``mingw32-make`` prints its version
    ```cmd
    mingw32-make --version
    ```

5. Change to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

6. Create a directory to work on
    ```cmd
    mkdir Lua_working_dir_msys2
    ```

7. Change to the working directory
    ```cmd
    cd Lua_working_dir_msys2
    ```

8. Clone this repository to the folder LuaCMake
    ```cmd
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```

9. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir_msys2``, installing files at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=5.4.6 --install-prefix "%programfiles%\Lua\5.4.6" -S LuaCMake -B lua_build_dir_msys2
    ```

10. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir_msys2 --config Release
    ```

11. Install Lua 5.4.6 at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake --install lua_build_dir_msys2 --config Release
    ```

12. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\5.4.6\bin\lua.exe" -v
    ```

13. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

14. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir_msys2
    ```

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\5.4.6``.

> [!TIP]
> Lua was installed on ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).