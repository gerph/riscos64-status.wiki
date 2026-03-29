# Module: Draw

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
    title Draw development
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

| Functionality | SWIs | Services | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |  50.00% |   0.00% |   0.00% |   0.00% |  14.55% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/draw.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Claims vector with R8 return |
| :black_square_button:      | :black_square_button:       | Graphics output |
| :black_square_button:      | :black_square_button:       | Can thicken paths |
| :black_square_button:      | :black_square_button:       | Can flatten paths |
| :black_square_button:      | :black_square_button:       | Can create strokes paths |
| :black_square_button:      | :black_square_button:       | Honours origin |
| :black_square_button:      | :black_square_button:       | Honours graphics window |
| :black_square_button:      | :black_square_button:       | Path: End (0) |
| :black_square_button:      | :black_square_button:       | Path: Close with line (5) |
| :black_square_button:      | :black_square_button:       | Path: Close with gap (4) |
| :black_square_button:      | :black_square_button:       | Path: Move (2) |
| :black_square_button:      | :black_square_button:       | Path: Move (no winding effects) (3) |
| :black_square_button:      | :black_square_button:       | Path: Gap (7) |
| :black_square_button:      | :black_square_button:       | Path: Line (8) |
| :black_square_button:      | :black_square_button:       | Path: Bezier (6) |
| :black_square_button:      | :black_square_button:       | Path: Continuation at new pointer (1) |
| :black_square_button:      | :black_square_button:       | Dotted paths |
| :black_square_button:      | :black_square_button:       | Line cap at start |
| :black_square_button:      | :black_square_button:       | Line cap at end |
| :black_square_button:      | :black_square_button:       | Line cap: Butt |
| :black_square_button:      | :black_square_button:       | Line cap: Round |
| :black_square_button:      | :black_square_button:       | Line cap: Square |
| :black_square_button:      | :black_square_button:       | Line cap: Triangle |
| :black_square_button:      | :black_square_button:       | Join: Mitre |
| :black_square_button:      | :black_square_button:       | Join: Round |
| :black_square_button:      | :black_square_button:       | Join: Bevelled |
| :black_square_button:      | :black_square_button:       | Mitre limit honoured |
| :black_square_button:      | :black_square_button:       | Winding: Even-odd |
| :black_square_button:      | :black_square_button:       | Winding: Non-zero |
| :black_square_button:      | :black_square_button:       | Winding: Positive |
| :black_square_button:      | :black_square_button:       | Winding: Negative |
| :black_square_button:      | :black_square_button:       | Fill non-boundary exterior |
| :black_square_button:      | :black_square_button:       | Fill boundary exterior |
| :black_square_button:      | :black_square_button:       | Fill non-boundary interior |
| :black_square_button:      | :black_square_button:       | Fill boundary interior |
| :black_square_button:      | :black_square_button:       | Matrix transform |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Draw_ProcessPath` (&40700) |
| :black_square_button:      | :black_square_button:       | `Draw_ProcessPathFP` (&40701) |
| :white_check_mark:      | :white_check_mark:       | `Draw_Fill` (&40702) |
| :black_square_button:      | :black_square_button:       | `Draw_FillFP` (&40703) |
| :white_check_mark:      | :white_check_mark:       | `Draw_Stroke` (&40704) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeFP` (&40705) |
| :white_check_mark:      | :white_check_mark:       | `Draw_StrokePath` (&40706) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokePathFP` (&40707) |
| :white_check_mark:      | :white_check_mark:       | `Draw_FlattenPath` (&40708) |
| :black_square_button:      | :black_square_button:       | `Draw_FlattenPathFP` (&40709) |
| :white_check_mark:      | :white_check_mark:       | `Draw_TransformPath` (&4070A) |
| :black_square_button:      | :black_square_button:       | `Draw_TransformPathFP` (&4070B) |
| :white_check_mark:      | :white_check_mark:       | `Draw_FillClipped` (&4070C) |
| :black_square_button:      | :black_square_button:       | `Draw_FillClippedFP` (&4070D) |
| :white_check_mark:      | :white_check_mark:       | `Draw_StrokeClipped` (&4070E) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeClippedFP` (&4070F) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DrawV` |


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
| :black_square_button:      | :black_square_button:       | `DrawV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


