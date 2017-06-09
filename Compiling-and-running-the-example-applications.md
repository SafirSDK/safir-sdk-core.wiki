These instructions will help you to compile the example applications and run them. You
will need Safir SDK Core version 6.3.9 to be able to follow these instructions. If you
are using an older version you will not be able to run the install step on the example
applications and will instead have to install them manually by copying
stuff. Alternatively you can use the 6.3.9 example code by downloading the 6.3.9 sources
and copying the example directory from there instead of from the installed directory.

If you didn't do that already, install Safir SDK Core as per [Quick Start](https://github.com/SafirSDK/safir-sdk-core/wiki/Quick-Start).

## Windows

**Windows instructions are incomplete**

You will need to install Visual Studio of a version corresponding to the Safir SDK Core
installer you used. Express/Community editions work fine. You also need to install
[CMake](https://cmake.org/download/).

Copy the example application code to your work area. The code is located in `C:\Program
Files\Safir SDK Core\docs\examples`.

Now you need to build the examples code. This is done in two steps, first configuring the
code with cmake, and then compiling it. This can be done in several ways, but the
approach taken here will use the Visual Studio IDE. It is quite possible to use NMake,
MSBuild or Ninja to build from the command line.

First, open the CMake gui and click "Browse Source...". Select the copied example
code. Select the same directory for "Browse Build...".

TODO

## Linux

First you will need to install the development tools. You need _g++_, _make_ and _cmake_,
which can be installed using `sudo apt-get install g++ make cmake`. You may also want to
install _qt5-default_ if you want to build the example Qt5 gui. Install _mono-devel_ and
_openjdk-7-jdk_ if you want to try out the C# and Java examples.

Now copy the example application code to your work area. `cp -r
/usr/share/doc/safir-sdk-core/examples $HOME` should do it.

Step into the examples directory and run the following commands, one at a time, making
sure they are successful.

    cmake .              # configure the example code
    make                 # compile the example code
    sudo make install    # install the binaries and dou files into /usr/local
    sudo /sbin/ldconfig  # make sure Linux can find the new libraries

If all goes well you should now have installed the example applications and dou files
into `/usr/local` (which is not user-writeable, hence the use of _sudo_). If you prefer
to install them somewhere else you can add `-DCMAKE_INSTALL_PREFIX=<somewhere else>` to
the cmake command line, but then you will have to make sure the executables and libraries
can be found by Linux (e.g. by modifying PATH and LD_LIBRARY_PATH).

Now you need to edit `/etc/safir-sdk-core/typesystem.ini` to let Safir SDK Core know
where your dou files are. Add `/usr/local/dou` to _dou_search_path_ near the top of the file:

    dou_search_path=/usr/share/safir-sdk-core/dou,/usr/local/dou

And add the following section at the very bottom:

    [Example]
    kind=library
    dependencies=Core

Now you should be able to launch `safir_control`, `dope_main`, `sate` and see the new
example types in sate. You can now launch `VehicleAppCpp` and `VehicleAppMmiCppQt` to run
the C++ example applications.

If you have any trouble, check the output of the commands above, and the system log
`/var/log/messages`.
