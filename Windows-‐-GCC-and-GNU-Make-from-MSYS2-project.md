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

    ![gcc version](https://github.com/Blequi/LuaCMake/assets/8090926/99ae87a0-a48d-4f83-bdb8-c0e9fa4179e5)

4. Check that ``mingw32-make`` prints its version
    ```cmd
    mingw32-make --version
    ```

    ![mingw32-make version](https://github.com/Blequi/LuaCMake/assets/8090926/848192b5-86ad-4aa2-85ff-7430c2ec8ae9)


5. Change to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/ffb2c819-3faa-4488-981e-25ee31098070)


6. Create a directory to work on
    ```cmd
    mkdir Lua_working_dir_msys2
    ```

    ![Create a directory to work on](https://github.com/Blequi/LuaCMake/assets/8090926/169417a0-bc6c-417c-8798-d9d26cfa346a)


7. Change to the working directory
    ```cmd
    cd Lua_working_dir_msys2
    ```

    ![Change to the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/13ab0a60-8298-4a07-a3df-81e0cd9c51f6)


8. Clone this repository to the folder LuaCMake
    ```cmd
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```

    

9. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir_msys2``, installing files at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=5.4.6 --install-prefix "%programfiles%\Lua\5.4.6" -S LuaCMake -B lua_build_dir_msys2
    ```

    ![Configure the Release build](https://github.com/Blequi/LuaCMake/assets/8090926/6b9d7a3e-b5cd-43c2-864a-6cb1d7a76dcb)


    ![Perform the configuration](https://github.com/Blequi/LuaCMake/assets/8090926/6d4d8976-4bff-46d3-8c09-ac0ec14d13a9)


10. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir_msys2 --config Release
    ```

    ![Write the build command](https://github.com/Blequi/LuaCMake/assets/8090926/cd46a339-e908-4425-9e6f-b913b8ee9f61)


    ![Perform the build](https://github.com/Blequi/LuaCMake/assets/8090926/2af9919c-78ed-4fa4-b478-b67ba83ce6f5)


11. Install Lua 5.4.6 at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake --install lua_build_dir_msys2 --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/a7e7e98e-2689-4598-847d-e5c9794bbd13)


12. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\5.4.6\bin\lua.exe" -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/e7a6d781-e7c6-4bae-beec-759a7f3d6c04)


13. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change back to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/2c2cbec8-9cb7-4d20-b6c1-8bae860e0a2f)


14. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir_msys2
    ```

    ![Delete the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/fb2e5161-880b-454f-beb3-b62a4515e1bc)


Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\5.4.6``.

> [!TIP]
> Lua was installed on ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).