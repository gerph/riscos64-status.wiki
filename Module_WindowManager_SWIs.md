# Module: WindowManager (SWIs)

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
    title Wimp:SWIs development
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



## Summary

The SWI calls for the WindowManager can be implemented as a simple set of
dispatches that (initially) do nothing. These can then be expanded out
to call the different subcomponents of the WindowManager as necessary.
There are some parts of the SWI handling that are generic enough that they
can be implemented here.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | All SWIs can be dispatched internally |
| :black_square_button:      | :black_square_button:       | SWIs which need a task can be rejected |
| :black_square_button:      | :black_square_button:       | SWIs which need a window can be rejected |
| :black_square_button:      | :black_square_button:       | `Wimp_Extend 3` (SWI entry claim) |
| :black_square_button:      | :black_square_button:       | `Wimp_Extend 2` (Entry point jump table) |


The `Wimp_Extend 3` entry is useful for patching the WindowManager (it's
probably how the WimpSWIve module should be implemented) but I am not sure that this
form of collusion should be supported). Together with `Wimp_Extend 2` they really
do encourage overriding the system. Maybe this would be better as a vector? Or
maybe the operations should be decomposed in the Wimp and *then* dispatched through
`FilterManager`.

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_Initialise` (&400C0) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateWindow` (&400C1) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateIcon` (&400C2) |
| :black_square_button:      | :black_square_button:       | `Wimp_DeleteWindow` (&400C3) |
| :black_square_button:      | :black_square_button:       | `Wimp_DeleteIcon` (&400C4) |
| :black_square_button:      | :black_square_button:       | `Wimp_OpenWindow` (&400C5) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseWindow` (&400C6) |
| :black_square_button:      | :black_square_button:       | `Wimp_Poll` (&400C7) |
| :black_square_button:      | :black_square_button:       | `Wimp_RedrawWindow` (&400C8) |
| :black_square_button:      | :black_square_button:       | `Wimp_UpdateWindow` (&400C9) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetRectangle` (&400CA) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowState` (&400CB) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowInfo` (&400CC) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetIconState` (&400CD) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetIconState` (&400CE) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetPointerInfo` (&400CF) |
| :black_square_button:      | :black_square_button:       | `Wimp_DragBox` (&400D0) |
| :black_square_button:      | :black_square_button:       | `Wimp_ForceRedraw` (&400D1) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetCaretPosition` (&400D2) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetCaretPosition` (&400D3) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateMenu` (&400D4) |
| :black_square_button:      | :black_square_button:       | `Wimp_DecodeMenu` (&400D5) |
| :black_square_button:      | :black_square_button:       | `Wimp_WhichIcon` (&400D6) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetExtent` (&400D7) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetPointerShape` (&400D8) |
| :black_square_button:      | :black_square_button:       | `Wimp_OpenTemplate` (&400D9) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseTemplate` (&400DA) |
| :black_square_button:      | :black_square_button:       | `Wimp_LoadTemplate` (&400DB) |
| :black_square_button:      | :black_square_button:       | `Wimp_ProcessKey` (&400DC) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseDown` (&400DD) |
| :black_square_button:      | :black_square_button:       | `Wimp_StartTask` (&400DE) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReportError` (&400DF) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowOutline` (&400E0) |
| :black_square_button:      | :black_square_button:       | `Wimp_PollIdle` (&400E1) |
| :black_square_button:      | :black_square_button:       | `Wimp_PlotIcon` (&400E2) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetMode` (&400E3) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetPalette` (&400E4) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadPalette` (&400E5) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetColour` (&400E6) |
| :black_square_button:      | :black_square_button:       | `Wimp_SendMessage` (&400E7) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateSubMenu` (&400E8) |
| :black_square_button:      | :black_square_button:       | `Wimp_SpriteOp` (&400E9) |
| :black_square_button:      | :black_square_button:       | `Wimp_BaseOfSprites` (&400EA) |
| :black_square_button:      | :black_square_button:       | `Wimp_BlockCopy` (&400EB) |
| :black_square_button:      | :black_square_button:       | `Wimp_SlotSize` (&400EC) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadPixTrans` (&400ED) |
| :black_square_button:      | :black_square_button:       | `Wimp_ClaimFreeMemory` (&400EE) |
| :black_square_button:      | :black_square_button:       | `Wimp_CommandWindow` (&400EF) |
| :black_square_button:      | :black_square_button:       | `Wimp_TextColour` (&400F0) |
| :black_square_button:      | :black_square_button:       | `Wimp_TransferBlock` (&400F1) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo` (&400F2) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetFontColours` (&400F3) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetMenuState` (&400F4) |
| :black_square_button:      | :black_square_button:       | `Wimp_RegisterFilter` (&400F5) |
| :black_square_button:      | :black_square_button:       | `Wimp_AddMessages` (&400F6) |
| :black_square_button:      | :black_square_button:       | `Wimp_RemoveMessages` (&400F7) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetColourMapping` (&400F8) |
| :black_square_button:      | :black_square_button:       | `Wimp_TextOp` (&400F9) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetWatchdogState` (&400FA) |
| :black_square_button:      | :black_square_button:       | `Wimp_Extend` (&400FB) |
| :black_square_button:      | :black_square_button:       | `Wimp_ResizeIcon` (&400FC) |
| :black_square_button:      | :black_square_button:       | `Wimp_AutoScroll` (&400FD) |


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


*None*
