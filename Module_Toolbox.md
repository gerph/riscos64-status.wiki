# Module: Toolbox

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
    title Toolbox development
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


* Has kernel collusion
* Has services
* Has services fast
* Has swis
* Is c
* Is desktop application
* Sets variables
* Uses dynamic area
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filter |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Toolbox_Objects` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Toolbox_CreateObject` (&44EC0) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_DeleteObject` (&44EC1) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_CopyObject` (&44EC2) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_ShowObject` (&44EC3) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_HideObject` (&44EC4) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetObjectInfo` (&44EC5) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_ObjectMiscOp` (&44EC6) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_SetClientHandle` (&44EC7) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetClientHandle` (&44EC8) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetObjectClass` (&44EC9) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetParent` (&44ECA) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetAncestor` (&44ECB) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetTemplateName` (&44ECC) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RaiseToolboxEvent` (&44ECD) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetSysInfo` (&44ECE) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_Initialise` (&44ECF) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_LoadResources` (&44ED0) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_NULL` (&44ED1) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_TimerOp` (&44EF8) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_Memory` (&44EF9) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_DeRegisterObjectModule` (&44EFA) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_TemplateLookUp` (&44EFB) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetInternalHandle` (&44EFC) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterObjectModule` (&44EFD) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterPreFilter` (&44EFE) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterPostFilter` (&44EFF) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DynamicAreaRenumber` |
| :white_check_mark:      | :black_square_button:       | `Service_FilterManagerInstalled` |
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_PostInit` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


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
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxDying` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskBorn` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Filter`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Toolbox`
* `Wimp`


