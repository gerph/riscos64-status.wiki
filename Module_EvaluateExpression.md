# Module: EvaluateExpression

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
    title EvaluateExpression development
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

    section Phase #1
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section Phase #2
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | TOTAL |
| --- | --- | --- | --- |
|   0.00% | 100.00% | 100.00% |   4.76% |



## Summary

The EvaluateExpression module provides the interface for expression processing,
used by `OS_EvaluateExpression`.

The expectation is that there will be both command line versions of the
implementation that can be used for testing, and a module which
implements the equivalent of the `OS_EvaluateExpression` SWI calls.

## Discovered features


* Has kernel collusion
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Expands variables |
| :black_square_button:      | :black_square_button:       | Operates on strings |
| :black_square_button:      | :black_square_button:       | Operates on numbers |
| :black_square_button:      | :black_square_button:       | Returns strings |
| :black_square_button:      | :black_square_button:       | Returns numbers |
| :black_square_button:      | :black_square_button:       | Precedence honoured |
| :black_square_button:      | :black_square_button:       | `(` expressions |
| :black_square_button:      | :black_square_button:       | `(` mismatch reported |
| :black_square_button:      | :black_square_button:       | `*` multiply|
| :black_square_button:      | :black_square_button:       | `/` division |
| :black_square_button:      | :black_square_button:       | `MOD` modulo |
| :black_square_button:      | :black_square_button:       | `+` as unary operator |
| :black_square_button:      | :black_square_button:       | `-` as unary operator |
| :black_square_button:      | :black_square_button:       | `+` as binary operator |
| :black_square_button:      | :black_square_button:       | `-` as binary operator |
| :black_square_button:      | :black_square_button:       | `<=` comparison |
| :black_square_button:      | :black_square_button:       | `>=` comparison |
| :black_square_button:      | :black_square_button:       | `=` comparison |
| :black_square_button:      | :black_square_button:       | `<>` comparison |
| :black_square_button:      | :black_square_button:       | `<` comparison |
| :black_square_button:      | :black_square_button:       | `>` comparison |
| :black_square_button:      | :black_square_button:       | `<<` shift |
| :black_square_button:      | :black_square_button:       | `>>>` shift |
| :black_square_button:      | :black_square_button:       | `>>` shift |
| :black_square_button:      | :black_square_button:       | `STR` conversion |
| :black_square_button:      | :black_square_button:       | `VAL` conversion |
| :black_square_button:      | :black_square_button:       | `RIGHT` substring |
| :black_square_button:      | :black_square_button:       | `INSTR` search |
| :black_square_button:      | :black_square_button:       | `LEFT` substring |
| :black_square_button:      | :black_square_button:       | `LEN` length |
| :black_square_button:      | :black_square_button:       | `AND` binary operator |
| :black_square_button:      | :black_square_button:       | `OR` binary operator |
| :black_square_button:      | :black_square_button:       | `EOR` binary operator |
| :black_square_button:      | :black_square_button:       | `NOT` binary operator |
| :black_square_button:      | :black_square_button:       | `LEAFNAME` file leafname |
| :black_square_button:      | :black_square_button:       | `DIRNAME` file dirname |
| :black_square_button:      | :black_square_button:       | `CANONICALISE` file canonical name|
| :black_square_button:      | :black_square_button:       | `TIMEFORMAT` format specifier |
| :black_square_button:      | :black_square_button:       | `SET` variable state |
| :black_square_button:      | :black_square_button:       | `MODULEVERSION` module version |



### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Eval` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `OS_EvaluateExpression` |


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
* `Territory`


