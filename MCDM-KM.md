# Microsoft Compute Driver Model - Kernel Mode Interface Skeletal Specification

The follow page is a skeletal specification of the kernel mode aspects of the Microsoft Compute Driver Model (MCDM).  The intent is that we will transform this skeletal specification over time into the full specification.  The skeletal specification will leverage the existing Windows Display Driver Model (WDDM) specification as a point of reference allowing us to focus on the changes we are making relative to WDDM in the construction of MCDM.

# Kernel Mode Driver Initialization

The kernel mode driver initialization sequence will follow the same design pattern as in the WDDM model.  The driver's **DriverEntry** routine will call a compile time provided method to provide initialization information to the OS kernel.  For the MCDM model, this method is called **DxgkCodInitialize** and the initialization data provided to the OS kernel is stored as **KMDCOD_INITIALIZATION_DATA**.

## DxgkCodInitialize

```C++
NTSTATUS DxgkCodInitialize(
    PDRIVER_OBJECT              DriverObject,
    PUNICODE_STRING             RegistryPath,
    PKMDCOD_INITIALIZATION_DATA InitializationData
)
```

The kernel mode driver's **DriverEntry** should call **DxgkCodInitialize** providing the DriverObject and RegistryPath given to it by the OS.  It should also provide a pointer to a **KMDCOD_INITIALIZATION_DATA** structure that has been initialized appropriately.  The InitializationData will be copied by the OS and thus the driver does not need to persist upon the return of DxgkCodeInitialize.

## KMDCOD_INITIALIZATION_DATA

