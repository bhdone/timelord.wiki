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
* boost
* jsoncpp
* fmt
* curl
* sqlite3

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

1. Clone the repo locally: `git clone https://github.com/chia-network/chiavdf`

2. Install third-party libraries

chiavdf uses two c/c++ libraries: gmp and boost, you need to install these two libraries separately in the system.

*Debian/Ubuntu*

```bash
apt install libgmp-dev libboost-all-dev --yes
```

*macOS*

```bash
brew install gmp boost
```

3. Switch to the root directory of the repo and execute the compile command

```bash
cd src && make -f Makefile.vdf-client
```

After compiling, you can find an executable file named `vdf_client` in the `chiavdf/src` directory, and you can copy it to the `/usr/local/bin` directory.

### Run

After all the above steps are ready, you can start Timelord. Timelord needs to connect to BitcoinHD's RPC service to obtain the latest challenge on the current blockchain, and it will also listen to a specific port to allow Miner clients to connect to obtain time proofs.

#### Listen on local port

Timelord uses the commands `--bind` and `--port` to specify the address and port to listen on. By default, it will listen to `127.0.0.1:19191`, if you need to modify this value, please add these two parameters when starting Timelord.

#### Connect to BitcoinHD's RPC service

You need a node that has been synchronized, and this node provides RPC service for Timelord to query the latest challenge. For how to configure the RPC service, please refer to the relevant instructions in the BitcoinHD repo.

In Timelord, these parameters are related to RPC service connections:

* `--rpc`: RPC endpoint, the default value is `http://127.0.0.1:18732`, assuming that the machine provides RPC service

*log in with username and password*

* `--rpc-user`: RPC service login user name

* `--rpc-password`: RPC service login user password

*login using cookie file*

* `--use-cookie`: Specifies that the current login method is to use the cookie file, if this parameter is not specified, the user name and password will be used to log in

* `--cookie`: Specify the path of the cookie file, if not specified, use the default path of the cookie file

#### Specify the path of vdf_client

After Timelord receives the certificate request, it will start Chia's vdf_client program to obtain the time certificate, so you need to tell Timelord the full path of the executable file.

* `--vdf_client-path`: The full path of vdf_client, for example: `$HOME/workspace/chiavdf/src/vdf_client`, the default path is `$HOME/vdf_client`

## Windows

The vdf_client cannot be compiled under native Windows, but we provide a Docker image. Or you can also install WSL under Windows, choose the Debian/Ubuntu distribution, and refer to the above Linux compilation and installation instructions.

# Install with Docker

Under all operating systems, you can run Timelord by running the Docker image, make sure that Docker is correctly installed in the system and the Docker service is enabled.

## Pull from docker hub

Download the compiled Timelord docker image to the local:

```bash
docker pull bhdone/timelord
```

## Run

Run the following command to start Timelord locally through Docker. This command will listen to `127.0.0.1:19191` and connect to the RPC service of the local BitcoinHD to obtain the challenge and related information.

```bash
docker run --add-host host.docker.internal:host-gateway -p 127.0.0.1:19191:19191 \
     -it bhdone/timelord /timelord --rpc=http://host.docker.internal:18732 \
     --rpc-user=hello --rpc-password=world \
     --vdf_client-path=/vdf_client \
     --bind=0.0.0.0 --port=19191 --web_service-addr=0.0.0.0
```

# Speed test

When vdf_client obtains time proof, the basic unit is iteration. Every time a miner obtains a PoS, the BHD consensus will calculate how many iterations should be calculated. The proof of the calculation will be recorded on block chain.

Because the each of the CPU speed is different, resulting in the same number of iterations, the time to get the time proof is also different. Generally speaking, on a popular CPU, the number of vdf calculations per second can reach 200k ips. If the calculation speed on your computer is lower than 100k ips, don't run Timelord. The faster you run vdf, the more advantage you have, but this advantage can only be reflected in the competition among miners with similar netspace.

## Use the vdf_bench command

Execute the command below to test the vdf execution speed. Note that the vdf_bench command is in the same directory as vdf_client.

```bash
vdf_bench squash_asm 1000000
```

## Use Docker images

If you use docker, you can run `docker run bhdone/timelord /vdf_bench squash_asm 1000000` to get the test results.