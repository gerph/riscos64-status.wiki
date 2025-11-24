# Module: CLIV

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
    title CLIV development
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

    section Phase #1
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Summary

The command line interpreter provides an interface for the execution of commands
from modules, filesystems and aliases.


## Discovered features


* Has application environment
* Has kernel collusion
* Has services
* Has services fast
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Cli processor |
| :black_square_button:      | :black_square_button:       | Terminators for strings are 0, 10, 13 |
| :black_square_button:      | :black_square_button:       | Leading space and `*` characters skipped |
| :black_square_button:      | :black_square_button:       | Leading `|` or terminating character makes the command return without error |
| :black_square_button:      | :black_square_button:       | Command length must not exceed limit. |
| :black_square_button:      | :black_square_button:       | Parse any redirection in the CLI in the form `{` ` ` redirection ` ` filename `}` (for `>`, `<` and `>>`) |
| :black_square_button:      | :black_square_button:       | Redirection may be repeated within the `{}` string. |
| :black_square_button:      | :black_square_button:       | Filesystem name prefixes of -<fs>- or <fs>: change the temporary filesystem |
| :black_square_button:      | :black_square_button:       | Module name prefix of `<module>:` directs to just that module. |
| :black_square_button:      | :black_square_button:       | Module name prefix of `Module#<module>:` case insensitive. |
| :black_square_button:      | :black_square_button:       | Modules selected by prefix are made preferred. |
| :black_square_button:      | :black_square_button:       | Leading `/` causes a file to be run. |
| :black_square_button:      | :black_square_button:       | Leading `%` skips alias checks. |
| :black_square_button:      | :black_square_button:       | `.` is looked up in aliases first, but if fails, becomes an explicit `FSControl_CAT` |
| :black_square_button:      | :black_square_button:       | Command is checked against `Alias$<command>` with `.` terminator treated as a wildcard. |
| :black_square_button:      | :black_square_button:       | Aliases have `OS_SubstituteArgs` to replace `%` sequences. |
| :black_square_button:      | :black_square_button:       | Look at the module table for all commands (non-FS commands) |
| :black_square_button:      | :black_square_button:       | Look at the module table for the FS commands of the current FS |
| :black_square_button:      | :black_square_button:       | Look at the module table for the FS commands of the secondary FS |
| :black_square_button:      | :black_square_button:       | Issue `Service_UKCommand` |
| :black_square_button:      | :black_square_button:       | `FSControl_RUN` to execute an actual command |
| :black_square_button:      | :black_square_button:       | Report error for unknown command |
| :black_square_button:      | :black_square_button:       | Handle module init/final to cache/uncache commands |
| :black_square_button:      | :black_square_button:       | Handle preferred instance to change cache of commands |


### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModuleStatus` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CliV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_SyntaxError` |
| :black_square_button:      | :black_square_button:       | `Service_UKCommand` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


