Lists of software version installed on our build and test machines for every release.
The information here is derived from https://connect.consoden.se/safir/job/Show%20Versions%20Summary/.
# 6.3
Identical to 6.2 (below), with a couple of exceptions:

 * Ubuntu 14.04.4 LTS Java: 1.7.0_101
 * Ubuntu 16.04 LTS Java: 1.8.0_91

# 6.2
## Linux
For our Linux builds and tests we have used Ubuntu 14.04.4 LTS and Ubuntu 16.04 LTS. The software versions used are the ones delivered with those versions of the distribution:
### Ubuntu 14.04.4 LTS
* GCC: 4.8
* Java: 1.7.0_95
* Qt: 5.2.1
* Python: 2.7.6
* Mono: 3.2.8
* CMake: 2.8.12.2
* Boost: 1.54.0
* Protobuf: 2.5.0

### Ubuntu 16.04 LTS
* GCC: 5.3.1
* Java: 1.8.0_03
* Qt: 5.5.1
* Python: 2.7.11
* Mono: 4.2.1
* CMake: 3.5.1
* Boost: 1.58.0
* Protobuf: 2.6.1

## Windows
For our Windows builds and tests we have used Windows 7 Professional. The software versions used are slightly different depending on the version of Visual Studio.
* VS2010 builds
 - MSVC: 16.0.40219.1
 - Java: 1.7.0_06
 - Qt: 5.4.2
 - Python: 2.7.3
 - CMake: 3.0.1
 - Protobuf: 2.6.1
 - Boost: 1.58.0
 - Ninja: 1.5.3
 - NSIS: v3.0b0
* VS2012 builds
 - MSVC: 17.0.61030.0
 - Java: 1.7.0_45 for 64 bit and 1.8.0_31 for 32 bit
 - Qt: 5.2.0
 - Python: 3.3.3
 - CMake: 3.0.1 for 64 bit and 3.2.2 for 32 bit
 - Protobuf: 2.6.1
 - Boost: 1.58.0
 - Ninja: 1.5.3
 - NSIS: v3.0b0
* VS2013 builds
 - MSVC: 18.0.31101.0
 - Java: 1.7.0_45 for 64 bit and 1.8.0_45 for 32 bit
 - Qt: 5.4.1
 - Python: 3.3.3
 - CMake: 3.0.1 for 64 bit and 3.2.2 for 32 bit
 - Protobuf: 2.5.0
 - Boost: 1.58.0
 - Ninja: 1.5.3
 - NSIS: v3.0b0
* VS2015 builds
 - MSVC: 19.0.23918.0
 - Java: 1.8.0_77 for 64 bit and 1.8.0_91 for 32 bit
 - Qt: 5.6.0
 - Python: 2.7.3
 - CMake: 3.5.2
 - Protobuf: 2.6.1
 - Boost: 1.60.0
 - Ninja: 1.6.0
 - NSIS: v3.0rc1

There is no real technical reason for the builds using different versions. The reason is more that the build machines have been set up at different times and have been updated differently.


# 6.1.1
For the 6.1.1 builds we have used the same software versions as for the 6.1 builds below, with two exceptions:

* Ubuntu build machines have been upgraded to 14.04.4 LTS, which has caused Java to be updated to version 1.7.0_95.
* Windows VS2013 32 bit build has java 1.8.0_60.

# 6.1
## Linux
For our Linux builds and tests we have used Ubuntu 14.04.3 LTS. The software versions used are the ones delivered with that version of the distribution:
* GCC: 4.8
* Java: 1.7.0_79
* Qt: 5.2.1
* Python: 2.7.6
* Mono: 3.2.8
* CMake: 2.8.12.2
* Boost: 1.54.0
* Protobuf: 2.5.0

## Windows
For our Windows builds and tests we have used Windows 7 Professional. The software versions used are slightly different depending on the version of Visual Studio.
* All builds
 - Boost: 1.58.0
 - Ninja: 1.5.3
 - NSIS: v3.0b0
* VS2010 builds
 - MSVC: 16.0.40219.1
 - Java: 1.7.0_06
 - Qt: 5.4.2
 - Python: 2.7.3
 - CMake: 3.0.1
 - Protobuf: 2.6.1
* VS2012 builds
 - MSVC: 17.0.61030.0
 - Java: 1.7.0_45 for 64 bit and 1.8.0_31 for 32 bit
 - Qt: 5.2.0
 - Python: 3.3.3
 - CMake: 3.0.1 for 64 bit and 3.2.2 for 32 bit
 - Protobuf: 2.6.1
* VS2013 builds
 - MSVC: 18.0.31101.0
 - Java: 1.7.0_45 for 64 bit and 1.8.0_45 for 32 bit
 - Qt: 5.4.1
 - Python: 3.3.3
 - CMake: 3.0.1 for 64 bit and 3.2.2 for 32 bit
 - Protobuf: 2.5.0

There is no real technical reason for the builds using different versions. The reason is more that the build machines have been set up at different times and have been updated differently.
