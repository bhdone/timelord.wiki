# Compile and install from source

If you use Linux or macOS operating system, then you can directly clone the Timelord repository to the local and then compile and install.

## Linux/macOS

### Use git to clone the repo

To clone the repository, execute the following command

```bash
git clone https://github.com/bhdone/timelord
```

In the current directory, you will find a subdirectory named `timelord`, which is the latest version of Timelord source code.

### Third-Party Libraries

The Timelord source code uses some third-party libraries, you can manually install these libraries in the system, but we recommend you use vcpkg to manage them.

* cxxopts
* plog
* asio
* jsoncpp
* fmt
* curl

### Prepare vcpkg

To use vcpkg to install third-party libraries, we first need to install vcpkg.

1. Clone the vcpkg repository: `git clone https://github.com/microsoft/vcpkg`

2. Switch to the vcpkg project directory: `cd vcpkg`

3. Prepare vcpkg execution file: `./bootstrap-vcpkg.sh`

4. Install the third-party library: `./vcpkg install cxxopts plog asio jsoncpp fmt curl`

5. Get the full path of the Toolchain file: `./vcpkg integrate install`

After the final steps are executed, you will see something like the one shown below:

```
CMake projects should use: "-DCMAKE_TOOLCHAIN_FILE=/home/matthew/Workspace/vcpkg/scripts/buildsystems/vcpkg.cmake"
```
Copy the path in the quotation marks to the clipboard, which needs to be used when configuring the Timelord project

### Config and compile

After vcpkg is ready, you can start configuring and compiling Timelord. Go back to the root directory of Timelord's repo and execute the following commands:

```bash
mkdir -p build && cd build
cmake .. -DCMAKE_EXPORT_COMPILE_COMMANDS=1 -DCMAKE_BUILD_TYPE=Debug -DBUILD_TEST=1 -DCMAKE_TOOLCHAIN_FILE=/home/matthew/Workspace/vcpkg/scripts/buildsystems/vcpkg.cmake && make -j5
```

* The content of `-DCMAKE_TOOLCHAIN_FILE=...` is used to indicate the path of the vcpkg Toolchain file. If you complete the preparation of vcpkg according to the above steps, you will be able to get the correct command parameters.

* `-j5` in `make -j5` refers to how many threads are used to compile, usually plus 1 for the number of your cpu cores.

* After the execution is complete, you will find an executable file named `timelord` in the build path, enter `./timelord --help` to get help information.

### Compile and install Chia's vdf_client

### Run

## Windows

# Install with Docker

## Pull from docker hub

## Run

# Speed test