```C++
typedef struct _KMDCOD_INITIALIZATION_DATA {
    ULONG                                   Version;
    PDXGKDDI_ADD_DEVICE                     DxgkDdiAddDevice;
    PDXGKDDI_REMOVE_DEVICE                  DxgkDdiRemoveDevice;
    PDXGKDDI_START_COD_DEVICE               DxgkDdiStartDevice;
    PDXGKDDI_STOP_DEVICE                    DxgkDdiStopDevice;
    PDXGKDDI_CREATEDEVICE                   DxgkDdiCreateDevice;
    PDXGKDDI_DESTROYDEVICE                  DxgkDdiDestroyDevice;
    PDXGKDDI_RESET_DEVICE                   DxgkDdiResetDevice;
    PDXGKDDI_CONTROLINTERRUPT2              DxgkDdiControlInterrupt2;
    PDXGKDDI_INTERRUPT_ROUTINE              DxgkDdiInterruptRoutine;
    PDXGKDDI_DPC_ROUTINE                    DxgkDdiDpcRoutine;
    PDXGKDDI_UNLOAD                         DxgkDdiUnload;
    PDXGKDDI_QUERY_INTERFACE                DxgkDdiQueryInterface;
    PDXGKDDI_CONTROL_ETW_LOGGING            DxgkDdiControlEtwLogging;
    PDXGKDDI_QUERYADAPTERINFO               DxgkDdiQueryAdapterInfo;
    PDXGKDDI_PATCH                          DxgkDdiPatch;
    PDXGKDDI_SUBMITCOMMAND                  DxgkDdiSubmitCommand;
    PDXGKDDI_SUBMITCOMMANDVIRTUAL           DxgkDdiSubmitCommandVirtual; 
    PDXGKDDI_PREEMPTCOMMAND                 DxgkDdiPreemptCommand;
    PDXGKDDI_BUILDPAGINGBUFFER              DxgkDdiBuildPagingBuffer;
    PDXGKDDI_QUERYCURRENTFENCE              DxgkDdiQueryCurrentFence;
    PDXGKDDI_RESETFROMTIMEOUT               DxgkDdiResetFromTimeout;
    PDXGKDDI_RESTARTFROMTIMEOUT             DxgkDdiRestartFromTimeout;
    PDXGKDDI_COLLECTDBGINFO                 DxgkDdiCollectDbgInfo;
    PDXGKDDI_QUERYDEPENDENTENGINEGROUP      DxgkDdiQueryDependentEngineGroup;
    PDXGKDDI_QUERYENGINESTATUS              DxgkDdiQueryEngineStatus;
    PDXGKDDI_RESETENGINE                    DxgkDdiResetEngine;
    PDXGKDDI_CANCELCOMMAND                  DxgkDdiCancelCommand;
    PDXGKDDI_CREATEALLOCATION               DxgkDdiCreateAllocation;
    PDXGKDDI_DESTROYALLOCATION              DxgkDdiDestroyAllocation;
    PDXGKDDI_DESCRIBEALLOCATION             DxgkDdiDescribeAllocation;
    PDXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA DxgkDdiGetStandardAllocationDriverData;
    PDXGKDDI_OPENALLOCATIONINFO             DxgkDdiOpenAllocation;
    PDXGKDDI_CLOSEALLOCATION                DxgkDdiCloseAllocation;
    PDXGKDDI_RENDER                         DxgkDdiRender;
    PDXGKDDI_CREATECONTEXT                  DxgkDdiCreateContext;
    PDXGKDDI_DESTROYCONTEXT                 DxgkDdiDestroyContext;
    PDXGKDDI_SET_POWER_STATE                DxgkDdiSetPowerState;
    PDXGKDDISETPOWERCOMPONENTFSTATE         DxgkDdiSetPowerComponentFState;
    PDXGKDDIPOWERRUNTIMECONTROLREQUEST      DxgkDdiPowerRuntimeControlRequest;
    PDXGKDDISETPOWERPSTATE                  DxgkDdiSetPowerPState;
    PDXGKDDI_POWERRUNTIMESETDEVICEHANDLE    DxgkDdiPowerRuntimeSetDeviceHandle;
    PDXGKDDI_SETSTABLEPOWERSTATE            DxgkDdiSetStablePowerState;
    PDXGKDDI_NOTIFY_SURPRISE_REMOVAL        DxgkDdiNotifySurpriseRemoval;
    PDXGKDDI_GETNODEMETADATA                DxgkDdiGetNodeMetadata;
    PDXGKDDI_CALIBRATEGPUCLOCK              DxgkDdiCalibrateGpuClock;
    PDXGKDDI_FORMATHISTORYBUFFER            DxgkDdiFormatHistoryBuffer;
    PDXGKDDI_SETROOTPAGETABLE               DxgkDdiSetRootPageTable; 
    PDXGKDDI_GETROOTPAGETABLESIZE           DxgkDdiGetRootPageTableSize; 
    PDXGKDDI_MAPCPUHOSTAPERTURE             DxgkDdiMapCpuHostAperture; 
    PDXGKDDI_UNMAPCPUHOSTAPERTURE           DxgkDdiUnmapCpuHostAperture; 
    PDXGKDDI_CREATEPROCESS                  DxgkDdiCreateProcess;
    PDXGKDDI_DESTROYPROCESS                 DxgkDdiDestroyProcess;
    PDXGKDDI_VALIDATEUPDATEALLOCATIONPROPERTY       DxgkDdiValidateUpdateAllocationProperty;
} KMDCOD_INITIALIZATION_DATA, *PKMDCOD_INITIALIZATION_DATA;

```

The KMDCOD_INITIALIZATION_DATA provides to the OS the version of MCDM that the driver is authored for and a set of device driver interfaced (DDI) the os will use to communicate with the driver.

A non-null method must be provided for all DDI.  At a minium, an empty DDI method must be provided that does nothing but return gracefully with an appropriate error code.

TODO: Document which DDI need to non-empty.  For example, DxgkDdiQueryAdapterInfo must support a miminum set of queries and return appropraite responses.

Generally the DDI specification is identical to the current WDDM specificaion.  In a small number of cases, the DDI as been simplified removing aspects from the interface that are not relevant to a compute driver.  For instance, the compute driver does not support display output.

