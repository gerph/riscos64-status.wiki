# Phase 4: Desktop / Networking / advancing functionality

[![Progress of phase 4](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-4.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-4)

## Summary

Phase 4 is a large phase, bringing together a log of components.
By the time we reach phase 4, a lot of the fundamentals should
already be present, and hopefully there will be more people
able to work on things. Whilst pulling together the Kernel and
the Wimp will be jobs for individuals, many of the other
components can be improved independently.

The graphics system should become largely complete by the end
of this phase, allowing the other components to use its functions.
This will allow the Wimp to be pulled together and developed in
a more functional manner.

Tasks should be able to be implemented, or ported to the 64bit
environment at this point - although a lot of the functionality
may still be sketchy.

Having been recently updated, the Internet stack should be easy
to update, although the drivers may have to come later. Components
like the Econet module may be prototyped in advance of a hardware
implementation (if any should even be produced).

## Target functionality


| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| Kernel:SystemInit         | Kernel         | Functional |
| Kernel:MemManagement      | Kernel         | Functional |
| Kernel:DAs                | Kernel         | Functional |
| [Kernel:VDU](Module_Kernel_VDU)                | Kernel         | Functional |
| Kernel:Graphics           | Kernel         | Functional |
| Kernel:Sprites            | Kernel         | Functional |
| Kernel:Exceptions         | Kernel         | Functional |
| Kernel:ProgEnv            | Kernel         | Functional |
| Kernel:Time               | Kernel         | Functional |
| Kernel:Input              | Kernel         | Functional |
| [OwnerBanner](Module_OwnerBanner)               | Core           | Functional |
| [ShareFS](Module_ShareFS)                   | FS             | Functional |
| LanManFS                  | FS             | Functional |
| [NetFS](Module_NetFS)                     | FS             | Functional |
| [PipeFS](Module_PipeFS)                    | FS             | Functional |
| Kernel:Mode               | Graphics       | Functional |
| [ColourTrans](Module_ColourTrans)               | Graphics       | Functional |
| [SpriteUtils](Module_SpriteUtils)               | Graphics       | Functional |
| ROMFonts                  | Graphics       | Functional |
| InternationalKeyboard     | I/O            | Functional |
| [International](Module_International)             | L12N           | Functional |
| [TerritoryManager](Module_TerritoryManager)          | L12N           | Functional |
| [UK](Module_UK)                        | L12N           | Functional |
| [SharedSound](Module_SharedSound)               | Audio          | Functional |
| [Wimp:Templates](Module_WindowManager_Templates)            | Desktop        | Functional |
| Wimp:WindowManagement     | Desktop        | Functional |
| Wimp:WindowRender         | Desktop        | Functional |
| Wimp:WindowStacking       | Desktop        | Functional |
| Wimp:Polling              | Desktop        | Functional |
| Wimp:Interaction          | Desktop        | Functional |
| [Wimp:IconRender](Module_WindowManager_IconRender)           | Desktop        | Functional |
| Wimp:Memory               | Desktop        | Functional |
| Wimp:ErrorBox             | Desktop        | Functional |
| Wimp:Pointer              | Desktop        | Functional |
| Wimp:Tiling               | Desktop        | Functional |
| Wimp:CommandWindow        | Desktop        | Functional |
| [Wimp:Introspection](Module_WindowManager_Introspection)        | Desktop        | Functional |
| Wimp:Startup              | Desktop        | Functional |
| [Wimp:SWIs](Module_WindowManager_SWIs)                 | Desktop        | Functional |
| [Wimp:Fonts](Module_WindowManager_Fonts)                | Desktop        | Functional |
| Wimp:Menus                | Desktop        | Functional |
| Wimp:Messages             | Desktop        | Functional |
| Wimp:SpriteRender         | Desktop        | Functional |
| Wimp:TaskManagement       | Desktop        | Functional |
| Wimp:SpritePools          | Desktop        | Functional |
| [FilterManager](Module_FilterManager)             | Desktop        | Functional |
| [Desktop](Module_Desktop)                   | Desktop        | Functional |
| OmniDisc                  | Desktop        | Functional |
| [TaskManager](Module_TaskManager)               | Desktop        | Functional |
| [ShellCLI](Module_ShellCLI)                  | Desktop        | Functional |
| [DragAnObject](Module_DragAnObject)              | Desktop        | Stub |
| [Pinboard](Module_Pinboard)                  | Desktop        | Investigate |
| [Econet](Module_Econet)                    | Network        | Prototype |
| [MbufManager](Module_MbufManager)               | Network        | Investigate |
| [Internet](Module_Internet)                  | Network        | Functional |
| [InetServices](Module_InetServices)              | Network        | Functional |
| [Resolver](Module_Resolver)                  | Network        | Functional |
| RemotePrinterMessages     | Network        | Functional |
| [RemotePrinterSupport](Module_RemotePrinterSupport)      | Network        | Functional |
| [SysLog](Module_SysLog)                    | Reporting      | Complete |

<!-- Charts go here -->

## Progress chart

The faded sections indicate the intended scope of the phase.

The marked sections indicate completed functionality of components.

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
            #automated_none-text { fill: none; }
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_expected { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%; }
            #built_none-text { fill: none; }
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_expected { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%; }
            #complete_none-text { fill: none; }
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_expected { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%; }
            #functional_none-text { fill: none; }
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_expected { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%; }
            #internals_none-text { fill: none; }
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_expected { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%; }
            #investigate_none-text { fill: none; }
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_expected { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%; }
            #prototype_none-text { fill: none; }
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_expected { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%; }
            #stub_none-text { fill: none; }
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_expected { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%; }
            #tested_none-text { fill: none; }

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
    title Phase 4: Desktop / Networking / advancing functionality
    dateFormat YYYY
    axisFormat  
    tickInterval 12month

    section Components / Status
    Investigate         : investigate,      1901, 1y
    Stub                : stub,             1902, 1y
    Prototype           : prototype,        1903, 1y
    Built               : built,            1904, 1y
    Internals           : internals,        1905, 1y
    Functional          : functional,       1906, 1y
    Complete            : complete,         1907, 1y
    Tested              : tested,           1908, 1y
    Automated           : automated,        1909, 1y


    section ColourTrans
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Desktop
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DragAnObject
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Econet
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y

    section FilterManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section InetServices
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section International
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section InternationalKeyboard
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Internet
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:DAs
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Exceptions
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Graphics
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Input
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:MemManagement
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Mode
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:ProgEnv
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Sprites
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:SystemInit
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Time
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:VDU
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section LanManFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section MbufManager
    ...    : investigate_none  , 1901, 1y

    section NetFS
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section OmniDisc
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section OwnerBanner
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Pinboard
    ...    : investigate_none  , 1901, 1y

    section PipeFS
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ROMFonts
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RemotePrinterMessages
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RemotePrinterSupport
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Resolver
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ShareFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SharedSound
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ShellCLI
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SpriteUtils
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SysLog
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y
    ...    : complete_none     , 1907, 1y

    section TaskManager
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section TerritoryManager
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section UK
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:CommandWindow
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:ErrorBox
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Fonts
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:IconRender
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Interaction
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Introspection
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Memory
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Menus
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Messages
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Pointer
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Polling
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:SWIs
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:SpritePools
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:SpriteRender
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Startup
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:TaskManagement
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Templates
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Tiling
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:WindowManagement
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:WindowRender
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:WindowStacking
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y
```
