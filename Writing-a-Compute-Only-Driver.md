# Introduction

Microsoft is actively working on the Microsoft Compute Driver Model (MCDM), a new driver model that will be used instead of the Windows Display Driver Model (WDDM) to allow our silicon partners to provide drivers for hardware capable of compute only workloads.  The MCDM is currently being defined and a release date has not been set.  It is hoped that the MCDM will be released sometime in 2019.

Prior to the release of the MCDM, our silicon partners can begin work towards a MCDM driver by writing a compute only driver but using WDDM 2.3+.  A compute only driver written using WDDM 2.3+ can be made to be work well with compute only workloads but will not be generally well behaved under all circumstances and thus is not viable for general public release.  What follows is a general description of how to construct such a driver.

Please note, when MCDM is released the following guide will be updated to instead direct how to use MCDM instead of WDDM.

# Driver Makeup

A WDDM driver is made up of at a minimum two separate binaries: a kernel mode driver binary and a user mode driver binary.  The kernel mode binary is loaded when Plug-n-play (PnP) discovers a device node requiring the driver.  The user mode driver, built as a dynamic link library (DLL), is loaded in a process when the process attempts to enumerate the existence of the device.

The driver package consists at at minimum of an INF file, the kernel mode binary and the user mode binary.  The INF file describes what type of driver the package represents and where to find the driver binaries relative to the INF file.

# Kernel Mode Driver

## DriverEntry

The kernel mode driver binary must export the std-c method **DriverEntry** which will be called after the binary has been loaded into the kernel.  The **DriverEntry** method can do any other first time initialization it wishes and must eventually call **DxgkInitialize** providing a pointer to driver initialization data (DRIVER_INITIALIZATION_DATA).  The driver initialization data provides to the OS the DX Graphics Kernel Device Driver Interface (DXGKDDI_INTERFACE_VERSION) version that the driver was compiled with and the set of device driver interface (DDI) methods that the OS can call to communicate with the driver.  The set of DDI that are reported is dependent upon the DXGKDDI_INTERFACE_VERSION that is reported.

# User Mode Driver

