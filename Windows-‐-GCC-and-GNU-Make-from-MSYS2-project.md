## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* A recent version of ``MSYS2`` must be installed. See the guide [Initial MSYS2 install and setup](#initial-msys2-install-and-setup) below;
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) to follow the guide [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents

* [Initial MSYS2 install and setup](#initial-msys2-install-and-setup)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)

## Initial MSYS2 install and setup

1. Visit [https://www.msys2.org](https://www.msys2.org), download MSYS2 installer and install it in the default location.
2. Open MSYS2 MinGW64 terminal

    ![open msys2 mingw64 terminal](https://github.com/Blequi/LuaCMake/assets/8090926/2dde7aac-11f0-4482-8afa-dfe78682bf44)

3. Update MSYS2 system

    ```bash
    pacman -Syuu
    ```

    ![update system](https://github.com/Blequi/LuaCMake/assets/8090926/71671024-5388-454d-b979-e09719f5185b)

4. Install packages ``mingw-w64-x86_64-gcc`` and ``mingw-w64-x86_64-make``

    ```bash
    pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-make
    ```

    ![install mingw64 packages](https://github.com/Blequi/LuaCMake/assets/8090926/66f17846-b459-48dd-bfbf-2f5fa7685388)

5. Open the system environment variables

    ![env-vars](https://github.com/Blequi/LuaCMake/assets/8090926/786ebe9e-d4e5-45f2-bff0-09d0fec5b974)

6. Click ``Environment Variables`` button

    ![environment variables button](https://github.com/Blequi/LuaCMake/assets/8090926/9ad30158-fa19-4256-8e84-19018888a6db)

7. Select system PATH environment variable and click ``Edit`` button

    ![edit system path](https://github.com/Blequi/LuaCMake/assets/8090926/57d41d41-8b70-4f1b-9317-348040b1337a)

8. Assuming you performed the standard install of MSYS2 at ``C:\msys64``, the required C toolchain for the packages ``mingw-w64-x86_64-gcc`` and ``mingw-w64-x86_64-make`` can be found at ``C:\msys64\mingw64\bin``. So click ``New`` button in the right panel and type ``C:\msys64\mingw64\bin``

    ![new entry](https://github.com/Blequi/LuaCMake/assets/8090926/25326953-c4f1-476d-9ac5-637199ebda47)

9. Then move the new entry ``C:\msys64\mingw64\bin`` to the first position on the system Path environment variable.

    ![move up to the first position on the system Path environment variable](https://github.com/Blequi/LuaCMake/assets/8090926/0e098a2b-74b0-475e-8222-dbe85094a12d)

10. Hit ``Ok`` in the dialogs to save the changes.

## Usage

### Download Lua source code, build and install

1. Make sure to perform the [Initial MSYS2 install and setup](#initial-msys2-install-and-setup)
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
9. To ease the installation, set a variable ``LUA_VERSION`` to 5.4.6
    ```cmd
    SET LUA_VERSION=5.4.6
    ```

    ![set LUA_VERSION variable](https://github.com/Blequi/LuaCMake/assets/8090926/f1eb5cdc-e753-4f36-bc18-96a9e316f70e)

10. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir_msys2``, installing files at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=%LUA_VERSION% --install-prefix "%programfiles%\Lua\%LUA_VERSION%" -S LuaCMake -B lua_build_dir_msys2
    ```

    ![build configuration command](https://github.com/Blequi/LuaCMake/assets/8090926/12ea9134-e43a-45b7-a461-628cf85060ac)

    ![perform build configuration](https://github.com/Blequi/LuaCMake/assets/8090926/2ec8a825-85b2-41a1-bbcb-c8e7dec84f0c)

11. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir_msys2 --config Release
    ```

    ![build command](https://github.com/Blequi/LuaCMake/assets/8090926/e4b86328-276a-46db-9aa8-0a70df4b3b6f)

12. Install Lua 5.4.6 at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake --install lua_build_dir_msys2 --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/ddd2fcb8-deb2-46d4-a7c9-6e99de07489d)

13. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\%LUA_VERSION%\bin\lua.exe" -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/a1518fec-7bf4-45dd-a7b8-ad791550dffd)

14. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change back to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/39f5697b-8f25-4665-af86-c74fae247a9e)

15. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir_msys2
    ```

    ![Delete the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/d7873aa6-ae02-41a5-85db-7609a2b0306c)

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\%LUA_VERSION%``.

> [!NOTE]
> Lua gets installed at ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).

> [!TIP]
> As you can see, repeating this process with ``SET LUA_VERSION=5.1.5`` on step 9 leads to Lua 5.1.5 installation on directory ``C:\Program Files\Lua\5.1.5``. This way, you can have multiple Lua versions installed on your machine.