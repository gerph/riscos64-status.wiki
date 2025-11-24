# Module: Econet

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
    title Econet development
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
    ...    : stub_expected         , 1902, 1y

    section Phase #4
    ...    : prototype_expected    , 1903, 1y

```



### Completeness

| Commands | SWIs | Vectors | Events | Uses Services | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/medeco.html)

## Discovered features


* Has background processing
* Has nvram state
* Has services
* Has swis
* Is hardware specific
* Uses console output
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Station` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Econet_CreateReceive` (&40000) |
| :black_square_button:      | :black_square_button:       | `Econet_ExamineReceive` (&40001) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadReceive` (&40002) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonReceive` (&40003) |
| :black_square_button:      | :black_square_button:       | `Econet_WaitForReception` (&40004) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateReceive` (&40005) |
| :black_square_button:      | :black_square_button:       | `Econet_StartTransmit` (&40006) |
| :black_square_button:      | :black_square_button:       | `Econet_PollTransmit` (&40007) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonTransmit` (&40008) |
| :black_square_button:      | :black_square_button:       | `Econet_DoTransmit` (&40009) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadLocalStationAndNet` (&4000A) |
| :black_square_button:      | :black_square_button:       | `Econet_ConvertStatusToString` (&4000B) |
| :black_square_button:      | :black_square_button:       | `Econet_ConvertStatusToError` (&4000C) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadProtection` (&4000D) |
| :black_square_button:      | :black_square_button:       | `Econet_SetProtection` (&4000E) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadStationNumber` (&4000F) |
| :black_square_button:      | :black_square_button:       | `Econet_PrintBanner` (&40010) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadTransportType` (&40011) |
| :black_square_button:      | :black_square_button:       | `Econet_ReleasePort` (&40012) |
| :black_square_button:      | :black_square_button:       | `Econet_AllocatePort` (&40013) |
| :black_square_button:      | :black_square_button:       | `Econet_DeAllocatePort` (&40014) |
| :black_square_button:      | :black_square_button:       | `Econet_ClaimPort` (&40015) |
| :black_square_button:      | :black_square_button:       | `Econet_StartImmediate` (&40016) |
| :black_square_button:      | :black_square_button:       | `Econet_DoImmediate` (&40017) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonAndReadReceive` (&40018) |
| :black_square_button:      | :black_square_button:       | `Econet_Version` (&40019) |
| :black_square_button:      | :black_square_button:       | `Econet_NetworkState` (&4001A) |
| :black_square_button:      | :black_square_button:       | `Econet_PacketSize` (&4001B) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadTransportName` (&4001C) |
| :black_square_button:      | :black_square_button:       | `Econet_InetRxDirect` (&4001D) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateMap` (&4001E) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateTransmit` (&4001F) |
| :black_square_button:      | :black_square_button:       | `Econet_HardwareAddresses` (&40020) |
| :black_square_button:      | :black_square_button:       | `Econet_NetworkParameters` (&40021) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `IrqV` |
| :black_square_button:      | :black_square_button:       | `TickerV` |
| :black_square_button:      | :black_square_button:       | `UKSWIV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Econet_OSProc` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_EconetDying` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_ReAllocatePorts` |
| :black_square_button:      | :black_square_button:       | `Service_ReleaseFIQ` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EconetV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


### UpCalls


*None*


### Modules


* `Econet`
* `MessageTrans`
* `Podule`
* `Portable`


