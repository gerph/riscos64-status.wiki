# Module: Zipper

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
    title Zipper development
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

    section Phase #6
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
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipOpen` (&559C0) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipClose` (&559C1) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipInfo` (&559C2) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipEnumerate` (&559C3) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileInfo` (&559C4) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileOpen` (&559C5) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileClose` (&559C6) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileRead` (&559C7) |
| :white_check_mark:      | :black_square_button:       | `Zipper_UnZipFileEOF` (&559C8) |
| :white_check_mark:      | :black_square_button:       | `Zipper_9` (&559C9) |
| :white_check_mark:      | :black_square_button:       | `Zipper_10` (&559CA) |
| :white_check_mark:      | :black_square_button:       | `Zipper_11` (&559CB) |
| :white_check_mark:      | :black_square_button:       | `Zipper_12` (&559CC) |
| :white_check_mark:      | :black_square_button:       | `Zipper_13` (&559CD) |
| :white_check_mark:      | :black_square_button:       | `Zipper_14` (&559CE) |
| :white_check_mark:      | :black_square_button:       | `Zipper_15` (&559CF) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipOpen` (&559D0) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipClose` (&559D1) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileOpen` (&559D2) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileClose` (&559D3) |
| :white_check_mark:      | :black_square_button:       | `Zipper_ZipFileWrite` (&559D4) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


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
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `MimeMap`
* `SharedCLibrary`
* `Territory`
* `ZLib`


