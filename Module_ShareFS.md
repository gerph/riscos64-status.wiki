# Module: ShareFS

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
    title ShareFS development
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

    section Phase #4
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Events | Uses Services | Uses Vectors | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has background processing
* Has directory access
* Has file access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Is desktop application
* Sets variables
* Uses internet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filer icon |
| :white_check_mark:      | :black_square_button:       | Filesystem |
| :white_check_mark:      | :black_square_button:       | Freeway resources |
| :white_check_mark:      | :black_square_button:       | Internet service |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Configure ShareBoot` |
| :white_check_mark:      | :black_square_button:       | `*Desktop_ShareFSFiler` |
| :white_check_mark:      | :black_square_button:       | `*Dismount` |
| :white_check_mark:      | :black_square_button:       | `*Free` |
| :white_check_mark:      | :black_square_button:       | `*Share` |
| :white_check_mark:      | :black_square_button:       | `*ShareFS` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSCache` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSCacheType` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSIcon` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSLogoff` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSLogon` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSWindow` |
| :white_check_mark:      | :black_square_button:       | `*Shares` |
| :white_check_mark:      | :black_square_button:       | `*UnShare` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ShareFS_CreateShare` (&47AC0) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_StopShare` (&47AC1) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_EnumerateShares` (&47AC2) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_IdentifyShare` (&47AC3) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DiscDismounted` |
| :white_check_mark:      | :black_square_button:       | `Service_FSRedeclare` |
| :white_check_mark:      | :black_square_button:       | `Service_FilerDying` |
| :white_check_mark:      | :black_square_button:       | `Service_FreewayStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_FreewayTerminating` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_PostInit` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartFiler` |
| :white_check_mark:      | :black_square_button:       | `Service_StartedFiler` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `EventV` |
| :white_check_mark:      | :black_square_button:       | `UpCallV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_Internet` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_RemoteFSExport` |
| :white_check_mark:      | :black_square_button:       | `Service_RemoteFSVolume` |
| :white_check_mark:      | :black_square_button:       | `Service_ShareDStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ShareDTerminating` |
| :white_check_mark:      | :black_square_button:       | `Service_Sharing` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `EconetV` |


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `UpCall_MediaNotKnown` |
| :white_check_mark:      | :black_square_button:       | `UpCall_MediaSearchEnd` |
| :white_check_mark:      | :black_square_button:       | `UpCall_ModifyingFile` |


### Modules


* `Free`
* `Freeway`
* `Hourglass`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Socket`
* `Wimp`


