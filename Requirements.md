> Learn what software is needed and how to install

## Usage Requirements

Software required to build a Golang resource:

- [Go](https://golang.org/dl/) >= 1.21.0
- [mingw-w64 (Windows)](#windows-mingw-w64-using-msys2) >= ?
- [GCC (Linux)](https://gcc.gnu.org/install/) >= 9.3.0

## Contribute Requirements

Including [usage requirement](#usage-requirements).
Make is optional - you can also run the commands manually.

- [CMake](https://cmake.org/download/) >= 3.16.0
- [MSVC (Windows)](https://visualstudio.microsoft.com/de/downloads/) >= ?
- [Make (optional)](https://www.gnu.org/software/make/) >= 4.3

In case you wonder why you need mingw-w64 additionally to MSVC on windows:  
We are using MSVC in order to build the go-module runtime library, but we need mingw-w64 to build the c-api for the go compiler.

## Install Guides

### Windows: mingw-w64 using msys2

1. At first follow these instructions **until step 5** to install mingw-w64 using msys2: <https://www.msys2.org/>
2. Inside the MSYS2 terminal run

   ```sh
   pacman -S --needed base-devel mingw-w64-x86_64-toolchain
   pacman -S mingw-w64-x86_64-dlfcn
   ```

3. Lastly close the MSYS2 terminal and add the mingw-w64 bin directory to your PATH environment variable.  
   You are ready to build your go project as usual.
