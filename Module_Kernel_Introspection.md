# Module: Kernel (Introspection)

## Development status

```mermaid
---
    # Frontmatter config, YAML comments
    displayMode: compact
    config:
        theme: forest
        themeCSS: |
            #automated { fill: #903498; }
            #automated_started { fill: #903498; opacity: 72%; }
            #automated_expected { fill: #903498; opacity: 72%; }
            #automated_none { fill: #903498; opacity: 33%; }
            #automated_expected-text { fill: none; }
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_expected { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%; }
            #built_expected-text { fill: none; }
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_expected { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%; }
            #complete_expected-text { fill: none; }
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_expected { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%; }
            #functional_expected-text { fill: none; }
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_expected { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%; }
            #internals_expected-text { fill: none; }
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_expected { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%; }
            #investigate_expected-text { fill: none; }
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_expected { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%; }
            #prototype_expected-text { fill: none; }
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_expected { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%; }
            #stub_expected-text { fill: none; }
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_expected { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%; }
            #tested_expected-text { fill: none; }

            .grid text { text-anchor: start !important;}
            g text.sectionTitle:first-child { font-style: italic; }
            #heading { rx: 0px; stroke: #487e3a; stroke-width: 1px; }

            .section0 { fill: #ffffff }
        gantt:
            useWidth: 800
            rightPadding: 0
            leftPadding: 150
            topAxis: true  #false
            numberSectionStyles: 2
---
gantt
    title Kernel:Introspection development
    dateFormat YYYY
    axisFormat  
    tickInterval 12month

    section Phase / Status
    Investigate         : investigate,      1901, 1y
    Stub                : stub,             1902, 1y
    Prototype           : prototype,        1903, 1y
    Built               : built,            1904, 1y
    Internals           : internals,        1905, 1y
    Functional          : functional,       1906, 1y
    Complete            : complete,         1907, 1y
    Tested              : tested,           1908, 1y
    Automated           : automated,        1909, 1y


    section Current status
    ✔      : investigate       , 1901, 1y

    section Phase #2
    ✔      : investigate       , 1901, 1y
    ...    : stub_expected         , 1902, 1y

    section Phase #4
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | Vectors | TOTAL |
| --- | --- | --- | --- |
|  25.00% | 100.00% |  50.00% |  31.75% |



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
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 0` (Configured Screen Size) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 0` (Configured Screen Size) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 1` (Configured Mode) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 1` (Configured Mode) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 2` (Chips And UniqueID) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 2` (Chips And UniqueID) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 3` (IO Features) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 3` (IO Features) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 4` (Ethernet Address) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 4` (Ethernet Address) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 5` (Raw Unique ID) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 5` (Raw Unique ID) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 6` (Kernel Value) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 6` (Kernel Value) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 7` (Last Abort) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 7` (Last Abort) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 8` (Platform Class) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 8` (Platform Class) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 9` (ROM Information) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 9` (ROM Information) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 10` (OS Version) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 10` (OS Version) |
| :white_check_mark:      | :black_square_button:       | `OS_ReadSysInfo 11` (Debug Information) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 11` (Debug Information) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 12` (Read Extended MachineId) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 12` (Read Extended MachineId) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 13` (Validate Key Handler) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 13` (Validate Key Handler) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 14` (IIC) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 14` (IIC) |
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 15` (EnumerateFooterEntries) stub|
| :black_square_button:      | :black_square_button:       | `OS_ReadSysInfo 15` (EnumerateFooterEntries) |
| :white_check_mark:      | :black_square_button:       | `OS_Memory 6` (Read Physical Table Size) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 6` (Read Physical Table Size) |
| :white_check_mark:      | :black_square_button:       | `OS_Memory 7` (Read Physical Table) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 7` (Read Physical Table) |
| :white_check_mark:      | :black_square_button:       | `OS_Memory 8` (Amounts) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 8` (Amounts) |
| :white_check_mark:      | :black_square_button:       | `OS_Memory 9` (IO Space) stub |
| :black_square_button:      | :black_square_button:       | `OS_Memory 9` (IO Space) |
| :white_check_mark:      | :white_check_mark:       | `OS_PlatformFeatures 0` (code features) stub |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 0` (code features) |
| :black_square_button:      | :black_square_button:       | `OS_PlatformFeatures 1` (MMU features) stub |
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


