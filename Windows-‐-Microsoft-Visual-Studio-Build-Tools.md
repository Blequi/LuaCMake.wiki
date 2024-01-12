## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1);
* A recent version of Microsoft Visual Studio C/C++ Build Tools for native Windows development, which can be found on [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/), must be installed (VS 2015 or newer);
* An appropriate version of Windows SDK for the target Windows machine must be installed, which can be found on [https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)  (you are looking for *Windows XY SDK*, where *XY* stands for Windows version);
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) following [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Usage

### Download Lua source code, build and install

1. Open a Visual Studio command prompt running as administrator (Right click the program > Run As Administrator) to avoid permission issues on install.
    
    ![Visual Studio command prompt running as administrator](https://github.com/Blequi/LuaCMake/assets/8090926/b3dcf239-2ac7-4fc3-bd0f-9ce7c1abb8b3)

2. Change to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

3. Create a directory to work on
    ```cmd
    mkdir Lua_working_dir
    ```

4. Change to the working directory
    ```cmd
    cd Lua_working_dir
    ```

5. Clone this repository to the folder LuaCMake
    ```cmd
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```

6. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir``, installing files at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=5.4.6 --install-prefix "%programfiles%\Lua\5.4.6" -S LuaCMake -B lua_build_dir
    ```

7. Perform the build of Lua 5.4.6 from the downloaded sources
    ```cmd
    cmake --build lua_build_dir --config Release
    ```

8. Install Lua 5.4.6 at ``%programfiles%\Lua\5.4.6``
    ```cmd
    cmake --install lua_build_dir --config Release
    ```

9. Test Lua 5.4.6 just built
    ```cmd
    "%programfiles%\Lua\5.4.6\bin\lua.exe" -v
    ```

10. Change back to directory pointed by ``%temp%`` system environment variable
    ```cmd
    cd %temp%
    ```

11. Delete the working directory
    ```cmd
    rmdir /S /Q Lua_working_dir
    ```

Congratulations! You have built Lua 5.4.6 from the sources and installed it on ``%programfiles%\Lua\5.4.6``.

> [!TIP]
> Lua was installed on ``C:\Program Files\Lua\5.4.6`` if you are running a 64-bit operating system or ``C:\Program Files (x86)\Lua\5.4.6`` otherwise (*assuming your home drive is ``C:``*).