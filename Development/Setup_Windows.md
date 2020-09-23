# Setup for Windows

This guide will walk you through building `Xana` on Windows, targeting `MSYS2/MinGW`. We'll start by showing how to set up your environment from scratch.

> **Building via Visual C++ Toolchains is not supported for now.**

If you want to build this repository on `Windows Subsystem for Linux(WSL)`, please update `WSL` to [WSL 2][post-wsl2] manually. Then visit and follow [Build Xana on Linux][guideline-buildonlinux] guideline to build this repository.

> Cross Compiling is not supported on Windows for now.

[guideline-buildonlinux]: ./Setup_Linux.md
[post-wsl2]: https://docs.microsoft.com/en-us/windows/wsl/install-win10#update-to-wsl-2/

## Environment

We expect for only Windows 10 64bit/Windows Server 2019 support. Hence, these instructions are based on and tested on `Windows 10 20H1` and later (64 bit), though they should work anywhere the dependencies work.

> Building test on `Windows IoT` is in queue.

### Git

Please download the latest [`Git`][post-git], [`Git LFS`][post-git-lfs] and install it on Windows properly.

[post-git]: https://git-scm.com/download/win/
[post-git-lfs]: https://git-lfs.github.com/

### MSYS2 with MinGW

#### Download and install MSYS2

Please download the latest [`MSYS2`][post-msys2] and install it on Windows properly.

[post-msys2]: https://www.msys2.org/

#### Update MSYS2

Please run `MSYS2 MinGW 64-bit` from `Start Menu` shortcut. Update `MSYS2 packages` to the latest version with following command at `MinGW x64`.

```bash
pacman -Syu
```

> ### **Cautious!**
>
> **If performing pacman self-updating, please follow the infoomation to perform terminating operation. Then relaunch `MSYS2 MinGW 64-bit` and rerun this command at `MinGW x64`.**

> For Chinese, if you are stuck by low or stable network connection, please use [tsinghua mirror][post-tsinghua] to install and update packages.

[post-tsinghua]: https://mirrors.tuna.tsinghua.edu.cn/help/msys2/

### Configure building environment

We need to setup `CMake with Ninja`, `MinGW toolchains` and `boost` on `MSYS2`.
```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-ninja mingw-w64-x86_64-cmake mingw-w64-x86_64-boost
```

### Set variants to PATH

Set `MinGW` binary folder to system or user `PATH` variant. The folder is located at `/path/to/msys64/mingw64/bin`. 

For instance, set `D:\msys64\mingw64\bin` to system `PATH` variant when `MSYS2` installed in `D:\msys64` folder.

Then, restart your system.

### Simple building via `MinGW x64`

It is so easy to build this repository via `MSYS2 MinGW 64-bit`.

```bash
# Make sure working in /path/to/Xana
cd /path/to/Xana
# Call thirdparty componments compilation and initilzation
./Initial.sh
# Call building command
cmake -B./build -DCMAKE_TOOLCHAIN_FILE=./cmake/native.cmake -G Ninja .
```

The binary will be located at `/path/to/Xana/lib`.