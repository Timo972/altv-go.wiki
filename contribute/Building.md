> Learn how to compile the go-module and it's components

---

# Requirements

There are prerequisites for building the module. You can find them [[here|Requirements]].

- [Go >= 1.21.0](https://golang.org/dl/)
- [mingw-w64](#windows-mingw-w64-using-msys2) (for Windows users)
- [MSVC >= 17](https://visualstudio.microsoft.com/de/downloads/) (for Windows users)
- [GCC >= 9.3.0](https://gcc.gnu.org/install/) (for Linux or macOS users)
- [CMake >= 3.16](https://cmake.org/download/)
- [Make >= 4.3](https://www.gnu.org/software/make/) (optional)

# Build from source

Make sure you have installed all **[[requirements|Requirements]]**.

At first clone this repository:

```sh
git clone --recurse-submodules https://github.com/timo972/altv-go.git
```

Either follow the [automatic build (make)](#automatic-build) or the [manuall build](#manuall-build) guides.
<br />
<br />
## Automatic build

> requires make

To build the **runtime** and the **c-api** run the following command:

```sh
make
```

[More infos on outputs below](#manuall-build)
<br />
<br />
## Manuall build

If you do not have make installed, you can run the following commands manually:

### To build the runtime:

```sh
./scripts/build-runtime.sh
```

You can find the built runtime library in the folder [`./runtime/bin/libruntime.so` (linux)](/runtime/bin/libgo-module.so) or [`./runtime/bin/Release/go-module.dll` (windows)](/runtime/bin/Release/go-module.dll).
See how to [use your local build](#using-your-local-build) for more information.

### To build the c-api:

```sh
./scripts/build-capi.sh
```

You can find the built c-api library in the folder [`./internal/c-api/lib/linux/libcapi.a` (linux)](/internal/c-api/lib/linux/libcapi.a) or [`./internal/c-api/lib/win32/libcapi.a` (windows)](/internal/c-api/lib/win32/libcapi.a). However usually you do not need to touch the built c-api library.
<br />
<br />
## Check / Test capi go api
Run go tests:
```sh
go test -v
```

If this command succeeds everything is compatible and built correctly and you can start using your local version of altv-go.
<br />
<br />
## Using your local altv-go api

To use your local version of the altv-go package, you need to add the following line to the go.mod file **of your resource**:

```
replace github.com/timo972/altv-go => ../relative/path/to/your/altv-go
```

This tells go to use the local version of the package instead of the one hosted on github.
<br />
<br />
## Build the runtime (detailed)
Building the runtime is as easy as running the following command:<br />
```sh
cd ./runtime
# create build and output folder
mkdir build
mkdir bin

cd build

# start build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=g++ ..
cmake --build . --config Release

```
See more about runtime build [here](#to-build-the-runtime).
<br />
<br />
## Build the c-api (detailed)

Building the c-api constists of two parts:

- Generation of the c-api header & source file
- Actual build of the c-api using cmake

### Generation of the c-api header & source file

**Generate** the c-api header & source files using `cmd/gencapi`:<br />

```sh
go run cmd/gencapi/*.go -cout=./internal/c-api/build/out/capi.c -hout=./internal/c-api/build/out/capi.h -hout=./internal/c-api/lib/capi.h  ./runtime/src/capi
```

### Build the c-api shared library
This will generate the c-api header & source file in the folder `./internal/c-api/build/out/` and copy the header file to `./internal/c-api/lib/capi.h`.

**Build** the c-api using cmake:<br />

```sh
cd ./internal/c-api
# create build and output folder
mkdir build
mkdir bin

cd build

# start build
cmake ..
cmake --build .
```
See how to test the build [below](#check--test-capi-go-api).

### Checking the build

To check if the build was successful, you can run the following command:<br />
`go test -v`<br />
This will run all tests in the root go package and errors in case the capi is not built correctly or incompatible with the go api.
