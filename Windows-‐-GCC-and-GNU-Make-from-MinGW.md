## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* The last version of ``MinGW`` must be installed. See the guide [Initial MinGW install and setup](#initial-mingw-install-and-setup) below;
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

9. Click ``Environment Variables`` button

    ![environment variables button](https://github.com/Blequi/LuaCMake/assets/8090926/9ad30158-fa19-4256-8e84-19018888a6db)

10. Select system PATH environment variable and click ``Edit`` button

    ![edit system path](https://github.com/Blequi/LuaCMake/assets/8090926/e2e6fc5f-a6b1-4bdb-a745-78ebb6663cd3)

11. Assuming you performed the standard install of MinGW at ``C:\MinGW``, the required C toolchain can be found at ``C:\MinGW\bin``. So click ``New`` button in the right panel and type ``C:\MinGW\bin``

    ![new entry](https://github.com/Blequi/LuaCMake/assets/8090926/e1a19096-82b0-4030-b8e2-a6bde6fa56c0)

12. Then move the new entry ``C:\MinGW\bin`` to the first position on the system Path environment variable.

    ![move up to the first position on the system Path environment variable](https://github.com/Blequi/LuaCMake/assets/8090926/3f8701e2-36d4-4461-aeb7-395dbbbf2c33)

13. Hit ``Ok`` in the dialogs to save the changes.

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
9. To ease the installation, set a variable ``LUA_VERSION`` to 5.4.6
    ```cmd
    SET LUA_VERSION=5.4.6
    ```

    ![set a variable to Lua version](https://github.com/Blequi/LuaCMake/assets/8090926/e86013dc-b2c5-4d3f-854d-535f75dbe852)

10. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir_mingw``, installing files at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=%LUA_VERSION% --install-prefix "%programfiles%\Lua\%LUA_VERSION%" -S LuaCMake -B lua_build_dir_mingw
    ```

    ![build configuration command](https://github.com/Blequi/LuaCMake/assets/8090926/5ed329a9-7530-43d7-9f54-8bf77ea7cc81)


    ![perform build configuration](https://github.com/Blequi/LuaCMake/assets/8090926/77b1e34a-dbd7-4e7e-8f43-d6bf2e05790a)


11. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir_mingw --config Release
    ```

    ![build command](https://github.com/Blequi/LuaCMake/assets/8090926/61ae906b-a8d0-4453-b57c-bf057926f095)


    ![perform the build](https://github.com/Blequi/LuaCMake/assets/8090926/ff1fc976-8462-425e-900c-82f3e48727fc)


12. Install Lua 5.4.6 at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake --install lua_build_dir_mingw --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/af8e1cd8-b779-4fb5-af34-319279404632)

13. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\%LUA_VERSION%\bin\lua.exe" -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/416983d9-43e7-47c5-856d-767023e186ac)

14. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change back to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/8dd2c6cc-8b37-456a-96fb-9c96a158256f)

15. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir_mingw
    ```

    ![Delete the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/2923bf38-759b-4435-b729-234ff039eb17)

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\%LUA_VERSION%``.

> [!NOTE]
> Lua gets installed on ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).

> [!TIP]
> As you can see, repeating this process with ``SET LUA_VERSION=5.1.5`` on step 9 leads to Lua 5.1.5 installation on directory ``C:\Program Files\Lua\5.1.5`` This way, you can have multiple Lua versions installed on your machine.