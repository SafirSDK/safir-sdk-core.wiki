# Quick Start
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

To launch a mini-system you can start safir_control and dope_main (by using Win-R or Start-->Run), and then starting Sate from the Start menu (assuming you installed the tools component). If everything works ok you should have a Sate that is connected to the Dob.

Now go and read the User's Guide ;-)

## Linux