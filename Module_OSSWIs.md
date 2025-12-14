# Module: OSSWIs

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
    title OSSWIs development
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

    section Phase #3
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  22.22% |  22.22% |  22.22% |



## Discovered features


* Has kernel collusion
* Uses console output
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Confirm` handles keyboard |
| :black_square_button:      | :black_square_button:       | `OS_Confirm` handles mouse |
| :black_square_button:      | :black_square_button:       | `OS_Confirm` uses pointer |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles cardinals |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles integers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles cardinal pointers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles integer pointers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles strings insensitively |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` handles strings insensitively (using locale) |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles strings sensitively |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` handles arbitrary comparison functions |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` constructs object array and sorts|
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort32` constructs object array |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort32` sorts object array |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` wraps text |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` handles hard space |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` uses current window width |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` handles parameter string |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` handles user dictionaries |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` uses MOS dictionary |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` can read MOS dictionary |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` can read MOS dictionary |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` handles named switches |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` A flag (always supplied) |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` K flag (keyword must be given) |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` E flag (evaluate expression) |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` S flag (boolean switch) |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` G flag (GSTrans) |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` handles quoted strings |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs` handles `%<number>` |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs` handles `%*<number>` |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs` appended unused arguments |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs` handles quoted strings |
| :white_check_mark:      | :white_check_mark:       | `OS_CRC` calculates correct checksums compared to Classic |
| :black_square_button:      | :black_square_button:       | `OS_CRC` handles positive increments other than 1 |
| :black_square_button:      | :black_square_button:       | `OS_CRC` handles negative increments |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Confirm` |
| :white_check_mark:      | :white_check_mark:       | `OS_CRC` |
| :arrow_forward:      | :arrow_forward:       | `OS_HeapSort` |
| :arrow_forward:      | :arrow_forward:       | `OS_HeapSort32` |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` |
| :black_square_button:      | :black_square_button:       | `OS_ReadArgs` |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs` |
| :black_square_button:      | :black_square_button:       | `OS_SubstituteArgs32` |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadRAMFSLimits` |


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


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Wimp`


