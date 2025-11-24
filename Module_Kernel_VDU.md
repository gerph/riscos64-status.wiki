# Module: Kernel (VDU)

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
    title Kernel:VDU development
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

    section Phase #3
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y

    section Phase #4
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |



## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides the handling for the VDU character
handling. This is a huge area, and there will be many things that will not
be able to be implemented easily. However, basic functionality is all that
will be required for most simple programs to run.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/softvecs.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | VDU characters in VDU 4 call text render |
| :black_square_button:      | :black_square_button:       | VDU characters in VDU 5 call graphics render |
| :black_square_button:      | :black_square_button:       | Default character definitions are set on start |
| :black_square_button:      | :black_square_button:       | `VDU 0` (do nothing) |
| :black_square_button:      | :black_square_button:       | `VDU 1` (Printer write char) |
| :black_square_button:      | :black_square_button:       | `VDU 2` (Printer enable) |
| :black_square_button:      | :black_square_button:       | `VDU 3` (Printer disable) |
| :black_square_button:      | :black_square_button:       | `VDU 4` (Split cursors) |
| :black_square_button:      | :black_square_button:       | `VDU 5` (Join cursors) |
| :black_square_button:      | :black_square_button:       | `VDU 6` (Output enable) |
| :black_square_button:      | :black_square_button:       | `VDU 7` (System bell) |
| :black_square_button:      | :black_square_button:       | `VDU 8` (Write backspace) |
| :black_square_button:      | :black_square_button:       | `VDU 9` (Write horizontal tab) |
| :black_square_button:      | :black_square_button:       | `VDU 10` (Write line feed) |
| :black_square_button:      | :black_square_button:       | `VDU 11` (Write vertical tab) |
| :black_square_button:      | :black_square_button:       | `VDU 12` (Clear text) |
| :black_square_button:      | :black_square_button:       | `VDU 13` (Write carriage return) |
| :black_square_button:      | :black_square_button:       | `VDU 14` (Paged enable) |
| :black_square_button:      | :black_square_button:       | `VDU 15` (Paged disable) |
| :black_square_button:      | :black_square_button:       | `VDU 16` (Clear graphics) |
| :black_square_button:      | :black_square_button:       | `VDU 17` (Set text colour) |
| :black_square_button:      | :black_square_button:       | `VDU 18` (Set graphics colour) |
| :black_square_button:      | :black_square_button:       | `VDU 19` (External palette set) |
| :black_square_button:      | :black_square_button:       | `VDU 20` (Colours reset) |
| :black_square_button:      | :black_square_button:       | `VDU 21` (Output disable) |
| :black_square_button:      | :black_square_button:       | `VDU 22` (Set mode) |
| :black_square_button:      | :black_square_button:       | `VDU 23` (Define...) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 1`        (Cursor flash) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 2`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 3`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 4`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 5`        (ECF pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 6`        (Dot pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 7`        (Text scroll) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 8`        (Text clear) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 9`        (Flash duration) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 10`       (Flash duration) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 11`       (ECF default) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 12`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 13`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 14`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 15`       (ECF simple pattern) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 16`       (Text movement) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 0`    (Set text tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 1`    (Set text tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 2`    (Set graphics tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 3`    (Set graphics tint) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 4`    (ECF interpretation) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 5`    (Text invert) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 6`    (ECF origin) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 17, 7`    (Graphics charsize) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 0`    (Teletext transparency) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 1`    (Teletext updates) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 2`    (Teletext reveal) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 3`    (Teletext black enable) |
| :black_square_button:      | :black_square_button:       | `VDU 23, 18, 16`   (Teletext quality) |
| :black_square_button:      | :black_square_button:       | `VDU 24` (Set graphics window) |
| :black_square_button:      | :black_square_button:       | `VDU 25` (Plot) |
| :black_square_button:      | :black_square_button:       | `VDU 26` (Window reset) |
| :black_square_button:      | :black_square_button:       | `VDU 27` (No op) |
| :black_square_button:      | :black_square_button:       | `VDU 28` (Set text window) |
| :black_square_button:      | :black_square_button:       | `VDU 29` (Origin set) |
| :black_square_button:      | :black_square_button:       | `VDU 30` (Home) |
| :black_square_button:      | :black_square_button:       | `VDU 31` (Set text position) |
| :black_square_button:      | :black_square_button:       | `VDU 127` (Write delete) |
| :black_square_button:      | :black_square_button:       | Teletext operations go to teletext driver |
| :black_square_button:      | :black_square_button:       | Text windowing honoured |
| :black_square_button:      | :black_square_button:       | Character forwards/backwards movement honoured |
| :black_square_button:      | :black_square_button:       | Line forwards/backwards movement honoured |
| :black_square_button:      | :black_square_button:       | Paged line count handled |
| :black_square_button:      | :black_square_button:       | Always trims character to 8-bit |
| :black_square_button:      | :black_square_button:       | Always trims to 8-bit |
| :black_square_button:      | :black_square_button:       | Character destination: disabled |
| :black_square_button:      | :black_square_button:       | Character destination: VDUXV |
| :black_square_button:      | :black_square_button:       | Character destination: Force printer |
| :black_square_button:      | :black_square_button:       | Character destination: Serial |
| :black_square_button:      | :black_square_button:       | Character destination: No spool |
| :black_square_button:      | :black_square_button:       | Cursor flashing |

Note: There are a lot of operations missing here, not least of which:

* Colour selection in different modes.
* Colour selection for borders
* Graphics operations being passed to graphics system (OS_Plot)
* VDU parameters read by OS_ReadVduVariables
* Palettes
* Text state preservation
* Changing destination (*FX2 / 3?)


### Commands


*None*


### SWIs


*None*



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WrchV` |


### Events

*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `VideoV` |


### Events


*None*


### UpCalls


*None*


### Modules


*None*


