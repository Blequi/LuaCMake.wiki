## Requirements

* The software build system [CMake](https://cmake.org) must be installed (tested on ``cmake`` version 3.22.1), which can be found at [https://cmake.org](https://cmake.org);
* [GCC](https://gcc.gnu.org) and [GNU Make](https://www.gnu.org/software/make) must be installed;
* Internet connection if you plan to download Lua sources directly from [https://www.lua.org](https://www.lua.org) to follow the guide [Download Lua source code, build and install](#download-lua-source-code-build-and-install) below;
* *Optional*: To follow this tutorial, the free software and open source distributed version control system ``git``, which can be downloaded from [https://git-scm.com](https://git-scm.com), must be installed to clone ``LuaCMake`` repository.

## Table of Contents

* [Initial install and setup of tools](#initial-install-and-setup-of-tools)
* [Usage](#usage)
    * [Download Lua source code, build and install](#download-lua-source-code-build-and-install)
* [Optional steps after installation](#optional-steps-after-installation)

## Initial install and setup of tools

On Unix, all these tools can be easily installed and configured on your machine through the package manager of the distribution. So, open a new terminal and install the required build tools according to your system.

* Debian-based distributions (Debian, Ubuntu, Linux Mint, pop!_OS, etc)
    ```bash
    sudo apt install gcc make git cmake
    ```

* RedHat-based distributions (Fedora, Rocky Linux, Nobara Linux, etc)

    ```bash
    sudo dnf install gcc make git cmake
    ```

If you want a newer version of these tools, you can download and build them directly from source code too, but this approach is beyond the scope of this tutorial.

## Download Lua source code, build and install

1. In the first place, make sure to follow [Initial install and setup of tools](#initial-install-and-setup-of-tools)
2. Open a terminal to check that ``gcc``, ``make``, ``git`` and ``cmake`` can be found, and these tools work properly with the following commands
    * ``gcc --version``
    * ``make --version``
    * ``git --version``
    * ``cmake --version``

    ![check tools](https://github.com/Blequi/LuaCMake/assets/8090926/d02a3d25-7935-47ff-b162-cbb0df1b3277)

3. Change to ``/tmp`` directory
    ```bash
    cd /tmp
    ```

    ![change to tmp](https://github.com/Blequi/LuaCMake/assets/8090926/ea03831e-ba32-44c2-ac13-f93ec108d306)

4. Create a directory to work on
    ```bash
    mkdir Lua_working_dir
    ```

    ![create directory to work](https://github.com/Blequi/LuaCMake/assets/8090926/f63f2082-47cf-4361-b520-c1ef6d0516a7)

5. Change to the working directory
    ```bash
    cd Lua_working_dir
    ```

    ![change to working directory](https://github.com/Blequi/LuaCMake/assets/8090926/1ef6e97d-6ff6-4ce6-8e01-3267baae8d0e)

6. Clone this repository to the folder LuaCMake
    ```bash
    git clone https://github.com/Blequi/LuaCMake.git LuaCMake
    ```
7. To ease the installation, set a variable ``LUA_VERSION`` to 5.4.6
    ```bash
    LUA_VERSION=5.4.6
    ```
    
    ![set Lua version](https://github.com/Blequi/LuaCMake/assets/8090926/8f63cc2e-ccdc-47aa-99f3-d192359edd00)

8. Configure the Release build of Lua 5.4.6 to directory ``lua_build_dir``, installing files at ``/opt/Lua/$LUA_VERSION``
    ```bash
    cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DDOWNLOAD_LUA_SOURCES=ON -DLUA_VERSION=$LUA_VERSION --install-prefix "/opt/Lua/$LUA_VERSION" -S LuaCMake -B lua_build_dir
    ```
    
    ![write configure build command](https://github.com/Blequi/LuaCMake/assets/8090926/3dca86d2-44a6-4b98-a5e2-0954653778e9)
    
    ![run configure build command](https://github.com/Blequi/LuaCMake/assets/8090926/39fb72f9-74a8-4287-976f-8c3d7b8f4e8c)

9. Perform the build of Lua 5.4.6 from the downloaded sources
    ```bash
    cmake --build lua_build_dir --config Release
    ```

    ![write command to perform the build](https://github.com/Blequi/LuaCMake/assets/8090926/58d6b170-4284-4874-b3e4-dfa08a3563d1)

    ![perform the build](https://github.com/Blequi/LuaCMake/assets/8090926/3aa23c01-8fc1-4ea7-9eab-371cd72f60e4)

10. Install Lua 5.4.6 at ``/opt/Lua/$LUA_VERSION``
    ```bash
    sudo cmake --install lua_build_dir --config Release
    ```

    ![Install Lua](https://github.com/Blequi/LuaCMake/assets/8090926/f66d181d-dcaf-4ae2-8346-4b91291635a9)

11. Test Lua 5.4.6 just built
    ```bash
    /opt/Lua/$LUA_VERSION/bin/lua -v
    ```

    ![Test Lua](https://github.com/Blequi/LuaCMake/assets/8090926/27c41e6c-6cdf-4636-afba-b0e237c6dccb)

12. Change back to ``/tmp`` directory
    ```bash
    cd /tmp
    ```

    ![Change back to tmp](https://github.com/Blequi/LuaCMake/assets/8090926/2757cc43-5b6b-474a-95dd-ca727ae4598a)

13. Delete the working directory
    ```bash
    rm -rf Lua_working_dir
    ```

    ![delete working directory](https://github.com/Blequi/LuaCMake/assets/8090926/5b179720-781d-49c3-9fe1-fc48e42afe7e)

> [!NOTE]
> Lua was installed at ``/opt/Lua/5.4.6``. You might want to create symbolic links on ``/usr/local/bin`` pointing to ``/opt/Lua/5.4.6/bin/lua`` to have Lua easily available on your terminals (see [Optional steps after installation](#optional-steps-after-installation)).


> [!TIP]
> As you can see, repeating this process with ``LUA_VERSION=5.1.5`` on step 7 leads to Lua 5.1.5 installation on directory ``/opt/Lua/5.1.5``. This way, you can have multiple Lua versions installed on your machine.

## Optional steps after installation

After you performed the install described at [Download Lua source code, build and install](#download-lua-source-code-build-and-install), you might want to have Lua easily available on your terminals. Thus, just run the command

```bash
sudo ln -s /opt/Lua/$LUA_VERSION/bin/lua /usr/local/bin/lua
```
    
![symlink](https://github.com/Blequi/LuaCMake/assets/8090926/c6425964-e771-42dd-8ccd-df4cadeb692f)

And test Lua again without any hardcoded paths

```bash
lua -v
```

![lua available after symlink](https://github.com/Blequi/LuaCMake/assets/8090926/3c3e8fbb-d19c-495d-9d80-bb32a4b328cd)