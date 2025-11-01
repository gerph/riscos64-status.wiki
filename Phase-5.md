# Phase 5: Hardware wiring / Printer / advancing functionality

[![Progress of phase 5](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-5.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-5)

## Summary

Phase 5 brings in the hardware drivers for different parts of the
system, to ensure that we have the capability to run on real systems.
It's possible that these drivers might actually get developed
in advance of this phase, but full functionality might not get tied
down until this point.

Together with the hardware implementations, the graphics system can
be finished off, bringing in components which are in C but had not
yet been made to work, or creating simple implementations of assembler
modules.

The printing sysetm is a large part of this phase, though a lot of
the work should be investigation to decide how to progress. It would
help greatly if the share implementations used by the dumper modules
were made more common, and the drivers refactored to make it easiser
to add new systems. It's likely that this can be improved through a
pipeline process, with bitmap and vector drivers separating and dumpers
being given a separate system. However, this is open to more design
work.

Finalising the high level network stack components can be done here,
as well as bringing in the compatibility layers for some of the old
BBC interfaces. It is likely that new modules will be required to
handle the legacy interfaces that are being replaced due to the
RISC OS 64 design and implementations.

## Target functionality

| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| Kernel:IRQs               | Kernel         | Functional |
| Kernel:Timers             | Kernel         | Functional |
| [IRQ](Module_IRQ)                       | HW             | Functional |
| [Podule](Module_Podule)                    | HW             | Investigate |
| [DMAManager](Module_DMAManager)                | HW             | Functional |
| [IIC](Module_IIC)                       | HW             | Functional |
| [RTCHW](Module_RTCHW)                     | HW             | Functional |
| [NVRAMHW](Module_NVRAMHW)                   | HW             | Functional |
| [Portable](Module_Portable)                  | HW             | Functional |
| [SerialDeviceDriver](Module_SerialDeviceDriver)        | HW             | Functional |
| [ParallelDeviceDriver](Module_ParallelDeviceDriver)      | HW             | Functional |
| [Mouse](Module_Mouse)                     | HW             | Investigate |
| [SerialMouse](Module_SerialMouse)               | HW             | Investigate |
| [PS2Driver](Module_PS2Driver)                 | HW             | Investigate |
| [SoundDMA](Module_SoundDMA)                  | HW             | Functional |
| [CDFSSoftATAPI](Module_CDFSSoftATAPI)             | HW             | Investigate |
| CDFSSoftChinonEESOX       | HW             | Investigate |
| CDFSSoftHitachiEESOX      | HW             | Investigate |
| CDFSSoftPhilipsEESOX      | HW             | Investigate |
| CDFSSoftSonyEESOX         | HW             | Investigate |
| CDFSSoftToshibaEESOX      | HW             | Investigate |
| CDFSSoftSCSI              | HW             | Investigate |
| [ARM](Module_ARM)                       | Core           | Functional |
| [Joystick](Module_Joystick)                  | I/O            | Functional |
| [SerialDeviceSupport](Module_SerialDeviceSupport)       | FS             | Functional |
| [ColourMap](Module_ColourMap)                 | Graphics       | Functional |
| [FontMap](Module_FontMap)                   | Graphics       | Functional |
| [BlendTable](Module_BlendTable)                | Graphics       | Functional |
| [InverseTable](Module_InverseTable)              | Graphics       | Functional |
| [VideoGuard](Module_VideoGuard)                | Graphics       | Functional |
| [OSPointer](Module_OSPointer)                 | Graphics       | Functional |
| SpriteExtend:Transforms   | Graphics       | Functional |
| [Free](Module_Free)                      | Desktop        | Functional |
| [DisplayManager](Module_DisplayManager)            | Desktop        | Functional |
| [ColourPicker](Module_ColourPicker)              | Desktop        | Functional |
| [Filer](Module_Filer)                     | Desktop        | Functional |
| [FilerSWIs](Module_FilerSWIs)                 | Desktop        | Functional |
| [Filer_Action](Module_Filer_Action)              | Desktop        | Functional |
| [WindowScroll](Module_WindowScroll)              | Desktop        | Functional |
| [ClipboardHolder](Module_ClipboardHolder)           | Desktop        | Functional |
| Wimp:IconBorders          | Desktop        | Functional |
| [PDriver](Module_PDriver)                   | Printing       | Functional |
| [PDriverDP](Module_PDriverDP)                 | Printing       | Investigate |
| PDumper24                 | Printing       | Investigate |
| PDumperCX                 | Printing       | Investigate |
| PDumperDM                 | Printing       | Investigate |
| PDumperE2                 | Printing       | Investigate |
| PDumperIW                 | Printing       | Investigate |
| PDumperLJ                 | Printing       | Investigate |
| [PDriverPS](Module_PDriverPS)                 | Printing       | Investigate |
| [PDumperSupport](Module_PDumperSupport)            | Printing       | Investigate |
| [MakePSFont](Module_MakePSFont)                | Printing       | Functional |
| [NetPrint](Module_NetPrint)                  | Printing       | Functional |
| [InetConfigure](Module_InetConfigure)             | Network        | Functional |
| [DHCPClient](Module_DHCPClient)                | Network        | Functional |
| [ZeroConf](Module_ZeroConf)                  | Network        | Functional |
| [RouterDiscovery](Module_RouterDiscovery)           | Network        | Functional |
| [LegacyBBC](Module_LegacyBBC)                 | Compatibility  | Functional |
| [LegacyScreen](Module_LegacyScreen)              | Compatibility  | Functional |
| [BBCEconet](Module_BBCEconet)                 | Compatibility  | Functional |
| [RTCAdjust](Module_RTCAdjust)                 | Time           | Investigate |
| [InternetTime](Module_InternetTime)              | Time           | Functional |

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
    title Phase 5: Hardware wiring / Printer / advancing functionality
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
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section BBCEconet
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section BlendTable
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section CDFSSoftATAPI
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftChinonEESOX
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftHitachiEESOX
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftPhilipsEESOX
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftSCSI
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftSonyEESOX
    ...    : investigate_none  , 1901, 1y

    section CDFSSoftToshibaEESOX
    ...    : investigate_none  , 1901, 1y

    section ClipboardHolder
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ColourMap
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ColourPicker
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DHCPClient
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DMAManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DisplayManager
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Filer
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FilerSWIs
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_expected, 1906, 1y

    section Filer_Action
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FontMap
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Free
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section IIC
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section IRQ
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section InetConfigure
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section InternetTime
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section InverseTable
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Joystick
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:IRQs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Timers
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section LegacyBBC
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section LegacyScreen
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section MakePSFont
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Mouse
    ...    : investigate_none  , 1901, 1y

    section NVRAMHW
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section NetPrint
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section OSPointer
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section PDriver
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section PDriverDP
    ...    : investigate_none  , 1901, 1y

    section PDriverPS
    ...    : investigate_none  , 1901, 1y

    section PDumper24
    ...    : investigate_none  , 1901, 1y

    section PDumperCX
    ...    : investigate_none  , 1901, 1y

    section PDumperDM
    ...    : investigate_none  , 1901, 1y

    section PDumperE2
    ...    : investigate_none  , 1901, 1y

    section PDumperIW
    ...    : investigate_none  , 1901, 1y

    section PDumperLJ
    ...    : investigate_none  , 1901, 1y

    section PDumperSupport
    ...    : investigate_none  , 1901, 1y

    section PS2Driver
    ...    : investigate_none  , 1901, 1y

    section ParallelDeviceDriver
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Podule
    ...    : investigate_none  , 1901, 1y

    section Portable
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RTCAdjust
    ...    : investigate_none  , 1901, 1y

    section RTCHW
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RouterDiscovery
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SerialDeviceDriver
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SerialDeviceSupport
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SerialMouse
    ...    : investigate_none  , 1901, 1y

    section SoundDMA
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SpriteExtend:Transforms
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section VideoGuard
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:IconBorders
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section WindowScroll
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ZeroConf
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y
```
