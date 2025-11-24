# Module: VideoTTX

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
    title VideoTTX development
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

    section Phase #1
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Vectors | TOTAL |
| --- | --- | --- |
|  46.97% |  50.00% |  47.06% |



## Discovered features


* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Video driver |
| :white_check_mark:      | :black_square_button:       | Supports code &80 (Alphanumeric black) |
| :white_check_mark:      | :black_square_button:       | Supports code &81 (Alphanumeric red) |
| :white_check_mark:      | :black_square_button:       | Supports code &82 (Alphanumeric green) |
| :white_check_mark:      | :black_square_button:       | Supports code &83 (Alphanumeric yellow) |
| :white_check_mark:      | :black_square_button:       | Supports code &84 (Alphanumeric blue) |
| :white_check_mark:      | :black_square_button:       | Supports code &85 (Alphanumeric magenta) |
| :white_check_mark:      | :black_square_button:       | Supports code &86 (Alphanumeric cyan) |
| :white_check_mark:      | :black_square_button:       | Supports code &87 (Alphanumeric white) |
| :white_check_mark:      | :black_square_button:       | Supports code &88 (Flashing content) |
| :white_check_mark:      | :black_square_button:       | Supports code &89 (Steady content) |
| :black_square_button:      | :black_square_button:       | Supports code &8A (End preserve box) |
| :black_square_button:      | :black_square_button:       | Supports code &8B (Start preserve box) |
| :white_check_mark:      | :black_square_button:       | Supports code &8C (Normal height) |
| :white_check_mark:      | :black_square_button:       | Supports code &8D (Double height) |
| :white_check_mark:      | :black_square_button:       | Supports code &90 (Graphics black) |
| :white_check_mark:      | :black_square_button:       | Supports code &91 (Graphics red) |
| :white_check_mark:      | :black_square_button:       | Supports code &92 (Graphics green) |
| :white_check_mark:      | :black_square_button:       | Supports code &93 (Graphics yellow) |
| :white_check_mark:      | :black_square_button:       | Supports code &94 (Graphics blue) |
| :white_check_mark:      | :black_square_button:       | Supports code &95 (Graphics magenta) |
| :white_check_mark:      | :black_square_button:       | Supports code &96 (Graphics cyan) |
| :white_check_mark:      | :black_square_button:       | Supports code &97 (Graphics white) |
| :white_check_mark:      | :black_square_button:       | Supports code &98 (Conceal content) |
| :white_check_mark:      | :black_square_button:       | Supports code &99 (Contiguous graphics) |
| :white_check_mark:      | :black_square_button:       | Supports code &9A (Separated graphics) |
| :white_check_mark:      | :black_square_button:       | Supports code &9C (Black background) |
| :white_check_mark:      | :black_square_button:       | Supports code &9D (Set background colour) |
| :white_check_mark:      | :black_square_button:       | Supports code &9E (Hold graphics character) |
| :white_check_mark:      | :black_square_button:       | Supports code &9F (Release graphics character) |
| :white_check_mark:      | :black_square_button:       | Supports conceal/reveal |
| :white_check_mark:      | :black_square_button:       | High resolution text |
| :white_check_mark:      | :black_square_button:       | Supports reading character from screen |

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


* `ColourTrans`
* `Font`
* `MessageTrans`
* `SharedCLibrary`


