# Module: Kernel (OS_Word)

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
    title Kernel:OSWord development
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
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | SWIs | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component provides `OS_Word` implementation. The
`OS_Word` system doesn't need to be complete; very limited functionality
is needed for many parts of the system to function. Indeed, many parts should
really be moved out of `OS_Word`.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/osword.html)

Index: [PRM](http://www.riscos.com/support/developers/prm_index/oswords.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Calls vector for `OS_Word` |
| :black_square_button:      | :black_square_button:       | `OS_Word 0`   (ReadLine) |
| :black_square_button:      | :black_square_button:       | `OS_Word 1`   (ReadSystemClock) |
| :black_square_button:      | :black_square_button:       | `OS_Word 2`   (WriteSystemClock) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 3`   (ReadIntervalTimer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 4`   (WriteIntervalTimer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 5`   (ReadIOProcessorMemory)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 6`   (WriteIOProcessorMemory)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 7`   (GenerateSound)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 8`   (DefineSoundEnvelope)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 9`   (ReadPixelColour) |
| :black_square_button:      | :black_square_button:       | `OS_Word 10`  (ReadCharacterDefinition) |
| :black_square_button:      | :black_square_button:       | `OS_Word 11`  (ReadPalette) |
| :black_square_button:      | :black_square_button:       | `OS_Word 12`  (WritePalette) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 13`  (ReadGraphicsPositions)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 14`  (ReadRealTimeClock) |
| :black_square_button:      | :black_square_button:       | `OS_Word 15`  (WriteRealTimeClock) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 16`  (Econet_Transmit)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 17`  (Econet_Receive)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 18`  (Econet_ReadArguments)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 19`  (Econet_ReadAndSetMisc)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 20`  (Econet_DoFSOp)~ |
| :black_square_button:      | :black_square_button:       | `OS_Word 21`  (DefinePointerAndMouse) |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 22`  (WriteScreenBaseAddress)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 40`  (Millepede_Graphics)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 64`  (AMS_Mouse1)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 65`  (AMS_Mouse2)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 66`  (DFS_SRAMTransfer)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 67`  (DFS_SRAMLoadOrSave)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 68`  (AMX_MouseSupport)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 69`  (Aries_RAMMoveOrSwap)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 70`  (BBCSoft)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 71`  (Howsoft)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 95`  (BBCSoft_Monitor)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 96`  (VFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 97`  (VFS_UnAllocated)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 98`  (VFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 99`  (VFS_ReadLastErrorInfo)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 100` (VFS_ReadCurrentFCode)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 112` (ADFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 113` (ADFS_ReadFreeSpace)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 114` (ADFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 115` (ADFS_ReadLastErrorInfo)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 122` (TeleText)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 123` (Modem)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 125` (DFS_ReadSequenceNumber)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 126` (DFS_ReadDiscSize)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 127` (DFS_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 128` (IEEE_DoCommand)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 130` (CambridgeRing_Parameters)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 131` (CambridgeRing_Transmit)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 132` (CambridgeRing_Poll)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 144` (TransportService)~ |
| :black_square_button:      | :black_square_button:       | ~`OS_Word 160` (IsolatedWordREcogniser)~ |

The list here should not be assumed to be a requirement for the `OS_Word` calls to be implemented, but an indication of where they were implemented previously.
Those marked with a strikeout are not expected to be required.


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Word` (&7) |



### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WordV` |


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
| :black_square_button:      | :black_square_button:       | `ByteV` |


### Events


*None*


### UpCalls


*None*


### Modules


*None*


