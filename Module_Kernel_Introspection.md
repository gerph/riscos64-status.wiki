# Module: Kernel (Introspection)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:Introspection | ROM modules | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-kernel-introspection) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_Introspection](https://ro64status.riscos.online/Module_Kernel_Introspection-01-403e404b92deac4a.png)



### Completeness

| Functionality | SWIs | Vectors | TOTAL |
| --- | --- | --- | --- |
|  40.18% | 100.00% |  50.00% |  45.24% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the interfaces for reading
information about the OS itself and about hardware.

Providing stub implementation functions for the different interfaces
will allow us to get a simple implementation provisioned, and then
expanded as we have more of the system that we can read information from.

The expectation is that there will be both command line versions of the
implementation that can be used for testing, and a fake module which
implements the equivalent of the `OS_*` SWI calls.
This should mean that the subsequent integration to create the Kernel
itself just has to hook the defined SWIs into the existing code. Or
that the code can be hooked into the existing Kernel.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `OS_Byte 0` version |
| :white_check_mark:      | :black_square_button:       | `OS_Byte 129, 0, 255` version |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 0` (Configured Screen Size) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 0` (Configured Screen Size) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 1` (Configured Mode) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 1` (Configured Mode) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 2` (Chips And UniqueID) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 2` (Chips And UniqueID) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 3` (IO Features) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 3` (IO Features) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 4` (Ethernet Address) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 4` (Ethernet Address) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 5` (Raw Unique ID) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 5` (Raw Unique ID) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 6` (Kernel Value) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 6` (Kernel Value) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 7` (Last Abort) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 7` (Last Abort) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 8` (Platform Class) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 8` (Platform Class) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 9` (ROM Information) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 9` (ROM Information) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 10` (OS Version) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 10` (OS Version) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo 11` (Debug Information) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 11` (Debug Information) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 12` (Read Extended MachineId) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 12` (Read Extended MachineId) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 13` (Validate Key Handler) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 13` (Validate Key Handler) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 14` (IIC) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 14` (IIC) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 15` (EnumerateFooterEntries) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 15` (EnumerateFooterEntries) |
| :white_check_mark:      | :white_check_mark:       | `OS_Memory 6` (Read Physical Table Size) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 6` (Read Physical Table Size) |
| :white_check_mark:      | :white_check_mark:       | `OS_Memory 7` (Read Physical Table) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 7` (Read Physical Table) |
| :white_check_mark:      | :white_check_mark:       | `OS_Memory 8` (Amounts) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 8` (Amounts) |
| :white_check_mark:      | :white_check_mark:       | `OS_Memory 9` (IO Space) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 9` (IO Space) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 0` (code features) stub |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 0` (code features) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 1` (MMU features) stub |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 1` (MMU features) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 33` (Cache features) stub |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 33` (Cache features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 34` (CPU features) stub |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 34` (CPU features) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 64` (CPU registers) stub |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 64` (CPU registers) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadMemMapInfo` stub |
| :black_square_button:      | :black_square_button:       | `OS_ReadMemMapInfo` |
| :white_check_mark:      | :black_square_button:       | `OS_ReadMemMapEntries` stub |
| :black_square_button:      | :black_square_button:       | `OS_ReadMemMapEntries` |



### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `OS_ReadMemMapInfo` (&51) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadMemMapEntries` (&51) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadSysInfo` (&58) |
| :white_check_mark:      | :white_check_mark:       | `OS_Memory` (&68) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures` (&6d) |



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ByteV` 0 |
| :white_check_mark:      | :black_square_button:       | `ByteV` 129, 0, 255 |


### Events

*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


*None*


