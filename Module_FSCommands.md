# Module: FSCommands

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
    title FSCommands development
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
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Phase #1
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

```



### Completeness

| Commands | TOTAL |
| --- | --- |
|  95.24% |  95.24% |



## Discovered features


* Has argument parsing
* Has file access
* Has kernel collusion
* Has nvram state
* Uses console input
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Append` |
| :white_check_mark:      | :white_check_mark:       | `*Build` |
| :white_check_mark:      | :white_check_mark:       | `*Close` |
| :white_check_mark:      | :white_check_mark:       | `*Create` |
| :white_check_mark:      | :white_check_mark:       | `*Delete` |
| :white_check_mark:      | :white_check_mark:       | `*Dump` |
| :white_check_mark:      | :white_check_mark:       | `*Exec` |
| :white_check_mark:      | :white_check_mark:       | `*List` |
| :white_check_mark:      | :white_check_mark:       | `*Load` |
| :black_square_button:      | :black_square_button:       | `*Opt` |
| :white_check_mark:      | :white_check_mark:       | `*Print` |
| :white_check_mark:      | :white_check_mark:       | `*Remove` |
| :white_check_mark:      | :white_check_mark:       | `*Save` |
| :white_check_mark:      | :white_check_mark:       | `*Spool` |
| :white_check_mark:      | :white_check_mark:       | `*SpoolOn` |
| :white_check_mark:      | :white_check_mark:       | `*Type` |
| :black_square_button:      | :black_square_button:       | `*Help OpenFiles` |

Additional commands, which were in FileSwitch:

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Cat` |
| :white_check_mark:      | :white_check_mark:       | `*LCat` |
| :white_check_mark:      | :white_check_mark:       | `*Ex` |
| :white_check_mark:      | :white_check_mark:       | `*LEx` |
| :white_check_mark:      | :white_check_mark:       | `*Info` |
| :white_check_mark:      | :white_check_mark:       | `*FileInfo` |
| :white_check_mark:      | :white_check_mark:       | `*Dir` |
| :white_check_mark:      | :white_check_mark:       | `*Back` |
| :white_check_mark:      | :white_check_mark:       | `*Up` |
| :white_check_mark:      | :white_check_mark:       | `*CDir` |
| :white_check_mark:      | :white_check_mark:       | `*URD` |
| :white_check_mark:      | :white_check_mark:       | `*Lib` |
| :white_check_mark:      | :white_check_mark:       | `*SetType` |
| :white_check_mark:      | :white_check_mark:       | `*Run` |
| :white_check_mark:      | :white_check_mark:       | `*Rename` |
| :white_check_mark:      | :white_check_mark:       | `*NoDir` |
| :white_check_mark:      | :white_check_mark:       | `*NoURD` |
| :white_check_mark:      | :white_check_mark:       | `*NoLib` |
| :white_check_mark:      | :white_check_mark:       | `*Access` |
| :white_check_mark:      | :white_check_mark:       | `*Stamp` |
| :white_check_mark:      | :white_check_mark:       | `*Copy` |
| :white_check_mark:      | :white_check_mark:       | `*Count` |
| :white_check_mark:      | :white_check_mark:       | `*Wipe` |
| :white_check_mark:      | :white_check_mark:       | `*EnumDir` |
| :white_check_mark:      | :white_check_mark:       | `*Free` |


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


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


