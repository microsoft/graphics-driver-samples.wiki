# Introduction

# DxgkCodInitialize

```
NTSTATUS DxgkCodInitialize(
    PDRIVER_OBJECT              DriverObject,
    PUNICODE_STRING             RegistryPath,
    PKMDCOD_INITIALIZATION_DATA InitializationData
)
```

**DxgkCodInitialize** is called by a compute only driver from its **DriverEntry** method to initiaize the DirectX graphics kernel subsystem.

**DriverObject** and **RegistryPath** must be the values passed into **DriverEntry**.

**InitializationData** provides the set of DDI implemented by the compute only driver.

# KMDCOD_INITIALIZATION_DATA

```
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


    //

    PDXGKDDI_CREATEALLOCATION               DxgkDdiCreateAllocation;
    PDXGKDDI_DESTROYALLOCATION              DxgkDdiDestroyAllocation;
    PDXGKDDI_DESCRIBEALLOCATION             DxgkDdiDescribeAllocation;
    PDXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA DxgkDdiGetStandardAllocationDriverData;

    //

    PDXGKDDI_OPENALLOCATIONINFO             DxgkDdiOpenAllocation;
    PDXGKDDI_CLOSEALLOCATION                DxgkDdiCloseAllocation;

    //

    PDXGKDDI_RENDER                         DxgkDdiRender;

    //

    PDXGKDDI_CREATECONTEXT                  DxgkDdiCreateContext;
    PDXGKDDI_DESTROYCONTEXT                 DxgkDdiDestroyContext;

    //

    PDXGKDDI_SET_POWER_STATE                DxgkDdiSetPowerState;
    PDXGKDDISETPOWERCOMPONENTFSTATE         DxgkDdiSetPowerComponentFState;
    PDXGKDDIPOWERRUNTIMECONTROLREQUEST      DxgkDdiPowerRuntimeControlRequest;
    PDXGKDDISETPOWERPSTATE                  DxgkDdiSetPowerPState;
    PDXGKDDI_POWERRUNTIMESETDEVICEHANDLE    DxgkDdiPowerRuntimeSetDeviceHandle;
    PDXGKDDI_SETSTABLEPOWERSTATE            DxgkDdiSetStablePowerState;


    //
    // Surprise removal support.
    //
    PDXGKDDI_NOTIFY_SURPRISE_REMOVAL        DxgkDdiNotifySurpriseRemoval;

    //
    // Querying node metadata
    //
    PDXGKDDI_GETNODEMETADATA                DxgkDdiGetNodeMetadata;

    //
    // GPU clock calibration
    //
    PDXGKDDI_CALIBRATEGPUCLOCK              DxgkDdiCalibrateGpuClock;

    //
    // New DDI for history buffer formatting
    //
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

## DXGKDDI_ADD_DEVICE

[DXGKDDI_ADD_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_add_device) is already defined by WDDM.

## DXGKDDI_REMOVEDEVICE

[DXGKDDI_REMOVEDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_remove_device) is already defined by WDDM.

## XGKDDI_START_COD_DEVICE

```
NTSTATUS DxgkDdiStartCodDevice(
    IN_CONST_PVOID MiniportDeviceContext,
    IN_PDXGK_START_INFO DxgkStartInfo,
    IN_PDXGKRNL_INTERFACE DxgkInterface
)
```

The WDDM uses the [DXGKDDI_START_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_start_device) method instead.

## DXGKDDI_STOP_DEVICE

[DXGKDDI_STOP_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_stop_device) is already defined by WDDM.

## DXGKDDI_CREATEDEVICE

[DXGKDDI_DESTROYDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createdevice) is already defined by WDDM.

## DXGKDDI_DESTROYDEVICE

[DXGKDDI_DESTROYDEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroydevice) is already defined by WDDM.

Question: Could we cause confusion here since the existing documentation refers to destroying a device created via DxgkDdiCreateDevice and not DxgkDdiStartCodDevice?

## DXGKDDI_RESET_DEVICE

[DXGKDDI_RESET_DEVICE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_reset_device) is already defined by WDDM.

## DXGKDDI_CONTROLINTERRUPT2

[DXGKDDI_CONTROLINTERRUPT2](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_controlinterrupt2
) is already defined by WDDM.

## DXGKDDI_INTERRUPT_ROUTINE

[DXGKDDI_INTERRUPT_ROUTINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_interrupt_routine) is already defined by WDDM.

## DXGKDDI_DPC_ROUTINE

[DXGKDDI_DPC_ROUTINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_dpc_routine) is already defined by WDDM.

## DXGKDDI_UNLOAD

[DXGKDDI_UNLOAD](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_unload) is already defined by WDDM.

## DXGKDDI_QUERY_INTERFACE

[DXGKDDI_QUERY_INTERFACE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_query_interface) is already defined by WDDM.

Question: What interfaces might be queried for by the OS for a compute only driver?

## DXGKDDI_CONTROL_ETW_LOGGING

[DXGKDDI_CONTROL_ETW_LOGGING](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_control_etw_logging) is already defined by WDDM.

## DXGKDDI_QUERYADAPTERINFO

[DXGKDDI_QUERYADAPTERINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_queryadapterinfo) is already defined by WDDM.

TODO: Document what will be queried for a compute only driver.
TODO: We might want to provide an intermediate thunk that will handle queries that are not relevant to a compute only driver OR change the OS to no perform those queries for compute only contexts.

## DXGKDDI_CREATEALLOCATION

[DXGKDDI_CREATEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createallocation) is already defined by WDDM.

## DXGKDDI_DESTROYALLOCATION

[DXGKDDI_DESTROYALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroyallocation) is already defined by WDDM.

## DXGKDDI_DESCRIBEALLOCATION

[DXGKDDI_DESCRIBEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_describeallocation) is already defined by WDDM.

TODO: DXGKARG_DESCRIBEALLOCATION has fields that are not relevant to compute driver.  We should review and potentially define DXGKDDI_DESCRIBE_COD_ALLOCATION which will taked a DXGKARG_DESCRIBE_COD_ALLOCATION which removes these fields.

## DXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA

[DXGKDDI_GETSTANDARDALLOCATIONDRIVERDATA](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_getstandardallocationdriverdata) is already defined by WDDM.

## DXGKDDI_PATCH

[DXGKDDI_PATCH](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_patch) is already defined by WDDM.

## DXGKDDI_SUBMITCOMMAND

[DXGKDDI_SUBMITCOMMAND](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_submitcommand) is already defined by WDDM.

TODO: DXGKARG_SUBMITCOMMAND has fields that are not relevant to compute driver.  We should review and potentially define DXGKDDI_SUBMIT_COD_COMMAND which will taked a DXGKARG_SUBMIT_COD_COMMAND which removes these fields.

## DXGKDDI_SUBMITCOMMANDVIRTUAL

[DXGKDDI_SUBMITCOMMANDVIRTUAL](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_submitcommandvirtual) is already defined by WDDM.

TODO: Review the need to have both DXGKDDI_SUBMITCOMMAND and DXGKDDI_SUBMITCOMMANDVIRTUAL.  We should be able to require only one.

## DXGKDDI_PREEMPTCOMMAND

[DXGKDDI_PREEMPTCOMMAND](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_preemptcommand) is already defined by WDDM.

## DXGKDDI_BUILDPAGINGBUFFER

[DXGKDDI_BUILDPAGINGBUFFER](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_buildpagingbuffer) is already defined by WDDM.

## DXGKDDI_QUERYCURRENTFENCE

[DXGKDDI_QUERYCURRENTFENCE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_querycurrentfence) is already defined by WDDM.

## DXGKDDI_RESETFROMTIMEOUT

[DXGKDDI_RESETFROMTIMEOUT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_resetfromtimeout) is already defined by WDDM.

## DXGKDDI_RESTARTFROMTIMEOUT

[DXGKDDI_RESTARTFROMTIMEOUT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_restartfromtimeout) is already defined by WDDM.

## DXGKDDI_COLLECTDBGINFO

[DXGKDDI_COLLECTDBGINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_collectdbginfo) is already defined by WDDM.

## DXGKDDI_QUERYDEPENDENTENGINEGROUP

[DXGKDDI_QUERYDEPENDENTENGINEGROUP](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_querydependentenginegroup) is already defined by WDDM.

## DXGKDDI_QUERYENGINESTATUS

[DXGKDDI_QUERYENGINESTATUS](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_queryenginestatus) is already defined by WDDM.

## DXGKDDI_RESETENGINE

[DXGKDDI_RESETENGINE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_resetengine) is already defined by WDDM.

## DXGKDDI_CANCELCOMMAND

[DXGKDDI_CANCELCOMMAND](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_cancelcommand) is already defined by WDDM.

## DXGKDDI_OPENALLOCATIONINFO

[DXGKDDI_OPENALLOCATIONINFO](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_openallocationinfo) is already defined by WDDM.

## DXGKDDI_CLOSEALLOCATION

[DXGKDDI_CLOSEALLOCATION](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_closeallocation) is already defined by WDDM.

## DXGKDDI_RENDER

[DXGKDDI_RENDER](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_render) is already defined by WDDM.

TODO: Should we define a differnt DDI entrypoint given the name is potentially confusing?

## DXGKDDI_CREATECONTEXT

[DXGKDDI_CREATECONTEXT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_createcontext) is already defined by WDDM.

## DXGKDDI_DESTROYCONTEXT

[DXGKDDI_DESTROYCONTEXT](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddi_destroycontext) is already defined by WDDM.

## DXGKDDI_SET_POWER_STATE

[DXGKDDI_SET_POWER_STATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/dispmprt/nc-dispmprt-dxgkddi_set_power_state) is already defined by WDDM.

## DXGKDDISETPOWERCOMPONENTFSTATE

[DXGKDDISETPOWERCOMPONENTFSTATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddisetpowercomponentfstate) is already defined by WDDM.

## DXGKDDIPOWERRUNTIMECONTROLREQUEST

[DXGKDDIPOWERRUNTIMECONTROLREQUEST](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/d3dkmddi/nc-d3dkmddi-dxgkddipowerruntimecontrolrequest) is already defined by WDDM.

## DXGKDDISETPOWERPSTATE

[DXGKDDISETPOWERPSTATE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

Question: Should this not be implemented by the driver?  Current documentation says this is reserved for system use.


## DXGKDDI_POWERRUNTIMESETDEVICEHANDLE

TODO: Find existing documentation

## DXGKDDI_SETSTABLEPOWERSTATE

TODO: Find existing documentation

## DXGKDDI_NOTIFY_SURPRISE_REMOVAL

[DXGKDDI_NOTIFY_SURPRISE_REMOVAL](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_GETNODEMETADATA

[DXGKDDI_GETNODEMETADATA](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_CALIBRATEGPUCLOCK

[DXGKDDI_CALIBRATEGPUCLOCK](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_FORMATHISTORYBUFFER

[DXGKDDI_FORMATHISTORYBUFFER](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_SETROOTPAGETABLE

[DXGKDDI_SETROOTPAGETABLE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_SETROOTPAGETABLE

[DXGKDDI_SETROOTPAGETABLE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_MAPCPUHOSTAPERTURE

[DXGKDDI_MAPCPUHOSTAPERTURE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_UNMAPCPUHOSTAPERTURE

[DXGKDDI_UNMAPCPUHOSTAPERTURE](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_CREATEPROCESS

[DXGKDDI_CREATEPROCESS](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_DESTROYPROCESS

[DXGKDDI_DESTROYPROCESS](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.

## DXGKDDI_VALIDATEUPDATEALLOCATIONPROPERTY

[DXGKDDI_VALIDATEUPDATEALLOCATIONPROPERTY](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/dxgkddisetpowerpstate) is already defined by WDDM.
