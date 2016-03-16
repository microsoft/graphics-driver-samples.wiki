General information for Pi:

1. [Install Windows 10 IoT Core on Raspberry Pi](http://ms-iot.github.io/content/en-US/win10/SetupRPI.htm) 
2. [Windbg setup (Kernel Debugger)](http://ms-iot.github.io/content/en-US/win10/Windbg.htm)
3. [Using SSH to operate PI remotely](https://ms-iot.github.io/content/en-US/win10/samples/SSH.htm)
4. [Using Windows file sharing to transfer files to and from your device](https://ms-iot.github.io/content/en-US/win10/samples/SMB.htm)

### Installation of ROS driver in Full Driver Mode

1. [Build](https://github.com/Microsoft/graphics-driver-samples/wiki/Building-Driver) the driver and demos
1. Copy `roskmd.sys`, `rosumd.dll`, and `ros.inf` from `render-only-sample\ARM\Debug` to `c:\data` on device
1. Copy `DolphinUniversal_1.0.0.0_ARM_Debug.appx` and `DolphinUniversal_1.0.0.0_ARM_Debug.cer` from `render-only-sample\demos\AppPackages\DolphinUniversal\DolphinUniversal_<version>\` to `c:\data` on device
1. Copy `Microsoft.VCLibs.ARM.Debug.14.00.appx` from `render-only-sample\demos\AppPackages\DolphinUniversal\DolphinUniversal_<version>\Dependencies\ARM\` to c:\data on device
1. If your build number is less than 14288, unzip `render-only-sample\scripts\Firmware.zip` to `c:\efiesp` on the device, replacing the existing files.
1. Copy `iotshell.exe` and `iotshellext.dll` from `render-only-sample\scripts` to `c:\data` on the device.
1. SSH into device and run

        cd \data
        reg.exe add HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers\Scheduler /v EnablePreemption /t REG_DWORD /d 0
        reg.exe add HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers /v TdrDebugMode /t REG_DWORD /d 1
        reg add HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers\MemoryManager /v DirectFlipMemoryRequirement  /t REG_DWORD /d 0
        Devcon dp_add ros.inf

1. Install DolphinUniversal and set it as the default application. You can do this either through the [Windows Device Portal](https://ms-iot.github.io/content/en-US/win10/tools/DevicePortal.htm) or from the command line:

        CertMgr.exe /add DolphinUniversal_1.0.0.0_ARM_Debug.cer /r localMachine /s root
        mindeployappx /Add /PackagePath:Microsoft.VCLibs.ARM.Debug.14.00.appx
        mindeployappx /Add /PackagePath:DolphinUniversal_1.0.0.0_ARM_Debug.appx
        iotstartup add headed 08cf3077-2a0c-4939-adab-9a8ef519b297_5nhc2nv1kqb5j!App

1. If you are running build 10586 (aka. TH2), run

        sfpcopy iotshellext.dll c:\windows\system32\iotshellext.dll

   If you are running build 14269 (aka. RS1) or later, run

        sfpcopy iotshell.exe c:\windows\system32\iotshell.exe

Reboot the machine: `shutdown /r /t 0`

After the initial driver installation, follow the procedure [here](https://github.com/Microsoft/graphics-driver-samples/wiki/Building-Driver#updating-the-driver-during-development) to update the driver during development.

### Render Only Mode

By default, the driver is configured as a full display driver. To configure it in render-only mode, add the following registry keys and reboot

    reg add HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\RenderOnlySample /v RenderOnly /t REG_DWORD /d 1
    reg add HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers /v DisableAutoAcpiPostDeivce /t REG_DWORD /d 1
    reg add HKLM\SOFTWARE\Microsoft\XAML /v ForceWARP /t REG_DWORD /d 1

### How to work around a non-booting system

If a failure in the driver is preventing the system from booting fully, you can use the following debugger commands to prevent the driver from loading. The system will then fall back to WARP and boot fully.

1. Set a breakpoint on load of roskmd.sys

        sxe ld:roskmd.sys

2. When the debugger breaks in at load of roskmd.sys, set the flag that tells roskmd to fail `DriverEntry()`, and continue:

        ed roskmd!RosKmdGlobal::s_bDoNotInstall 1
        g

### How to uninstall

Follow the instructions above to prevent roskmd from loading, then run

    devcon dp_delete oemN.inf

where oemN.inf is the name that Windows assigned the driver when you installed it. If ROS is the only driver you installed, it will be called `oem0.inf`. To see a list of all 3rd party driver packages on the system, run

    devcon dp_enum

