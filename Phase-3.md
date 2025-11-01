# Phase 3: Stack wiring / advancing functionality

[![Progress of phase 3](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-3.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-3)

## Summary

Phase 3 is intended to start wiring up larges of the system to make
it ready for higher level components. In particular, bringing up the
filesystem stack and making the graphics system functional.

To allow more foundations for the following phase, the WindowManager
and some desktop components are fleshed out so that they can be
integrated with other parts of the system. Many of the internals for
the WindowManager are isolated and can be built up without worrying
about other parts of the system. By preparing these they will be able
to be integrated into functional components in the next phase.

The filesystem should be able to be made functional for some of the
base file systems like ResourceFS and the SystemDevices (assuming we
actually wish to retain these). With BlockDevices having been added
in phase 2, DOSFS should be able to be made functional.

The graphics system can be brought up beyond having simple colours
with ColourTrans, and the FontManager implemented in some form.

With the sound system having been stubbed in the last phase, it should
be possible to expand this into functional implementations for
SoundChannels and the SoundScheduler, with the SoundDMA internals
being set up so that a hardware implementation can be added later.

The keyboard input system used within InternationalKeyboard needs
a bit of thought, so stubbing it here would help set that up, and
the KeyInput module will be trivial to provide as it is already
in C.


## Target functionality

| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| [Kernel:OSByte](Module_Kernel_OSByte)             | Kernel         | Functional |
| [Kernel:OSWord](Module_Kernel_OSWord)             | Kernel         | Functional |
| Kernel:DAs                | Kernel         | Internals |
| [Kernel:Modules](Module_Kernel_Modules)            | Kernel         | Functional |
| [Kernel:Vectors](Module_Kernel_Vectors)            | Kernel         | Functional |
| Kernel:Heap               | Kernel         | Functional |
| [Kernel:VDU](Module_Kernel_VDU)                | Kernel         | Stub |
| [OSSWIs](Module_OSSWIs)                    | Kernel         | Functional |
| [TimerManager](Module_TimerManager)              | HW             | Functional |
| [BootCommands](Module_BootCommands)              | Core           | Functional |
| [Squash](Module_Squash)                    | Core           | Functional |
| InternationalKeyboard     | I/O            | Stub |
| [KeyInput](Module_KeyInput)                  | I/O            | Functional |
| [International](Module_International)             | L12N           | Internals |
| [FSLock](Module_FSLock)                    | FS             | Functional |
| [FileCore](Module_FileCore)                  | FS             | Investigate |
| [RamFS](Module_RamFS)                     | FS             | Functional |
| [CDFS](Module_CDFS)                      | FS             | Functional |
| [PipeFS](Module_PipeFS)                    | FS             | Internals |
| [DeviceFS](Module_DeviceFS)                  | FS             | Internals |
| [ResourceFS](Module_ResourceFS)                | FS             | Functional |
| [AIF](Module_AIF)                       | FS             | Functional |
| [TransientUtility](Module_TransientUtility)          | FS             | Functional |
| [DOSFS](Module_DOSFS)                     | FS             | Functional |
| [NetFS](Module_NetFS)                     | FS             | Internals |
| [CDFSdriver](Module_CDFSdriver)                | FS             | Stub |
| [SystemDevices](Module_SystemDevices)             | FS             | Functional |
| SpriteExtend:Scaling      | Graphics       | Functional |
| [ColourTrans](Module_ColourTrans)               | Graphics       | Internals |
| [FontManager](Module_FontManager)               | Graphics       | Functional |
| [Draw](Module_Draw)                      | Graphics       | Functional |
| [DrawFile](Module_DrawFile)                  | Graphics       | Functional |
| [ScreenBlanker](Module_ScreenBlanker)             | Graphics       | Functional |
| [Messages](Module_Messages)                  | I18N           | Functional |
| [AUNMsgs](Module_AUNMsgs)                   | Network        | Functional |
| [SoundChannels](Module_SoundChannels)             | Audio          | Functional |
| [SoundDMA](Module_SoundDMA)                  | Audio          | Internals |
| [SoundScheduler](Module_SoundScheduler)            | Audio          | Functional |
| [Free](Module_Free)                      | Desktop        | Internals |
| [Filer](Module_Filer)                     | Desktop        | Internals |
| [FilerSWIs](Module_FilerSWIs)                 | Desktop        | Functional |
| Wimp:CommandWindow        | Desktop        | Internals |
| [Wimp:IconRender](Module_WindowManager_IconRender)           | Desktop        | Internals |
| Wimp:SpriteRender         | Desktop        | Internals |
| Wimp:SpritePools          | Desktop        | Internals |
| [Wimp:Fonts](Module_WindowManager_Fonts)                | Desktop        | Internals |
| Wimp:WindowRender         | Desktop        | Internals |
| Wimp:TaskManagement       | Desktop        | Internals |
| [Wimp:TextRender](Module_WindowManager_TextRender)           | Desktop        | Functional |
| Wimp:Tiling               | Desktop        | Internals |
| Wimp:Memory               | Desktop        | Internals |
| [RTC](Module_RTC)                       | Time           | Functional |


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
    title Phase 3: Stack wiring / advancing functionality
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


    section AIF
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section AUNMsgs
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section BootCommands
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section CDFS
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section CDFSdriver
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section ColourTrans
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section DOSFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DeviceFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Draw
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DrawFile
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FSLock
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FileCore
    ...    : investigate_none  , 1901, 1y

    section Filer
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section FilerSWIs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FontManager
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Free
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section International
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section InternationalKeyboard
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Kernel:DAs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Kernel:Heap
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:Modules
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:OSByte
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:OSWord
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Kernel:VDU
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Kernel:Vectors
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section KeyInput
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Messages
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section NetFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section OSSWIs
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section PipeFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section RTC
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section RamFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ResourceFS
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ScreenBlanker
    ✔      : investigate       , 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SoundChannels
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SoundDMA
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section SoundScheduler
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SpriteExtend:Scaling
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Squash
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section SystemDevices
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section TimerManager
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_expected, 1903, 1y
    ...    : built_expected    , 1904, 1y
    ...    : internals_expected, 1905, 1y
    ...    : functional_none   , 1906, 1y

    section TransientUtility
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:CommandWindow
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:Fonts
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:IconRender
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:Memory
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:SpritePools
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:SpriteRender
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:TaskManagement
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:TextRender
    ...    : investigate_expected, 1901, 1y
    ...    : stub_expected     , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Wimp:Tiling
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:WindowRender
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
```
