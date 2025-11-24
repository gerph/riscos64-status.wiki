# Module: FileCore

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
    title FileCore development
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

    section Phase #3
    ...    : investigate_expected  , 1901, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/filecorenew.html)

## Discovered features


* Has background processing
* Has disc access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Disc layouts |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Backup` |
| :black_square_button:      | :black_square_button:       | `*Bye` |
| :black_square_button:      | :black_square_button:       | `*CheckMap` |
| :black_square_button:      | :black_square_button:       | `*Compact` |
| :black_square_button:      | :black_square_button:       | `*Defect` |
| :black_square_button:      | :black_square_button:       | `*Dismount` |
| :black_square_button:      | :black_square_button:       | `*Drive` |
| :black_square_button:      | :black_square_button:       | `*Free` |
| :black_square_button:      | :black_square_button:       | `*Map` |
| :black_square_button:      | :black_square_button:       | `*Mount` |
| :black_square_button:      | :black_square_button:       | `*NameDisc` |
| :black_square_button:      | :black_square_button:       | `*NameDisk` |
| :black_square_button:      | :black_square_button:       | `*Verify` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FileCore_DiscOp` (&40540) |
| :black_square_button:      | :black_square_button:       | `FileCore_Create` (&40541) |
| :black_square_button:      | :black_square_button:       | `FileCore_Drives` (&40542) |
| :black_square_button:      | :black_square_button:       | `FileCore_FreeSpace` (&40543) |
| :black_square_button:      | :black_square_button:       | `FileCore_FloppyStructure` (&40544) |
| :black_square_button:      | :black_square_button:       | `FileCore_DescribeDisc` (&40545) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscardReadSectorsCache` (&40546) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscFormat` (&40547) |
| :black_square_button:      | :black_square_button:       | `FileCore_LayoutStructure` (&40548) |
| :black_square_button:      | :black_square_button:       | `FileCore_MiscOp` (&40549) |
| :black_square_button:      | :black_square_button:       | `FileCore_SectorOp` (&4054A) |
| :black_square_button:      | :black_square_button:       | `FileCore_FreeSpace64` (&4054B) |
| :black_square_button:      | :black_square_button:       | `FileCore_DiscOp64` (&4054C) |
| :black_square_button:      | :black_square_button:       | `FileCore_Features` (&4054D) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_DisplayFormatHelp` |
| :black_square_button:      | :black_square_button:       | `Service_EnumerateFormats` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyDisc` |
| :black_square_button:      | :black_square_button:       | `Service_IdentifyFormat` |
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `TickerV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_ReleaseFIQ` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


### Modules


* `FileCore`
* `FSLock`
* `MessageTrans`
* `Territory`
* `Wimp`


