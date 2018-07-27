# Introduction

# DxgkCodInitialize

```C++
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
