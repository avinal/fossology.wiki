Welcome to the fossology wiki!

## The GSoC Blog
https://gsoc.avinal.space

## Working branch
https://github.com/avinal/fossology/tree/avinal/feat/cmake-buildsystem

## Working Discussion and issue
- https://github.com/fossology/fossology/discussions/1931
- https://github.com/fossology/fossology/issues/1913

## Test the new system (only GCC with make and ninja tested for now)

1. Install CMake if you haven't already (minimum 3.10 required)

```bash
    sudo apt install CMake # for Debian based systems
```
2. check out this branch (avinal/feat/cmake-buildsystem) inside fossology repo

```bash
    git checkout avinal/feat/cmake-buildsystem
```
3. Run the following commands in succession
```bash
    mkdir build && cd build
    cmake .. # default on most systems is make
    make -j<no-of-parallel-process> # default is zero
```

or with ninja
```bash
    mkdir build && cd build
    cmake .. -GNinja
    ninja -j<no-of-parallel-process> # default is 10
```

4. Or you can directly run the following command to build and install
```bash
    mkdir build && cd build
    cmake .. # default on most systems is make
    make install -j<no-of-parallel-process> # default is zero
```

or with ninja
```bash
    mkdir build && cd build
    cmake .. -GNinja
    ninja install -j<no-of-parallel-process> # default depends on system (10+ generally)
```
**NOTE:** The targets will be installed in the `/usr/local` directory. To change that please change this line https://github.com/avinal/fossology/blob/ef82e6d6522e941441e3873b9b35acb1847d1da2/cmake/SetDefaults.cmake#L63 to your preferred installation directory.

5. Some targets are not built by default, you can manually trigger their build by running `make ,target-name>` or `ninja <target-name>`. You can list all the targets by running `make help` or `ninja -t targets`.

7. For packaging run `make package` or `ninja package` or simply `cpack` will do the job.

8. Testing configurations are not built by default. please use `-DTESTING=ON` flag at configure time. Prefer testing inside a particular agent itself, overall testing is not implemented yet.

6. You can also use [CMake EXtension for VS Code](https://code.visualstudio.com/docs/cpp/cmake-linux) for seamlessly populating and building targets. Can also use gitpod.io for quick setup


## What is Working

- Builds all the agents except ninka, demomode, example_wc_agent, regexscan, I have added the initial configuration for them but haven't updated with the latest progress.
- Installs a working FOSSology instance
- Both `Unix Makefiles` and `Ninja` generators are tested and working
- You can use parallel build jobs to build faster *(approx 100% faster)*
- Each agent can be separately built and installed. Single targets can also be compiled
- Packaging is working (WIP)


## Known bugs

- Coverage builds may or may not work for all agents
- Symbolic links are not included in the packages
- There are some redundant files being installed
