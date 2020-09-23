# Setup for Linux

This guide will walk you through building `Xana` on Linux, targeting `GNU C++`. We'll start by showing how to set up your environment from scratch.

This repository provides two ways to building, native building and cross building.

## Native Building

If you want to build Xana targeting the **current** CPU architecture (building Xana targeting amd64 on amd64 machine), you can follow this chapter to build one.

### Environment

We highly recommended to build this repository on 64 bit OS rather than 32 bit OS. Hence, these instructions are based on and tested on `Ubuntu 20.04 LTS` and later (64 bit), though they should work anywhere the dependencies worked.

#### Update package information and packages

We need to update all package information and packages to the latest.

```bash
sudo apt update -y && sudo apt upgrade -y
```

> For Chinese, if you are stuck by low or stable network connection, please use [tsinghua mirror][post-tsinghua] to install and update packages.

[post-tsinghua]: https://mirror.tuna.tsinghua.edu.cn/help/ubuntu/

#### Configure building environment

We need to setup native development environment on Ubuntu along with `CMake with Ninja`, `boost`, `curl`, `git` and `git-lfs`.

```bash
sudo apt install build-essential cmake ninja-build git git-lfs libboost-all-dev curl -y
```

### Simple building via Bash

It is so easy to build this repository via `Bash`.

```bash
# Make sure working in /path/to/Xana
cd /path/to/Xana
# Call thirdparty componments compilation and initilzation
./Initial.sh
# Call building command
cmake -B./build -DCMAKE_TOOLCHAIN_FILE=./cmake/native.cmake -G Ninja .
```

The binary will be located at `/path/to/Xana/bin`.

> Building via `Powershell Core` script is not supported yet.

## Cross Building

If you want to build Xana targeting the **different** CPU architecture (building Xana targeting armhf on amd64 machine), you can follow this chapter to build one.

> Not support for cross building for mips serial CPU architecture.

### Environment

We highly recommended to build this repository on 64 bit OS rather than 32 bit OS. Hence, these instructions are based on and tested on `Ubuntu 20.04 LTS` and later (64 bit), though they should work anywhere the dependencies worked.

#### Update package information and packages

We need to update all package information and packages to the latest.

```bash
sudo apt update -y && sudo apt upgrade -y
```

> For Chinese, if you are stuck by low or stable network connection, please use [tsinghua mirror][post-tsinghua] to install and update packages.

[post-tsinghua]: https://mirror.tuna.tsinghua.edu.cn/help/ubuntu/

#### Configure building environment

We need to setup natice and cross development environment on Ubuntu alone with `CMake with Ninja`, `boost`, `curl`, `git`, `git-lfs`, etc.

```bash
sudo apt install build-essential cmake ninja-build git git-lfs libboost-all-dev curl crossbuild-essential-armhf crossbuild-essential-arm64 crossbuild-essential-powerpc crossbuild-essential-ppc64el crossbuild-essential-armel crossbuild-essential-s390x crossbuild-essential-amd64 crossbuild-essential-i386 -y
```

### Simple building via Bash

It is so easy to build this repository via `Bash`.

```bash
# Make sure working in /path/to/Xana
cd /path/to/Xana
# Call thirdparty componments compilation and initilzation
./Initial.sh
# Call building command
cmake -B./build -DCMAKE_TOOLCHAIN_FILE=./cmake/cross.cmake -G Ninja .
```

The binary will be located at `/path/to/Xana/bin`.

> Building via `Powershell Core` script is not supported yet.