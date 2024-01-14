## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* A recent version of Microsoft Visual C++ Build Tools (MSVC) for native Windows development, which can be found at [https://visualstudio.microsoft.com/visual-cpp-build-tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/), must be installed (MSVC 2015 or newer);
* An appropriate version of Windows SDK for the target Windows machine must be installed, which can be found at [https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)  (you are looking for *Windows XY SDK*, where *XY* stands for Windows version);
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) following [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents
    
* [Initial MSVC install](#initial-msvc-install)
* [Initial Windows SDK install](#initial-windows-sdk-install)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)
    
## Initial MSVC install

> [!TIP]
> Visual Studio is a feature-complete integrated development environment (IDE). As such, Microsoft packages a lot of content into Visual Studio that we will not use in this tutorial. Thus, in the following steps, I will show you a minimal installation to just get MSVC Build Tools to create x64/x86 applications. If you already have Visual Studio configured on your machine, just make sure to have MSVC C++ x64/x86 build tools installed.

1. Visit [https://visualstudio.microsoft.com/visual-cpp-build-tools](https://visualstudio.microsoft.com/visual-cpp-build-tools) and download (but do not execute) ``vs_BuildTools.exe`` from Microsoft.

2. Open a new regular command prompt (``cmd.exe``) running as administrator

    ![cmd running as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/3230931e-7c25-4729-a0d2-54a2b3967101)

3. Assuming the file is on ``Downloads`` folder, run the following command to trigger Visual Studio installer to just install the needed MSVC build tools

    ```cmd
    "%userprofile%\Downloads\vs_BuildTools.exe" --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64
    ```
4. Just accept defaults, hit ``Install`` and proceed until the installation is done.

    ![msvc install](https://github.com/Blequi/LuaCMake/assets/8090926/e543a2cc-dda1-431a-9c81-80a6a653ff1a)

## Initial Windows SDK install

> [!NOTE]
> I am aware that, at the time of writing, Visual Studio Installer is able to install Windows SDK for Windows 10 or 11. However, the Windows SDK archive [https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/) also contains SDK versions even for Windows XP.

> [!TIP]
> Since I am writing this guide on a Windows 11 machine and Lua will run on my computer, I will just install the oldest Windows 11 SDK, which is *Windows SDK for Windows 11 (10.0.22000.194)*. If you are running a Windows 8.1 machine, then install Windows 8.1 SDK.

1. Visit [https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/) and just pick up the right SDK for your Windows.

2. Click ``Install SDK`` to download, then execute the downloaded file, and accept defaults to install it.

## Usage

### Download Lua source code, build and install
1. Make sure to perform [Initial MSVC install](#initial-msvc-install)
2. Also make sure to perform [Initial Windows SDK install](#initial-windows-sdk-install)
3. Open a Visual Studio command prompt running as administrator to avoid permission issues on install.
    
    ![Visual Studio command prompt running as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/b3dcf239-2ac7-4fc3-bd0f-9ce7c1abb8b3)

> [!NOTE]
> ``x64 Native Tools Command Prompt for VS 2022`` is a cmd tailored to build 64-bit applications. If want to compile for x86, there is also a ``x86 Native Tools Command Prompt for VS 2022`` in the latest edition.

4. Change to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```
    
    ![Change to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/6ad98a81-e258-4ef6-bc74-1bbd4f260b86)

5. Create a directory to work on
    ```cmd
    mkdir Lua_working_dir
    ```
    
    ![Create working directory](https://github.com/Blequi/LuaCMake/assets/8090926/e4936dd7-b434-48d4-ab87-a4563ea5d100)

6. Change to the working directory
    ```cmd
    cd Lua_working_dir
    ```
    
    ![Change to the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/727103e8-0f10-43e4-a1a6-d443ba8c3eac)

7. Clone this repository to the folder LuaCMake
    ```cmd
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```
8. To ease the installation, set a variable to hold the Lua version you wish to install

    ```cmd
    SET LUA_VERSION=5.4.6
    ```

    ![set Lua version](https://github.com/Blequi/LuaCMake/assets/8090926/db2429e3-8d6a-4641-be17-bf227319ccc6)

9. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir``, installing files at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=%LUA_VERSION% --install-prefix "%programfiles%\Lua\%LUA_VERSION%" -S LuaCMake -B lua_build_dir
    ```

    ![build configuration command](https://github.com/Blequi/LuaCMake/assets/8090926/deaea10f-a470-40ba-a794-7a125b0240d5)

    ![perform build configuration](https://github.com/Blequi/LuaCMake/assets/8090926/91fef272-f1ce-4fb9-b519-7541b156c148)


10. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir --config Release
    ```

    ![build command](https://github.com/Blequi/LuaCMake/assets/8090926/d1d161b4-3a8f-4f6a-9918-4e9651633c39)

    ![perform build](https://github.com/Blequi/LuaCMake/assets/8090926/c4141810-e8c4-4f0d-b53b-fd62d5b0956e)

11. Install Lua 5.4.6 at ``%programfiles%\Lua\%LUA_VERSION%``
    ```cmd
    cmake --install lua_build_dir --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/58179e9c-4e80-49ed-b583-8865c856e57b)

12. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\%LUA_VERSION%\bin\lua.exe" -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/3c2e695b-f758-408a-bcb4-d723b9ae8c65)

13. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

    ![Change back to temp directory](https://github.com/Blequi/LuaCMake/assets/8090926/2bce5e63-8862-49c8-93b2-337c13476d06)

14. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir
    ```

    ![Delete the working directory](https://github.com/Blequi/LuaCMake/assets/8090926/e956c9d9-008b-4773-aa8b-af4b719be3d6)

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\%LUA_VERSION%``.

> [!NOTE]
> Lua gets installed at ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).

> [!TIP]
> As you can see, repeating this process with ``SET LUA_VERSION=5.1.5`` on step 8 leads to Lua 5.1.5 installation on directory ``C:\Program Files\Lua\5.1.5``. This way, you can have multiple Lua versions installed on your machine.