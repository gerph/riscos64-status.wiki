# Module: NetI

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
    title NetI development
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

    section Phase #2
    ...    : investigate_expected  , 1901, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
* Uses internet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Internet service |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*AddMap` |
| :white_check_mark:      | :black_square_button:       | `*Configure NetIAutoMap` |
| :white_check_mark:      | :black_square_button:       | `*DelMap` |
| :white_check_mark:      | :black_square_button:       | `*NetMap` |
| :white_check_mark:      | :black_square_button:       | `*NetProbe` |
| :white_check_mark:      | :black_square_button:       | `*NetStat` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Econet_CreateReceive` (&40000) |
| :white_check_mark:      | :black_square_button:       | `Econet_ExamineReceive` (&40001) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadReceive` (&40002) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonReceive` (&40003) |
| :white_check_mark:      | :black_square_button:       | `Econet_WaitForReception` (&40004) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateReceive` (&40005) |
| :white_check_mark:      | :black_square_button:       | `Econet_StartTransmit` (&40006) |
| :white_check_mark:      | :black_square_button:       | `Econet_PollTransmit` (&40007) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonTransmit` (&40008) |
| :white_check_mark:      | :black_square_button:       | `Econet_DoTransmit` (&40009) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadLocalStationAndNet` (&4000A) |
| :white_check_mark:      | :black_square_button:       | `Econet_ConvertStatusToString` (&4000B) |
| :white_check_mark:      | :black_square_button:       | `Econet_ConvertStatusToError` (&4000C) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadProtection` (&4000D) |
| :white_check_mark:      | :black_square_button:       | `Econet_SetProtection` (&4000E) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadStationNumber` (&4000F) |
| :white_check_mark:      | :black_square_button:       | `Econet_PrintBanner` (&40010) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadTransportType` (&40011) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReleasePort` (&40012) |
| :white_check_mark:      | :black_square_button:       | `Econet_AllocatePort` (&40013) |
| :white_check_mark:      | :black_square_button:       | `Econet_DeAllocatePort` (&40014) |
| :white_check_mark:      | :black_square_button:       | `Econet_ClaimPort` (&40015) |
| :white_check_mark:      | :black_square_button:       | `Econet_StartImmediate` (&40016) |
| :white_check_mark:      | :black_square_button:       | `Econet_DoImmediate` (&40017) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonAndReadReceive` (&40018) |
| :white_check_mark:      | :black_square_button:       | `Econet_Version` (&40019) |
| :white_check_mark:      | :black_square_button:       | `Econet_NetworkState` (&4001A) |
| :white_check_mark:      | :black_square_button:       | `Econet_PacketSize` (&4001B) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadTransportName` (&4001C) |
| :white_check_mark:      | :black_square_button:       | `Econet_InetRxDirect` (&4001D) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateMap` (&4001E) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateTransmit` (&4001F) |
| :white_check_mark:      | :black_square_button:       | `Econet_HardwareAddresses` (&40020) |
| :white_check_mark:      | :black_square_button:       | `Econet_NetworkParameters` (&40021) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_EconetDying` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `Socket`


