# Module: NetFS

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
    title NetFS development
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
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y

    section Phase #4
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Events | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/netfs.html)

## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Cli extension |
| :black_square_button:      | :black_square_button:       | Econet service |
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*AddFS` |
| :black_square_button:      | :black_square_button:       | `*Bye` |
| :black_square_button:      | :black_square_button:       | `*Configure FS` |
| :black_square_button:      | :black_square_button:       | `*Configure Lib` |
| :black_square_button:      | :black_square_button:       | `*FS` |
| :black_square_button:      | :black_square_button:       | `*Free` |
| :black_square_button:      | :black_square_button:       | `*ListFS` |
| :black_square_button:      | :black_square_button:       | `*Logon` |
| :black_square_button:      | :black_square_button:       | `*Mount` |
| :black_square_button:      | :black_square_button:       | `*Net` |
| :black_square_button:      | :black_square_button:       | `*Pass` |
| :black_square_button:      | :black_square_button:       | `*SDisc` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSNumber` (&40040) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSNumber` (&40041) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSName` (&40042) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSName` (&40043) |
| :black_square_button:      | :black_square_button:       | `NetFS_4` (&40044) |
| :black_square_button:      | :black_square_button:       | `NetFS_5` (&40045) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSTimeouts` (&40046) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSTimeouts` (&40047) |
| :black_square_button:      | :black_square_button:       | `NetFS_DoFSOp` (&40048) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFSList` (&40049) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFS` (&4004A) |
| :black_square_button:      | :black_square_button:       | `NetFS_ConvertDate` (&4004B) |
| :black_square_button:      | :black_square_button:       | `NetFS_DoFSOpToGivenFS` (&4004C) |
| :black_square_button:      | :black_square_button:       | `NetFS_UpdateFSList` (&4004D) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFSContexts` (&4004E) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadUserId` (&4004F) |
| :black_square_button:      | :black_square_button:       | `NetFS_GetObjectUID` (&40050) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnableCache` (&40051) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_EconetDying` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |
| :black_square_button:      | :black_square_button:       | `Service_UKCommand` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Econet_Rx` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |
| :black_square_button:      | :black_square_button:       | `Service_NetFS` |
| :black_square_button:      | :black_square_button:       | `Service_NetFSDying` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EconetV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `Econet`
* `MessageTrans`
* `NetFS`
* `Territory`


