# Module: Debugger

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
    title Debugger development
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
|  19.64% |  77.27% |  50.00% |   0.00% |  36.96% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/debugger.html)

## Discovered features


* Has application environment
* Has dynamic code
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Breakpoints |
| :white_check_mark:      | :white_check_mark:       | ARM32 default in ARM32 host, AArch64 default in AArch64 host |
| :white_check_mark:      | :white_check_mark:       | Provides comments on immediate constants |
| :black_square_button:      | :black_square_button:       | Indicates target address contents for load instructions |
| :black_square_button:      | :black_square_button:       | Provides warnings in comments for bad usage of instructions |
| :black_square_button:      | :black_square_button:       | `*MemoryI`/`*DumpI` shows function names beside entry points |
| :black_square_button:      | :black_square_button:       | `*MemoryI`/`*DumpI` shows function names at branch points |
| :black_square_button:      | :black_square_button:       | Uses MessageTrans |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports ARM |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports Thumb |
| :white_check_mark:      | :white_check_mark:       | DisassembleArch supports AArch64 |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `FDwithR13` (use FD with R13, eg. STMDB R13 -> STMFD R13) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `APCS` (use APCS-R register set) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LFMstack` (use stack notation with LFM & SFM where possible) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LFS` (use LFS and SFS in preference to LFM & SFM) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `QuoteSWIs` (put quotes around SWI names) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseDCD` (use DCD instead of 'Undefined instruction') |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseVDU` (use VDU x instead of SWI OS_WriteI+x) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `ANDEQasDCD` (use DCD instead of 'ANDEQ' and similar) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseADRL` (use ADRL (ADRX) instead of ADR + ADD/SUB (+ ADD/SUB)) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseADRW` (use ADRW, LDRW, STRW for R12+/-m & [R12,#m]) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `LongMul` (append L to UMUL, SMUL, UMLA, SMLA) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseLDRL` (use LDRL instead of ADR/ADD/SUB + LDR) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `UseNOP` (use NOP for MOV R0,R0 and BRK for DCD &x6000010) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `OldPSR` (use old CPSR/SPSR names) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `Wide` (disassemble for wide display) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `HSLO` (use HS and LO instead of CS and CC) |
| :black_square_button:      | :black_square_button:       | Supports DebuggerPlus flag `Shift` (append comments of the form x<<y) |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*BreakClr` |
| :white_check_mark:      | :black_square_button:       | `*BreakList` |
| :white_check_mark:      | :black_square_button:       | `*BreakSet` |
| :white_check_mark:      | :black_square_button:       | `*Continue` |
| :white_check_mark:      | :black_square_button:       | `*Debug` |
| :white_check_mark:      | :white_check_mark:       | `*InitStore` |
| :white_check_mark:      | :white_check_mark:       | `*Memory` |
| :white_check_mark:      | :white_check_mark:       | `*MemoryA` |
| :white_check_mark:      | :white_check_mark:       | `*MemoryI` |
| :white_check_mark:      | :white_check_mark:       | `*DumpI` |
| :white_check_mark:      | :white_check_mark:       | `*ShowRegs` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Debugger_Disassemble` (&40380) |
| :white_check_mark:      | :white_check_mark:       | `Debugger_DisassembleThumb` (&40381) |
| :black_square_button:      | :black_square_button:       | `Debugger_Flags` (&40382) |
| :black_square_button:      | :black_square_button:       | `Debugger_CPU` (&40383) |
| :black_square_button:      | :black_square_button:       | `Debugger_DisassemblePlus` (&40384) |
| :white_check_mark:      | :white_check_mark:       | `Debugger_DisassembleArch` (&40385) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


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


* `Debugger`
* `MessageTrans`


