# Module: VideoSW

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
    title VideoSW development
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

    section Phase #2
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Vectors | TOTAL |
| --- | --- | --- |
|   0.00% |  50.00% |   2.38% |



## Discovered features


*None*

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Text character caching |
| :black_square_button:      | :black_square_button:       | Text rendering |
| :black_square_button:      | :black_square_button:       | Text box clear |
| :black_square_button:      | :black_square_button:       | Text cursor rendering |
| :black_square_button:      | :black_square_button:       | Graphics base change |
| :black_square_button:      | :black_square_button:       | Graphics rectangle |
| :black_square_button:      | :black_square_button:       | Graphics triangle |
| :black_square_button:      | :black_square_button:       | Graphics parallelogram |
| :black_square_button:      | :black_square_button:       | Graphics block copy |
| :black_square_button:      | :black_square_button:       | Graphics circle outline |
| :black_square_button:      | :black_square_button:       | Graphics circle fill |
| :black_square_button:      | :black_square_button:       | Graphics circle arc |
| :black_square_button:      | :black_square_button:       | Graphics circle segment |
| :black_square_button:      | :black_square_button:       | Graphics circle sector |
| :black_square_button:      | :black_square_button:       | Graphics ellipse outline |
| :black_square_button:      | :black_square_button:       | Graphics ellipse fill |
| :black_square_button:      | :black_square_button:       | Graphics fill right |
| :black_square_button:      | :black_square_button:       | Graphics fill left/right |
| :black_square_button:      | :black_square_button:       | Graphics flood fill |
| :black_square_button:      | :black_square_button:       | Graphics poly-HLine |


### Commands


*None*


### SWIs


*None*


### Services


*None*


### Vectors

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `VideoV` |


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


*None*


