Lists of software version installed on our build and test machines for every release.
The information here is derived from https://connect.consoden.se/safir/job/Show%20Versions%20Summary/.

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