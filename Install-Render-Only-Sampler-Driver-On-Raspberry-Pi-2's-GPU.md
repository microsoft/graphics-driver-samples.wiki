General information for Pi: (URLs are case-sensitive)  
1. Build installation: http://ms-iot.github.io/content/en-US/win10/SetupRPI.htm  
2. Windbg setup: http://ms-iot.github.io/content/en-US/win10/Windbg.htm  
3. Using Power shell to operate Pi remotely: http://ms-iot.github.io/content/en-US/win10/samples/PowerShell.htm  

***

Installation of Ros driver  
1. Copy the driver package (ros.inf, RosKmd.sys, RosUmd.dll) over to the pie.  
2. bcdedit.exe /set testsigning on  
3. shutdown.exe /r /t 0  
4. reg.exe add HKLM\SOFTWARE\Microsoft\XAML /v ForceWARP /t REG_DWORD /d 1  
5. devcon.exe install ros.inf ACPI\BCM2850  

***

Running the test  
Console tests run OK with one caveat, please either use .\rostest.exe or full path.