To configure the package, run "./config" in the main directory:

```
[joy]$ ./config
```

Resolve any dependencies that were not automatically found. Once resolved, re-run "./config" to ensure all dependencies were discovered.

To build the package, run "make" in the main directory:

```
[joy]$ make
```

This will cause the programs to be compiled, linked, stripped, and
copied into the 'bin' directory as appropriate.

Set COMPRESSED_OUTPUT (in src/include/output.h) to 1 for gzip-compressed JSON output. This compile-time option is on by default. If that \#define is instead set to 0, then normal JSON will be output. There are many tools that can be used to work with gzip-compressed output, such as zless, gunzip, etc.  

The main program for extracting data features from pcap files or live packet captures is the program joy, which occupies the src/ subdirectory. It is copied into the bin/ directory after a successful build. It can be run from that directory, or
installed so that it will automatically run as a daemon on Linux or Mac OSX.

### MacOS
Version 10.11 has more dependencies than 10.10; the OpenSSL header files are needed to build this package. You can install these header files via Mac Ports (https://www.macports.org/install.php) using the command `sudo port install openssl`.

### Windows
We have tried to make building on Windows as easy as possible. In the joy/win-joy directory there is a Visual Studio solution file. Open the solution file with Visual Studio 2015 (we have tested on VS 2013 as well) and it should
load up all the defaults and source files required. Currently, the project is only setup to build 64-bit binaries. Once the project file loads, you can execute a "clean" and "build" of the code. All of the dependent libraries and headers files are in the joy/windows directory. Once you have the binary built, the required DLL files that are necessary for program execution are located in the joy/windows/64/DLL directory. You can place these DLL files alongside your binary in a directory to produce a package that can be dropped onto a windows based machine and execute correctly. If you want to run the binary directly within the Visual Studio IDE, then you may add this value to the project Properties->Debugging->Environment: `PATH=%PATH%;$(ProjectDir)\..\..\windows\64\DLL`

Execution of win-joy.exe has been tested on Windows 7, Windows 10 and Windows Server 2012.