## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found on [https://cmake.org](https://cmake.org);
* The last version of ``MinGW`` must be installed, which can be found on [https://sourceforge.net/projects/mingw](https://sourceforge.net/projects/mingw);
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) to follow the guide [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents

* [Initial MinGW install and setup](#initial-mingw-install-and-setup)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)

## Initial MinGW install and setup

1. Visit [https://sourceforge.net/projects/mingw](https://sourceforge.net/projects/mingw) and download the last version of ``mingw-get-setup`` setup program
2. Right click ``mingw-get-setup`` and run as administrator

    ![mingw-get-setup run as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/ba3d7ee8-ebb9-4519-9c3b-76f70ea51208)

3. Hit ``Install``

    ![mingw-get-setup install](https://github.com/Blequi/LuaCMake/assets/8090926/64a1c4ab-9520-4d3f-973c-622ebfa64264)

4. Hit ``Continue``

    ![mingw-get-setup continue](https://github.com/Blequi/LuaCMake/assets/8090926/e391de7e-c145-453d-b568-ff3e4fc819ea)

5. Wait for catalogue update and hit ``Continue`` again

    ![mingw-get-setup continue again](https://github.com/Blequi/LuaCMake/assets/8090926/0aae2931-0061-4d8c-8987-10a32d5a3f14)

6. In the left panel, select ``Basic Setup``. After that, check ``mingw32-base`` in the central panel

    ![mingw-get-setup mingw32-base](https://github.com/Blequi/LuaCMake/assets/8090926/e3b46ad4-ea71-48d1-bf08-2b528434e7bf)

7. In the ``Installation`` menu on top, hit ``Apply Changes``

    ![mingw-get-setup mingw32-base apply changes](https://github.com/Blequi/LuaCMake/assets/8090926/de31c1da-76e9-4ef5-b2f7-deea2aef73bf)

8. Once the installation finished, open the system environment variables

    ![env-vars](https://github.com/Blequi/LuaCMake/assets/8090926/786ebe9e-d4e5-45f2-bff0-09d0fec5b974)

9. Assuming you performed the standard install of MinGW at ``C:\MinGW``, the required C toolchain can be found at ``C:\MinGW\bin``. Therefore, you have to create a new entry to ``C:\MinGW\bin`` and move it up to the first position on the system Path environment variable.

    ![new entry to C:\MinGW\bin in the first position on the system Path environment variable](https://github.com/Blequi/LuaCMake/assets/8090926/0278b766-6337-49f1-b426-1b9725e9e1f8)


## Usage

### Download Lua source code, build and install

1. Make sure to perform the [Initial MinGW install and setup](#initial-mingw-install-and-setup)
2. Open a new regular command prompt (``cmd.exe``) running as administrator
    ![cmd running as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/b487f695-a04f-4d50-af75-9ac0bebfdc80)

> [!IMPORTANT]
> **DO NOT** use Visual Studio command prompt.

3. Check that ``gcc`` prints its version
    ```cmd
    gcc --version
    ```

    ![gcc version](https://github.com/Blequi/LuaCMake/assets/8090926/8436477f-c25a-4a2c-8c4d-f5d8b1080804)

4. Check that ``mingw32-make`` prints its version
    ```cmd
    mingw32-make --version
    ```

    ![mingw32-make version](https://github.com/Blequi/LuaCMake/assets/8090926/e1b73366-0b05-48e6-a659-122dd9667b69)


5. Change to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change directory to %temp%](https://github.com/Blequi/LuaCMake/assets/8090926/5d34337f-a8f8-44b9-ae6a-3d2cdb83cc88)

6. Create a directory to work on
    ```cmd
    mkdir Lua_working_dir_mingw
    ```

    ![Create a directory to work on](https://github.com/Blequi/LuaCMake/assets/8090926/23bc51a9-b006-44bd-a29e-16f87b61e3d1)

7. Change to the working directory
    ```cmd
    cd Lua_working_dir_mingw
    ```

    ![Change to the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/c9ef5835-f7cf-4b62-a9d3-6d7b15d31b93)

8. Clone this repository to the folder LuaCMake
    ```cmd
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```

9. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir_mingw``, installing files at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=5.4.6 --install-prefix "%programfiles%\Lua\5.4.6" -S LuaCMake -B lua_build_dir_mingw
    ```

    ![Configure the Release build](https://github.com/Blequi/LuaCMake/assets/8090926/0cc8df5b-c91c-4909-bd2e-d467823fe4e7)

    ![Run the configure](https://github.com/Blequi/LuaCMake/assets/8090926/3b7892c5-064d-4610-9018-b1acd98d5f48)

10. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir_mingw --config Release
    ```

    ![Perform the build](https://github.com/Blequi/LuaCMake/assets/8090926/3e797623-f52d-4267-bfc8-899a2aa02aec)

    ![Verify the successful build](https://github.com/Blequi/LuaCMake/assets/8090926/06b3a8bb-6bba-4194-a111-d0a062faec59)


11. Install Lua 5.4.6 at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake --install lua_build_dir_mingw --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/dc64ad0d-2392-431b-843b-1a8d65bd8402)


12. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\5.4.6\bin\lua.exe" -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/03482cac-8ec3-4e31-a12c-556fe19aed79)


13. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change back to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/7b6b06c7-a952-4963-a3ad-102f0f7b82d4)

14. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir_mingw
    ```

    ![Delete the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/3343ce46-f8bb-4cd5-9225-4b7b9732f38a)

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\5.4.6``.

> [!TIP]
> Lua was installed on ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).