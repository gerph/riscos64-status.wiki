# Module: Switcher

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
    title TaskManager development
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
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y

    section Phase #4
    ...    : functional_expected   , 1906, 1y

```



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Is desktop application
* Sets variables
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |
| :black_square_button:      | :black_square_button:       | Desktop control icon |
| :black_square_button:      | :black_square_button:       | License info window |
| :black_square_button:      | :black_square_button:       | Displays running tasks |
| :black_square_button:      | :black_square_button:       | Displays memory usage for tasks |
| :black_square_button:      | :black_square_button:       | Displays module tasks separately |
| :black_square_button:      | :black_square_button:       | Tracks task initialisation and shutdown |
| :black_square_button:      | :black_square_button:       | Performs desktop shutdown |
| :black_square_button:      | :black_square_button:       | Displays next and free memory |
| :black_square_button:      | :black_square_button:       | Displays dynamic area usage |
| :black_square_button:      | :black_square_button:       | Tracks dynamic area creation and removal |
| :black_square_button:      | :black_square_button:       | Tracks dynamic area resizes |
| :black_square_button:      | :black_square_button:       | Handles TaskWindow hot key |
| :black_square_button:      | :black_square_button:       | Handles Command prompt hot key |
| :black_square_button:      | :black_square_button:       | Can quit applications |
| :black_square_button:      | :black_square_button:       | Confirmation of shutdown is configurable |
| :black_square_button:      | :black_square_button:       | Reboot option after shutdown |
| :black_square_button:      | :black_square_button:       | Automated reboot after shutdown is supported |
| :black_square_button:      | :black_square_button:       | Automated poweroff after shutdown is supported |
| :black_square_button:      | :black_square_button:       | Displays OS version in info box |
| :black_square_button:      | :black_square_button:       | Can launch !Configure |
| :black_square_button:      | :black_square_button:       | Can issue `Wimp_StartTask` queued from outside desktop |
| :black_square_button:      | :black_square_button:       | Can run commands from menu |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_ConfirmShutdown` |
| :black_square_button:      | :black_square_button:       | `*Desktop_TaskManager` |
| :black_square_button:      | :black_square_button:       | `*StartDesktopTask` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `TaskManager_TaskNameFromHandle` (&42680) |
| :black_square_button:      | :black_square_button:       | `TaskManager_EnumerateTasks` (&42681) |
| :black_square_button:      | :black_square_button:       | `TaskManager_Shutdown` (&42682) |
| :black_square_button:      | :black_square_button:       | `TaskManager_StartTask` (&42683) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaCreate` |
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaRemove` |
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaRenumber` |
| :black_square_button:      | :black_square_button:       | `Service_FilerDying` |
| :black_square_button:      | :black_square_button:       | `Service_MemoryMoved` |
| :black_square_button:      | :black_square_button:       | `Service_MessageFileClosed` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDown` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDownComplete` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDownDismounting` |
| :black_square_button:      | :black_square_button:       | `Service_StartedFiler` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Font`
* `Hourglass`
* `MessageTrans`
* `Portable`
* `Squash`
* `TaskManager`
* `Wimp`


