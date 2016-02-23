### Building the driver in Visual Studio

1. Install Visual Studio 2015
2. Install Windows 10 WDK from https://msdn.microsoft.com/en-us/windows/hardware/dn913721.aspx
3. Install Windows 10 SDK from https://dev.windows.com/en-US/downloads/windows-10-sdk
4. Launch Visual Studio 2015 and open solution at graphics-driver-samples\render-only-sample\ros.sln
5. Select Debug or Release
6. Select X64, X32 or ARM targets
7. Build solution

### Building on the command line

The project can be built either in Visual Studio or on the command line. To build on the command line,

1. Launch *Developer Command Prompt for VS2015* from the Start Menu
2. Change directories to the render-only-sample folder
3. Invoke msbuild

To build all projects in the solution, run

    msbuild ros.sln /p:Configuration=Debug /p:Platform=ARM

This will build the entire solution in the Debug|ARM configuration. To build a single project, pass the project name to the /t parameter. For example, to build only the roskmd project,

    msbuild ros.sln /t:roskmd /p:Configuration=Debug /p:Platform=ARM

You can run the command from anywhere in the source tree as long as you pass the path of ros.sln to msbuild. If you were in the roskmd directory, you could run

    msbuild ..\ros.sln /t:roskmd /p:Configuration=Debug /p:Platform=ARM

To do a clean, build the 'clean' target:

    msbuild ros.sln /t:clean /p:Configuration=Debug /p:Platform=ARM