For the time being, were the specification is identical, we will leverage the existing documentation and method siganture of WDDM.  Before the MCDM is made final, we are likely to move to having unique MCDM DDI names and thus will also replicate the documentaiton as needed.

### Version

The version value should be set to the constant **MCDMDDI_INTERFACE_VERSION** provided by the DDK (?) and indicates to the os the MCDM for which the driver was written.  The layout of KMDCOD_INITIALIZATION_DATA is dependent upon this version.

### DXGKDDI_ADD_DEVICE

[DXGKDDI_ADD_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_add_device) is already defined by WDDM.

### DXGKDDI_REMOVEDEVICE

[DXGKDDI_REMOVEDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_remove_device) is already defined by WDDM.

### DXGKDDI_START_COD_DEVICE

```C++
NTSTATUS DxgkDdiStartCodDevice(
    IN_CONST_PVOID MiniportDeviceContext,
    IN_PDXGK_START_INFO DxgkStartInfo,
    IN_PDXGKRNL_INTERFACE DxgkInterface
)
```

The WDDM uses the [DXGKDDI_START_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_start_device) method instead.

### DXGKDDI_STOP_DEVICE

[DXGKDDI_STOP_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_stop_device) is already defined by WDDM.

### DXGKDDI_CREATEDEVICE

[DXGKDDI_DESTROYDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createdevice) is already defined by WDDM.

### DXGKDDI_DESTROYDEVICE

[DXGKDDI_DESTROYDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroydevice) is already defined by WDDM.

Question: Could we cause confusion here since the existing documentation refers to destroying a device created via DxgkDdiCreateDevice and not DxgkDdiStartCodDevice?

### DXGKDDI_RESET_DEVICE

[DXGKDDI_RESET_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_reset_device) is already defined by WDDM.

### DXGKDDI_CONTROLINTERRUPT2

[DXGKDDI_CONTROLINTERRUPT2](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_controlinterrupt2
) is already defined by WDDM.

### DXGKDDI_INTERRUPT_ROUTINE

[DXGKDDI_INTERRUPT_ROUTINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_interrupt_routine) is already defined by WDDM.

### DXGKDDI_DPC_ROUTINE

[DXGKDDI_DPC_ROUTINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_dpc_routine) is already defined by WDDM.

### DXGKDDI_UNLOAD

[DXGKDDI_UNLOAD](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_unload) is already defined by WDDM.

### DXGKDDI_QUERY_INTERFACE

[DXGKDDI_QUERY_INTERFACE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_query_interface) is already defined by WDDM.

Question: What interfaces might be queried for by the OS for a compute only driver?

### DXGKDDI_CONTROL_ETW_LOGGING

[DXGKDDI_CONTROL_ETW_LOGGING](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_control_etw_logging) is already defined by WDDM.

### DXGKDDI_QUERYADAPTERINFO

[DXGKDDI_QUERYADAPTERINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_queryadapterinfo) is already defined by WDDM.

TODO: Document what will be queried for a compute only driver.
TODO: We might want to provide an intermediate thunk that will handle queries that are not relevant to a compute only driver OR change the OS to no perform those queries for compute only contexts.

### DXGKDDI_CREATEALLOCATION

[DXGKDDI_CREATEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createallocation) is already defined by WDDM.

### DXGKDDI_DESTROYALLOCATION

[DXGKDDI_DESTROYALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroyallocation) is already defined by WDDM.

### DXGKDDI_DESCRIBEALLOCATION

[DXGKDDI_DESCRIBEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_describeallocation) is already defined by WDDM.

Question: Do we need this?  Perhaps we don't need to describe allocation support.  Research whether this will be needed by a compute only driver.  If it is needed, we will need to create a new function signature that does not require the method to provide information not needed from a compute only driver (i.e. RefreshRate).

### DXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA

[DXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_getstandardallocationdriverdata) is already defined by WDDM.

### DXGKDDI_PATCH

[DXGKDDI_PATCH](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_patch) is already defined by WDDM.

### DXGKDDI_SUBMIT_COD_COMMAND

```C++
NTSTATUS DxgkDdiSubmitCodCommand(
    IN_CONST_HANDLE hAdapter,
    IN_CONST_PDXGKARG_SUBMIT_COD_COMMAND pSubmitCommand
);
```

### DXGKDDI_PREEMPTCOMMAND

[DXGKDDI_PREEMPTCOMMAND](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_preemptcommand) is already defined by WDDM.

### DXGKDDI_BUILDPAGINGBUFFER

[DXGKDDI_BUILDPAGINGBUFFER](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_buildpagingbuffer) is already defined by WDDM.

### DXGKDDI_QUERYCURRENTFENCE

[DXGKDDI_QUERYCURRENTFENCE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_querycurrentfence) is already defined by WDDM.

### DXGKDDI_RESETFROMTIMEOUT

[DXGKDDI_RESETFROMTIMEOUT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_resetfromtimeout) is already defined by WDDM.

### DXGKDDI_RESTARTFROMTIMEOUT

[DXGKDDI_RESTARTFROMTIMEOUT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_restartfromtimeout) is already defined by WDDM.

### DXGKDDI_COLLECTDBGINFO

[DXGKDDI_COLLECTDBGINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_collectdbginfo) is already defined by WDDM.

### DXGKDDI_QUERYDEPENDENTENGINEGROUP

[DXGKDDI_QUERYDEPENDENTENGINEGROUP](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_querydependentenginegroup) is already defined by WDDM.

### DXGKDDI_QUERYENGINESTATUS

[DXGKDDI_QUERYENGINESTATUS](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_queryenginestatus) is already defined by WDDM.

### DXGKDDI_RESETENGINE

[DXGKDDI_RESETENGINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_resetengine) is already defined by WDDM.

### DXGKDDI_CANCELCOMMAND

[DXGKDDI_CANCELCOMMAND](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_cancelcommand) is already defined by WDDM.

### DXGKDDI_OPENALLOCATIONINFO

[DXGKDDI_OPENALLOCATIONINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_openallocationinfo) is already defined by WDDM.

### DXGKDDI_CLOSEALLOCATION

[DXGKDDI_CLOSEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_closeallocation) is already defined by WDDM.

### DXGKDDI_RENDER

[DXGKDDI_RENDER](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_render) is already defined by WDDM.

TODO: Should we define a differnt DDI entrypoint given the name is potentially confusing?

### DXGKDDI_CREATECONTEXT

[DXGKDDI_CREATECONTEXT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createcontext) is already defined by WDDM.

### DXGKDDI_DESTROYCONTEXT

[DXGKDDI_DESTROYCONTEXT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroycontext) is already defined by WDDM.

### DXGKDDI_SET_POWER_STATE

[DXGKDDI_SET_POWER_STATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_set_power_state) is already defined by WDDM.

### DXGKDDISETPOWERCOMPONENTFSTATE

[DXGKDDISETPOWERCOMPONENTFSTATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddisetpowercomponentfstate) is already defined by WDDM.

### DXGKDDIPOWERRUNTIMECONTROLREQUEST

[DXGKDDIPOWERRUNTIMECONTROLREQUEST](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddipowerruntimecontrolrequest) is already defined by WDDM.

### DXGKDDISETPOWERPSTATE

[DXGKDDISETPOWERPSTATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

Question: Should this not be implemented by the driver?  Current documentation says this is reserved for system use.


### DXGKDDI_POWERRUNTIMESETDEVICEHANDLE

TODO: Find existing documentation

### DXGKDDI_SETSTABLEPOWERSTATE

TODO: Find existing documentation

### DXGKDDI_NOTIFY_SURPRISE_REMOVAL

[DXGKDDI_NOTIFY_SURPRISE_REMOVAL](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_notify_surprise_removal) is already defined by WDDM.

### DXGKDDI_GETNODEMETADATA

[DXGKDDI_GETNODEMETADATA](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_getnodemetadata) is already defined by WDDM.

### DXGKDDI_CALIBRATEGPUCLOCK

[DXGKDDI_CALIBRATEGPUCLOCK](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_calibrategpuclock) is already defined by WDDM.

TODO: This DDI will need to be modified to refer to compute instad of GPU clock.
QUESTION: How we we want to refer to the processor cores of a compute unit?

### DXGKDDI_FORMATHISTORYBUFFER

[DXGKDDI_FORMATHISTORYBUFFER](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_formathistorybuffer) is already defined by WDDM.

### DXGKDDI_SETROOTPAGETABLE

[DXGKDDI_SETROOTPAGETABLE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_setrootpagetable) is already defined by WDDM.

### DXGKDDI_GETROOTPAGETABLESIZE

[DXGKDDI_GETROOTPAGETABLESIZE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_getrootpagetablesize) is already defined by WDDM.

### DXGKDDI_MAPCPUHOSTAPERTURE

[DXGKDDI_MAPCPUHOSTAPERTURE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_mapcpuhostaperture) is already defined by WDDM.

### DXGKDDI_UNMAPCPUHOSTAPERTURE

[DXGKDDI_UNMAPCPUHOSTAPERTURE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_unmapcpuhostaperture) is already defined by WDDM.

### DXGKDDI_CREATEPROCESS

[DXGKDDI_CREATEPROCESS](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createprocess) is already defined by WDDM.

### DXGKDDI_DESTROYPROCESS

[DXGKDDI_DESTROYPROCESS](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroyprocess) is already defined by WDDM.

### DXGKDDI_VALIDATEUPDATEALLOCATIONPROPERTY

TODO: Find current documentation

# Memory Managment

The memory management model closely matches the memory management model of WDDM with a few changes.

Devices are not required to support virtual addressing of there local video memory.  Memory management, which is handled by the OS, can be done on physical only local video memory segments.

Devices are not required to support a memory aperture, a means of giving access to cpu memory space from compute resources on the device.

The kernel mode driver must report the presence of at least one local memory segment.

Only [Linear memory-space segments](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/linear-memory-space-segments) and [linear aperture-space segments](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/linear-aperture-space-segments) are supported.

TODO: Talk with Steve about whether we should support banking.
TOOD: We might want to intercept the quering of memory segments simplifying segment reporting
TODO: Enumerate the suported segments and how they are specified
TODO: Define a new query enumeration that will be used to query a compute device's memory segements along with a new structure for defining those segments
TODO: Duplicate and edit all memory management documentation removing discussion of GP based concepts such as GART and AGP.

## Physical Only

TODO: Note how to implement physical only segements.

## Host Aperture

TODO: Note what is required to support host aperture.
TODO: Note what are the consequences of not having an aperture.

## Virtual Addressing

TODO: Note what is required to support virtual addressing

# Security

We must have proper memory isolation of engine contexts.  The execution of one context can not modify the resources of any other context.  The engine context must be properly isolated from host memory only accessing and affection host memory for for which an aperture has been configured.

The driver must protect against malicious command submissions from user mode.  The driver must perform any require validation of command submission within kernel mode or on the host compute device prior or during execution.

TODO: What is the right term to use for "engine contexts"?
TODO: Will we allow a driver that can not ensure host memory isolation?

# Engine Scheduling

Engine command excution must be interruptable and cancelable.

The driver must support at a minimum resetting from a command execution timeout.

TODO: What granularity of pre-emption must be supported?
TODO: Should we support hardware based scheduling in V1?

# Timestamps

## Calibration

## History Buffers

# Power Management

TODO: Define what the minimum power management support looks like.
