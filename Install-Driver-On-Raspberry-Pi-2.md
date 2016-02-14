General information for Pi: (URLs are case-sensitive)  
1. Build installation: http://ms-iot.github.io/content/en-US/win10/SetupRPI.htm  
2. Windbg setup: http://ms-iot.github.io/content/en-US/win10/Windbg.htm  
3. Using Power shell to operate Pi remotely: http://ms-iot.github.io/content/en-US/win10/samples/PowerShell.htm  

***

In order for the driver to work correctly, you must use the "Insider Preview" for Raspberry Pi 2.

***

Installation of Ros driver  
1. bcdedit.exe /set testsigning on  
2. shutdown.exe /r /t 0  
3. reg.exe add HKLM\SOFTWARE\Microsoft\XAML /v ForceWARP /t REG_DWORD /d 1  
4. reg.exe add HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers\Scheduler /v EnablePreemption /t REG_DWORD /d 0  
5. reg.exe add HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers /v TdrDebugMode /t REG_DWORD /d 1  
6. Copy the driver package (ros.inf, RosKmd.sys, RosUmd.dll) over to the Pi. You can do this over the network by accessing the Pi shared folder "\\\\[device_name/IP_address]\c$"  
7. devcon.exe dp_add ros.inf  
8. devcon.exe update ros.inf ACPI\BCM2850  
7. shutdown.exe /r /t 0  

***

Running the test  
Console tests run OK with one caveat, please either use .\rostest.exe or full path.