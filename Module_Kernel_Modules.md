# Module: Kernel (Modules)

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
    title Kernel:Modules development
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
    ✔      : stub              , 1902, 1y

    section Phase #2
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y

    section Phase #3
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   5.00% |   0.00% |   0.00% |   2.99% |



## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the handling of modules.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Module header parsing |
| :black_square_button:      | :black_square_button:       | Module architecture flag |
| :white_check_mark:      | :white_check_mark:       | Reject invalid header |
| :black_square_button:      | :black_square_button:       | Reject invalid architecture |
| :black_square_button:      | :black_square_button:       | Initialisation entry |
| :black_square_button:      | :black_square_button:       | Initialisation with hardware address |
| :black_square_button:      | :black_square_button:       | Start entry |
| :black_square_button:      | :black_square_button:       | Finalisation entry |
| :black_square_button:      | :black_square_button:       | Boot initialisation |
| :black_square_button:      | :black_square_button:       | Early init modules |
| :black_square_button:      | :black_square_button:       | Private word free on finalisation |
| :black_square_button:      | :black_square_button:       | Service entry |
| :black_square_button:      | :black_square_button:       | Service fast entry point |
| :black_square_button:      | :black_square_button:       | Service fast entry point (indexed) |
| :black_square_button:      | :black_square_button:       | Command table recognised (not parsed; see CLIV) |
| :black_square_button:      | :black_square_button:       | SWI entry/table (not called; see Kernel:SWIs) |
| :black_square_button:      | :black_square_button:       | Messages file recognised (not used; see CLIV) |
| :black_square_button:      | :black_square_button:       | Module postfix name |
| :black_square_button:      | :black_square_button:       | Multiple instantiation |
| :black_square_button:      | :black_square_button:       | Preferred instance |
| :black_square_button:      | :black_square_button:       | Private zero-init workspace in extension block |
| :black_square_button:      | :black_square_button:       | Module information |
| :black_square_button:      | :black_square_button:       | Module enumeration |
| :black_square_button:      | :black_square_button:       | Module load |
| :black_square_button:      | :black_square_button:       | Module load replaces existing module |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus initialised |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus finalised |
| :black_square_button:      | :black_square_button:       | Service_ModuleStatus preferred instance |
| :black_square_button:      | :black_square_button:       | Module allocations DA |
| :black_square_button:      | :black_square_button:       | Module area DA |
| :black_square_button:      | :black_square_button:       | Module allocation for module |
| :black_square_button:      | :black_square_button:       | Module allocation for module zeroinit |
| :black_square_button:      | :black_square_button:       | Podule chunk enumeration |
| :black_square_button:      | :black_square_button:       | ROM modules list |
| :black_square_button:      | :black_square_button:       | Initialisation of only latest ROM resident versions |
| :black_square_button:      | :black_square_button:       | Compressed modules |
| :black_square_button:      | :black_square_button:       | Heap: describe |
| :black_square_button:      | :black_square_button:       | Heap: claim |
| :black_square_button:      | :black_square_button:       | Heap: free |
| :black_square_button:      | :black_square_button:       | Heap: extend |


Note: There are many other features that should be handled.


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Module` (&1e) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 0  (Run) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 1  (Load) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 2  (Enter) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 3  (ReInit) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 4  (Delete) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 5  (RMADesc) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 6  (Claim) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 7  (Free) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 8  (Tidy) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 9  (Clear) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 10 (AddArea) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 11 (CopyArea) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 12 (GetNames) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 13 (ExtendBlock) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 14 (NewIncarnation) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 15 (RenameIncarnation) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 16 (MakePreferred) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 17 (AddPoduleModule) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 18 (LookupName) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 19 (EnumerateROM_Modules) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 20 (EnumerateROM_ModulesWithInfo) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 21 (ROMLoad) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 22 (GetNamesWithPrivateWord) |
| :black_square_button:      | :black_square_button:       | `OS_Module` 23 (UnplugInsertModule) |



### Services

*None*


### Vectors


*None*


### Events

*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModuleStatus` |
| :black_square_button:      | :black_square_button:       | `Service_UKCompression` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


*None*


