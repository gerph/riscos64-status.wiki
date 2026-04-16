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
    ✔      : functional        , 1906, 1y
    ✔      : complete          , 1907, 1y
    ✔      : tested            , 1908, 1y
    ✔      : automated         , 1909, 1y

    section Phase #1
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section Phase #2
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | TOTAL |
| --- | --- | --- | --- |
| 100.00% | 100.00% | 100.00% | 100.00% |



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
| :white_check_mark:      | :white_check_mark:       | Expands variables |
| :white_check_mark:      | :white_check_mark:       | Operates on strings |
| :white_check_mark:      | :white_check_mark:       | Operates on numbers |
| :white_check_mark:      | :white_check_mark:       | Returns strings |
| :white_check_mark:      | :white_check_mark:       | Returns numbers |
| :white_check_mark:      | :white_check_mark:       | Precedence honoured |
| :white_check_mark:      | :white_check_mark:       | `(` expressions |
| :white_check_mark:      | :white_check_mark:       | `(` mismatch reported |
| :white_check_mark:      | :white_check_mark:       | `*` multiply|
| :white_check_mark:      | :white_check_mark:       | `/` division |
| :white_check_mark:      | :white_check_mark:       | `MOD` modulo |
| :white_check_mark:      | :white_check_mark:       | `+` as unary operator |
| :white_check_mark:      | :white_check_mark:       | `-` as unary operator |
| :white_check_mark:      | :white_check_mark:       | `+` as binary operator |
| :white_check_mark:      | :white_check_mark:       | `-` as binary operator |
| :white_check_mark:      | :white_check_mark:       | `<=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `>=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `=` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<>` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `>` comparison (number) |
| :white_check_mark:      | :white_check_mark:       | `<=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `>=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `=` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<>` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `>` comparison (string) |
| :white_check_mark:      | :white_check_mark:       | `<<` shift |
| :white_check_mark:      | :white_check_mark:       | `>>>` shift |
| :white_check_mark:      | :white_check_mark:       | `>>` shift |
| :white_check_mark:      | :white_check_mark:       | `STR` conversion |
| :white_check_mark:      | :white_check_mark:       | `VAL` conversion |
| :white_check_mark:      | :white_check_mark:       | `RIGHT` substring |
| :white_check_mark:      | :white_check_mark:       | `INSTR` search |
| :white_check_mark:      | :white_check_mark:       | `LEFT` substring |
| :white_check_mark:      | :white_check_mark:       | `LEN` length |
| :white_check_mark:      | :white_check_mark:       | `AND` binary operator |
| :white_check_mark:      | :white_check_mark:       | `OR` binary operator |
| :white_check_mark:      | :white_check_mark:       | `EOR` binary operator |
| :white_check_mark:      | :white_check_mark:       | `NOT` unary operator |
| :white_check_mark:      | :white_check_mark:       | `LEAFNAME` file leafname |
| :white_check_mark:      | :white_check_mark:       | `DIRNAME` file dirname |
| :white_check_mark:      | :white_check_mark:       | `CANONICALISE` file canonical name|
| :white_check_mark:      | :white_check_mark:       | `TIMEFORMAT` format specifier |
| :white_check_mark:      | :white_check_mark:       | `SET` variable state |
| :white_check_mark:      | :white_check_mark:       | `MODULEVERSION` module version |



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


