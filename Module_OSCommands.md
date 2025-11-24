# Module: OSCommands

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
    title OSCommands development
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

| Commands | Uses Services | TOTAL |
| --- | --- | --- |
|  50.00% |   0.00% |  42.42% |



## Discovered features


* Has argument parsing
* Has kernel collusion
* Has nvram state
* Sets variables
* Uses console output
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
| :black_square_button:      | :black_square_button:       | `*Help Break` |
| :black_square_button:      | :black_square_button:       | `*ChangeDynamicArea` |
| :black_square_button:      | :black_square_button:       | `*Help Commands` |
| :black_square_button:      | :black_square_button:       | `*Configure` |
| :white_check_mark:      | :white_check_mark:       | `*Echo` |
| :white_check_mark:      | :white_check_mark:       | `*Error` |
| :white_check_mark:      | :white_check_mark:       | `*FX` |
| :black_square_button:      | :black_square_button:       | `*FileCommands` |
| :black_square_button:      | :black_square_button:       | `*GO` |
| :black_square_button:      | :black_square_button:       | `*GOS` |
| :black_square_button:      | :black_square_button:       | `*Help` |
| :white_check_mark:      | :white_check_mark:       | `*IF` |
| :black_square_button:      | :black_square_button:       | `*Ignore` |
| :white_check_mark:      | :white_check_mark:       | `*Key` |
| :black_square_button:      | :black_square_button:       | `*Help PowerOn` |
| :white_check_mark:      | :white_check_mark:       | `*Quit` |
| :black_square_button:      | :black_square_button:       | `*Help Reset` |
| :white_check_mark:      | :white_check_mark:       | `*Set` |
| :white_check_mark:      | :white_check_mark:       | `*SetEval` |
| :white_check_mark:      | :white_check_mark:       | `*SetMacro` |
| :white_check_mark:      | :white_check_mark:       | `*SetEvalMacro` (optionally) |
| :black_square_button:      | :black_square_button:       | `*Shadow` |
| :white_check_mark:      | :white_check_mark:       | `*Show` |
| :black_square_button:      | :black_square_button:       | `*Status` |
| :black_square_button:      | :black_square_button:       | `*Help Syntax` |
| :white_check_mark:      | :white_check_mark:       | `*TV` |
| :white_check_mark:      | :white_check_mark:       | `*Time` |
| :white_check_mark:      | :white_check_mark:       | `*Unset` |


### SWIs


*None*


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
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_Help` |
| :black_square_button:      | :black_square_button:       | `Service_HelpQuery` |
| :black_square_button:      | :black_square_button:       | `Service_UKConfig` |
| :black_square_button:      | :black_square_button:       | `Service_UKStatus` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


