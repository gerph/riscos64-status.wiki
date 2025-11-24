# Module: WindowManager (Introspection)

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
    title Wimp:Introspection development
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

    section Phase #2
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y

    section Phase #4
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



The WindowManager provides a few calls for reading information about itself
and the system's configuration. These can largely be implemented before the
functions themselves, providing dummy or error responses.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 0` (Tasks Active) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 1` (Mode) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 2` (Read Sprite Suffix) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 3` (Desktop State) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 4` (Write Direction) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 5` (Current Task) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 6` (Swapping) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 7` (Wimp Version) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 8` (System Font) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 9` (Tool Sprites) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 10` (IconBar) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 11` (App Space Size) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 12` (Messages Debug) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 13` (Memory Debug) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 14` (Translation Tables) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 15` (Iconise Button) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 16` (Base Of Sprites) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 17` (Scroll Pause) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 18` (Task Pollword) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 19` (Base Of Sprites2) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 20` (Special Highlights) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 21` (Text Selections) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 22` (Cursor Colour) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 23` (Drag Move Delay) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 24` (DClick Move Delay) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 25` (Auto-Menu Delays) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 26` (Iconbar Scrolling) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo 27` (Edge Notify Delay) |


### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo` (&400F2) |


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


* `ColourTrans`
* `Font`
