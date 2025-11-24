# Module: BufferManager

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
    title BufferManager development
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

    section Phase #1
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| SWIs | Services | Vectors | Others | Uses Services | Uses Vectors | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  95.00% |   0.00% |  50.00% |  80.00% | 100.00% | 100.00% | 100.00% | 100.00% |  82.86% |




## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/bufferman.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Buffer_Create` (&42940) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Remove` (&42941) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Register` (&42942) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Deregister` (&42943) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_ModifyFlags` (&42944) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_LinkDevice` (&42945) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_UnlinkDevice` (&42946) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_GetInfo` (&42947) |
| :white_check_mark:      | :white_check_mark:       | `Buffer_Threshold` (&42948) |
| :white_check_mark:      | :black_square_button:       | `Buffer_InternalInfo` (&42949) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `CNPV` |
| :white_check_mark:      | :black_square_button:       | `INSV` |
| :white_check_mark:      | :black_square_button:       | `REMV` |


### Events


*None*


### UpCalls


*None*


### Others


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Call device for wakeup |
| :black_square_button:      | :black_square_button:       | Call device for owner change |
| :white_check_mark:      | :white_check_mark:       | System buffer `SerialIn` (1) |
| :white_check_mark:      | :white_check_mark:       | System buffer `SerialOut` (2) |
| :white_check_mark:      | :white_check_mark:       | System buffer `Keyboard` (0) |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `InsertByte`   (0)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `InsertBlock`  (1)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `RemoveByte`   (2)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `RemoveBlock`  (3)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `ExamineByte`  (4)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `ExamineBlock` (5)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `UsedSpace`    (6)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `FreeSpace`    (7)  |
| :white_check_mark:      | :white_check_mark:       | Fast dispatch `PurgeBuffer`  (8)  |
| :black_square_button:      | :black_square_button:       | Fast dispatch `NextBlock`    (9)  |


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_BufferStarting` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `UpCallV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Event_InputFull` |
| :white_check_mark:      | :white_check_mark:       | `Event_OutputEmpty` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `UpCall_BufferEmptying` |
| :white_check_mark:      | :white_check_mark:       | `UpCall_BufferFilling` |


### Modules


* `MessageTrans`


