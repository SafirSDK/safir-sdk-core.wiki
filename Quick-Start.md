# Installation
Here are some instructions for getting started with Safir SDK Core. For more detailed information you should read the Safir SDK Core User's Guide, which can be found at www.safirsdkcore.com/docs.

These instructions will help you install the Safir SDK Core binaries on your computer.

## Windows
Download the appropriate installer from https://github.com/SafirSDK/safir-sdk-core/releases.

There are installers for 64 and 32 bit systems and for several versions of Visual Studio. The 32 bit installer works  on 64 bit operating systems as well, but you should only use that combination if the system you are creating is meant to be 32 bit.

When you run the installer you will be presented with the choice of installing debugging tools, development tools and a test suite. The runtime component is always installed.

* The runtime component consists of those parts of Safir SDK Core that are needed for running a system built upon Safir SDK Core, and nothing else.
* The tools component contains a few tools for debugging Safir SDK Core systems, such as Sate and Dobexplorer.
* The development component contains development headers, libraries and tools for building your own applications on top of Safir SDK Core.
* The test suite component is a bunch of component and system tests for Safir SDK Core itself. It is very unlikely that you want to install this.

Once you have run the installer you should have some new items in your Start Menu.

To launch a mini-system you can start `safir_control` and `dope_main` (by using Win-R or Start-->Run), and then starting Sate from the Start menu (assuming you installed the tools component). If everything works ok you should have a Sate that is connected to the Dob.

Now go and read the User's Guide ;-)

## Linux

On Linux we currently provide prebuilt binaries for Ubuntu 14.04 and 16.04 that can be downloaded from https://github.com/SafirSDK/safir-sdk-core/releases. If you're an Arch user there should be an up to date package in the AUR. If you're using another distro you might have to build from source yourself (look at the BUILD.Linux.txt file in the source code).

Once you've downloaded and unpacked the tarball you should have five .deb-files:

* safir-sdk-core: The runtime component which consists of those parts of Safir SDK Core that are needed for running a system built upon Safir SDK Core, and nothing else.
* safir-sdk-core-tools: The tools component which contains a few tools for debugging Safir SDK Core systems, such as Sate and Dobexplorer.
* safir-sdk-core-dev: The development component which contains development headers, libraries and tools for building your own applications on top of Safir SDK Core.
* safir-sdk-core-dbg: Debug symbols for Safir SDK Core
* safir-sdk-core-testsuite: The test suite component is a bunch of component and system tests for Safir SDK Core itself. It is very unlikely that you want to install this.

These packages can be installed from the command line with "dpkg --install ...", or from a graphical package manager of your choice.

Once you've installed the packages that you want you will need to perform one additional action before you can run Safir applications. Users that are going to run Safir applications need to be added to the "safirusers" group, which can be done with for example "usermod -aG safirusers xxxx". This is needed because otherwise the user does not have write access to some lock file directories etc.

Now you should be able to launch `safir_control`, `dope_main` and `sate` to see a minimal system in action. If everything works ok you should have a Sate that is connected to the Dob.

# Compiling and running the example applications

THE INSTRUCTIONS BELOW ARE WORK IN PROGRESS! THEY WILL PROBABLY NOT WORK FOR YOU!


These instructions will help you to compile the example applications and run them. You
will need Safir SDK Core version 6.3.9 to be able to follow these instructions. If you
are using an older version you will not be able to run the install step on the example
applications and will instead have to install them manually by copying stuff.

If you didn't do that already, install Safir SDK Core as per above.

## Windows

You will also need development tools for your platform:
* For Windows you need Visual Studio (version corresponding to the Safir SDK Core installer you used).
Copy the example application code to your work area. The code is located in
`/usr/share/doc/safir-sdk-core/examples` on Linux and in `C:\Program Files\Safir SDK
Core\docs\examples` on Windows.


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

# What next?

Now go and read the User's Guide ;-)
