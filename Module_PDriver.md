# Module: PDriver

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
    title PDriver development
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

    section Phase #5
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has services
* Has services fast
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Resourcefs files |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PDriver_Info` (&80140) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetInfo` (&80141) |
| :black_square_button:      | :black_square_button:       | `PDriver_CheckFeatures` (&80142) |
| :black_square_button:      | :black_square_button:       | `PDriver_PageSize` (&80143) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetPageSize` (&80144) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectJob` (&80145) |
| :black_square_button:      | :black_square_button:       | `PDriver_CurrentJob` (&80146) |
| :black_square_button:      | :black_square_button:       | `PDriver_FontSWI` (&80147) |
| :black_square_button:      | :black_square_button:       | `PDriver_EndJob` (&80148) |
| :black_square_button:      | :black_square_button:       | `PDriver_AbortJob` (&80149) |
| :black_square_button:      | :black_square_button:       | `PDriver_Reset` (&8014A) |
| :black_square_button:      | :black_square_button:       | `PDriver_GiveRectangle` (&8014B) |
| :black_square_button:      | :black_square_button:       | `PDriver_DrawPage` (&8014C) |
| :black_square_button:      | :black_square_button:       | `PDriver_GetRectangle` (&8014D) |
| :black_square_button:      | :black_square_button:       | `PDriver_CancelJob` (&8014E) |
| :black_square_button:      | :black_square_button:       | `PDriver_ScreenDump` (&8014F) |
| :black_square_button:      | :black_square_button:       | `PDriver_EnumerateJobs` (&80150) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetPrinter` (&80151) |
| :black_square_button:      | :black_square_button:       | `PDriver_CancelJobWithError` (&80152) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectIllustration` (&80153) |
| :black_square_button:      | :black_square_button:       | `PDriver_InsertIllustration` (&80154) |
| :black_square_button:      | :black_square_button:       | `PDriver_DeclareFont` (&80155) |
| :black_square_button:      | :black_square_button:       | `PDriver_DeclareDriver` (&80156) |
| :black_square_button:      | :black_square_button:       | `PDriver_RemoveDriver` (&80157) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectDriver` (&80158) |
| :black_square_button:      | :black_square_button:       | `PDriver_EnumerateDrivers` (&80159) |
| :black_square_button:      | :black_square_button:       | `PDriver_MiscOp` (&8015A) |
| :black_square_button:      | :black_square_button:       | `PDriver_MiscOpForDriver` (&8015B) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetDriver` (&8015C) |
| :black_square_button:      | :black_square_button:       | `PDriver_JPEGSWI` (&8015D) |
| :black_square_button:      | :black_square_button:       | `PDriver_Command` (&8015E) |
| :black_square_button:      | :black_square_button:       | `PDriver_CurrentRectangle` (&8015F) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetSharedMessagesFile` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarting` |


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
| :black_square_button:      | :black_square_button:       | `Service_PDriverChanged` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `ResourceFS`


