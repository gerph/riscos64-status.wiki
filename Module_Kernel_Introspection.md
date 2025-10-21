# Module: Kernel (Introspection)

## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the interfaces for reading
information about the OS itself and about hardware.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Byte 0` version |
| :black_square_button:      | :black_square_button:       | `OS_Byte 129, 0, 255` version |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 0` (Configured Screen Size) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 1` (Configured Mode) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 2` (Chips And UniqueID) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 3` (IO Features) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 4` (Ethernet Address) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 5` (Raw Unique ID) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 6` (Kernel Value) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 7` (Last Abort) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 8` (Platform Class) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 9` (ROM Information) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 10` (OS Version) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 11` (Debug Information) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 12` (Read Extended MachineId) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 13` (Validate Key Handler) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 14` (IIC) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 15` (EnumerateFooterEntries) |
| :black_square_button:      | :black_square_button:       | `OS_Memory 6` (Read Physical Table Size) |
| :black_square_button:      | :black_square_button:       | `OS_Memory 7` (Read Physical Table) |
| :black_square_button:      | :black_square_button:       | `OS_Memory 8` (Amounts) |
| :black_square_button:      | :black_square_button:       | `OS_Memory 9` (IO Space) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 0` (code features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 1` (MMU features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 33` (Cache features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 34` (CPU features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 64` (CPU registers) |
| :black_square_button:      | :black_square_button:       | `OS_MemMapInfo` |
| :black_square_button:      | :black_square_button:       | `OS_MemMapEntries` |



### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_ReadMemMapInfo` (&51) |
| :black_square_button:      | :black_square_button:       | `OS_ReadMemMapEntries` (&51) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo` (&58) |
| :black_square_button:      | :black_square_button:       | `OS_Memory` (&68) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures` (&6d) |



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` 0 |
| :black_square_button:      | :black_square_button:       | `ByteV` 129, 0, 255 |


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


