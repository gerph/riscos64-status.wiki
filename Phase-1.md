# Phase 1: Simple modules and stubs

[![Progress of phase 1](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/ffa42a7f746d38a46a71daf5bb16ce001b790427/Progress-1.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-1)

## Summary

Phase 1 should show users and developers that the 64-bit conversion
work has started to happen. Whilst not entirely a PR exercise, it is
intended to show how the development towards 64-bit, taking in the
conversion to high level languages as a stop along the way, is both
possible and something that they may get involved in.

This should encourage developers to become involved, where they can, and
reassure users that this progression is actually happening.

As such, many of the core functions of the system can be started on,
and brought to the point of functionality. A selection of components
from within the system can be used to demonstrate techniques for
creating the higher level implementations.

## Target functionality

| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| [UtilityModule](Module_UtilityModule)             | Kernel         | Functional |
| [SystemVars](Module_SystemVars)                | Kernel         | Internals |
| [FileTypes](Module_FileTypes)                 | Kernel         | Functional |
| [OSCommands](Module_OSCommands)                | Kernel         | Functional |
| [FSCommands](Module_FSCommands)                | Kernel         | Functional |
| [ModuleCommands](Module_ModuleCommands)            | Kernel         | Functional |
| [Conversions](Module_Conversions)               | Kernel         | Stub |
| [EvaluateExpression](Module_EvaluateExpression)        | Kernel         | Stub |
| [CLIV](Module_CLIV)                      | Core           | Functional |
| [ARM](Module_ARM)                       | Core           | Stub |
| [Debugger](Module_Debugger)                  | Core           | Functional |
| [LibraryHelp](Module_LibraryHelp)               | Core           | Functional |
| [PathUtils](Module_PathUtils)                 | Core           | Functional |
| [BootCommands](Module_BootCommands)              | Core           | Internals |
| [TimerManager](Module_TimerManager)              | HW             | Internals |
| [IIC](Module_IIC)                       | HW             | Stub |
| [NVRAMHW](Module_NVRAMHW)                   | HW             | Prototype |
| [Portable](Module_Portable)                  | HW             | Prototype |
| [ReadLine](Module_ReadLine)                  | I/O            | Functional |
| [BufferManager](Module_BufferManager)             | I/O            | Functional |
| [SystemBell](Module_SystemBell)                | I/O            | Functional |
| [PrinterBuffer](Module_PrinterBuffer)             | I/O            | Functional |
| [VideoTTX](Module_VideoTTX)                  | Graphics       | Functional |
| [VideoSW](Module_VideoSW)                   | Graphics       | Stub |
| [VideoGuard](Module_VideoGuard)                | Graphics       | Stub |
| [OSPointer](Module_OSPointer)                 | Graphics       | Stub |
| [Hourglass](Module_Hourglass)                 | Graphics       | Functional |
| [ScreenBlanker](Module_ScreenBlanker)             | Graphics       | Stub |
| [SpriteUtils](Module_SpriteUtils)               | Graphics       | Stub |
| [ResourceFS](Module_ResourceFS)                | FS             | Internals |
| [MessageTrans](Module_MessageTrans)              | I18N           | Functional |
| [RemotePrinterSupport](Module_RemotePrinterSupport)      | Printing       | Stub |
| [Wimp:Templates](Module_WindowManager_Templates)            | Desktop        | Internals |
| [ErrorLog](Module_ErrorLog)                  | Reporting      | Functional |
| [RTC](Module_RTC)                       | Time           | Stub |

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
    title Phase 1: Simple modules and stubs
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


    section ARM
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section BootCommands
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section BufferManager
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section CLIV
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Conversions
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y
    ✔      : complete          , 1907, 1y

    section Debugger
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section ErrorLog
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section EvaluateExpression
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section FSCommands
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FileTypes
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y
    ✔      : complete          , 1907, 1y

    section Hourglass
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section IIC
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section LibraryHelp
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section MessageTrans
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section ModuleCommands
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section NVRAMHW
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y

    section OSCommands
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section OSPointer
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section PathUtils
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Portable
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y

    section PrinterBuffer
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section RTC
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y

    section ReadLine
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RemotePrinterSupport
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y

    section ResourceFS
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y

    section ScreenBlanker
    ✔      : investigate       , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SpriteUtils
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section SystemBell
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section SystemVars
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y
    ✔      : complete          , 1907, 1y
    ✔      : tested            , 1908, 1y
    ✔      : automated         , 1909, 1y

    section TimerManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section UtilityModule
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section VideoGuard
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y

    section VideoSW
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section VideoTTX
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Templates
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
```
