# Module: Window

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
    title Window development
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

    section Phase #6
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has dynamic code
* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |
| :white_check_mark:      | :black_square_button:       | Desktop filter redraw |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |
| :white_check_mark:      | :black_square_button:       | Toolbox object |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Window_Gadgets` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Window_ClassSWI` (&82880) |
| :white_check_mark:      | :black_square_button:       | `Window_PostFilter` (&82881) |
| :white_check_mark:      | :black_square_button:       | `Window_PreFilter` (&82882) |
| :white_check_mark:      | :black_square_button:       | `Window_GetPointerInfo` (&82883) |
| :white_check_mark:      | :black_square_button:       | `Window_WimpToToolbox` (&82884) |
| :white_check_mark:      | :black_square_button:       | `Window_RegisterExternal` (&82885) |
| :white_check_mark:      | :black_square_button:       | `Window_DeregisterExternal` (&82886) |
| :white_check_mark:      | :black_square_button:       | `Window_SupportExternal` (&82887) |
| :white_check_mark:      | :black_square_button:       | `Window_RegisterFilter` (&82888) |
| :white_check_mark:      | :black_square_button:       | `Window_DeregisterFilter` (&82889) |
| :white_check_mark:      | :black_square_button:       | `Window_EnumerateGadgets` (&8288A) |
| :white_check_mark:      | :black_square_button:       | `Window_GadgetGetIconList` (&8288B) |
| :white_check_mark:      | :black_square_button:       | `Window_12` (&8288C) |
| :white_check_mark:      | :black_square_button:       | `Window_13` (&8288D) |
| :white_check_mark:      | :black_square_button:       | `Window_14` (&8288E) |
| :white_check_mark:      | :black_square_button:       | `Window_15` (&8288F) |
| :white_check_mark:      | :black_square_button:       | `Window_16` (&82890) |
| :white_check_mark:      | :black_square_button:       | `Window_17` (&82891) |
| :white_check_mark:      | :black_square_button:       | `Window_18` (&82892) |
| :white_check_mark:      | :black_square_button:       | `Window_19` (&82893) |
| :white_check_mark:      | :black_square_button:       | `Window_20` (&82894) |
| :white_check_mark:      | :black_square_button:       | `Window_21` (&82895) |
| :white_check_mark:      | :black_square_button:       | `Window_22` (&82896) |
| :white_check_mark:      | :black_square_button:       | `Window_23` (&82897) |
| :white_check_mark:      | :black_square_button:       | `Window_24` (&82898) |
| :white_check_mark:      | :black_square_button:       | `Window_25` (&82899) |
| :white_check_mark:      | :black_square_button:       | `Window_26` (&8289A) |
| :white_check_mark:      | :black_square_button:       | `Window_27` (&8289B) |
| :white_check_mark:      | :black_square_button:       | `Window_28` (&8289C) |
| :white_check_mark:      | :black_square_button:       | `Window_29` (&8289D) |
| :white_check_mark:      | :black_square_button:       | `Window_30` (&8289E) |
| :white_check_mark:      | :black_square_button:       | `Window_31` (&8289F) |
| :white_check_mark:      | :black_square_button:       | `Window_32` (&828A0) |
| :white_check_mark:      | :black_square_button:       | `Window_33` (&828A1) |
| :white_check_mark:      | :black_square_button:       | `Window_34` (&828A2) |
| :white_check_mark:      | :black_square_button:       | `Window_35` (&828A3) |
| :white_check_mark:      | :black_square_button:       | `Window_36` (&828A4) |
| :white_check_mark:      | :black_square_button:       | `Window_37` (&828A5) |
| :white_check_mark:      | :black_square_button:       | `Window_38` (&828A6) |
| :white_check_mark:      | :black_square_button:       | `Window_39` (&828A7) |
| :white_check_mark:      | :black_square_button:       | `Window_40` (&828A8) |
| :white_check_mark:      | :black_square_button:       | `Window_41` (&828A9) |
| :white_check_mark:      | :black_square_button:       | `Window_42` (&828AA) |
| :white_check_mark:      | :black_square_button:       | `Window_43` (&828AB) |
| :white_check_mark:      | :black_square_button:       | `Window_44` (&828AC) |
| :white_check_mark:      | :black_square_button:       | `Window_45` (&828AD) |
| :white_check_mark:      | :black_square_button:       | `Window_46` (&828AE) |
| :white_check_mark:      | :black_square_button:       | `Window_47` (&828AF) |
| :white_check_mark:      | :black_square_button:       | `Window_48` (&828B0) |
| :white_check_mark:      | :black_square_button:       | `Window_49` (&828B1) |
| :white_check_mark:      | :black_square_button:       | `Window_50` (&828B2) |
| :white_check_mark:      | :black_square_button:       | `Window_51` (&828B3) |
| :white_check_mark:      | :black_square_button:       | `Window_52` (&828B4) |
| :white_check_mark:      | :black_square_button:       | `Window_53` (&828B5) |
| :white_check_mark:      | :black_square_button:       | `Window_54` (&828B6) |
| :white_check_mark:      | :black_square_button:       | `Window_55` (&828B7) |
| :white_check_mark:      | :black_square_button:       | `Window_56` (&828B8) |
| :white_check_mark:      | :black_square_button:       | `Window_57` (&828B9) |
| :white_check_mark:      | :black_square_button:       | `Window_58` (&828BA) |
| :white_check_mark:      | :black_square_button:       | `Window_59` (&828BB) |
| :white_check_mark:      | :black_square_button:       | `Window_60` (&828BC) |
| :white_check_mark:      | :black_square_button:       | `Window_61` (&828BD) |
| :white_check_mark:      | :black_square_button:       | `Window_ExtractGadgetInfo` (&828BE) |
| :white_check_mark:      | :black_square_button:       | `Window_PlotGadget` (&828BF) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ModeChange` |
| :white_check_mark:      | :black_square_button:       | `Service_RedrawManagerInstalled` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskBorn` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskDied` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_WindowModuleDying` |
| :white_check_mark:      | :black_square_button:       | `Service_WindowModuleStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `DragAnObject`
* `DragASprite`
* `Font`
* `MessageTrans`
* `Redraw`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Toolbox`
* `Wimp`


