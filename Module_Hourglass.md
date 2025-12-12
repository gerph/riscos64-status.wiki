# Module: Hourglass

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
    title Hourglass development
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

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  76.92% | 100.00% |  71.43% |   0.00% |  73.91% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/hourglass.html)

## Discovered features


* Has background processing
* Has pointer control
* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Can be turned on (default delay) |
| :white_check_mark:      | :white_check_mark:       | Can be turned on (user delay) |
| :white_check_mark:      | :white_check_mark:       | Can be turned off |
| :white_check_mark:      | :white_check_mark:       | Can be smashed to destroy |
| :white_check_mark:      | :white_check_mark:       | Can show percentage values |
| :white_check_mark:      | :white_check_mark:       | Animates |
| :white_check_mark:      | :white_check_mark:       | Restores prior colours |
| :white_check_mark:      | :white_check_mark:       | Restores prior pointer state |
| :white_check_mark:      | :white_check_mark:       | Restores prior colours and state on finalisation |
| :white_check_mark:      | :white_check_mark:       | Uses own colours |
| :black_square_button:      | :black_square_button:       | Can shows 2 LEDs |
| :black_square_button:      | :black_square_button:       | Can shows 4 LEDs |
| :black_square_button:      | :black_square_button:       | Can change its colours |

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*HOff` |
| :white_check_mark:      | :white_check_mark:       | `*HOn` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Hourglass_On` (&406C0) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Off` (&406C1) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Smash` (&406C2) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Start` (&406C3) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Percentage` (&406C4) |
| :black_square_button:      | :black_square_button:       | `Hourglass_LEDs` (&406C5) |
| :black_square_button:      | :black_square_button:       | `Hourglass_Colours` (&406C6) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Error` |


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


* `Hourglass`
* `MessageTrans`


