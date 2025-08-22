# Phase 2: Stub implemented / advancing functionality

## Summary

Phase 2 will continue the process of firming up modules with stub
implementations which can be progressed later, and advancing the existing components. The goal is to ensure that the existing components get
developed, and others are started on to make them more functional.

Kernel functions can be developed which allow registration of modules
and vectors, and the SWI decoding and handling can be handled. Parts
of the Sprite system can be stubbed for the Kernel and SpriteExtend,
preparing for their extension later.

The audio system can similarly be stubbed, but it will be useful to
investigate whether the current registration system for channel voices
should be perpetuated into the 64bit world.

Desktop components can be implemented to the point of their internals
being functional - for example allowing the tracking of tasks and the
manipulation of display modes in DisplayManager.

The C network components like Freeway can be made functional, and
components like NetI and BootNet will need to be investigated as to
whether they need to be perpetuated.

## Target functionality

| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| Kernel:Introspection      | Kernel         | Stub |
| Kernel:Vectors            | Kernel         | Internals |
| Kernel:Modules            | Kernel         | Internals |
| Kernel:SWIs               | Kernel         | Internals |
| Conversions               | Kernel         | Functional |
| EvaluateExpression        | Kernel         | Functional |
| OSSWIs                    | Kernel         | Stub |
| SystemVars                | Kernel         | Functional |
| BASIC                     | Core           | Functional |
| Obey                      | Core           | Functional |
| DDEUtils                  | Core           | Functional |
| OwnerBanner               | Core           | Stub |
| FileSwitch                | FS             | Stub | (split out components?)
| CDFSResources             | FS             | Stub |
| CDFS                      | FS             | Internals |
| MimeMap                   | FS             | Functional |
| BlockDevices              | FS             | Functional |
| SystemDevices             | FS             | Internals |
| Joystick                  | I/O            | Prototype |
| Messages                  | I18N           | Stub |
| RemotePrinterMessages     | Printing       | Stub |
| AUNMsgs                   | Network        | Stub |
| TerritoryManager          | L12N           | Stub |
| UK                        | L12N           | Prototype |
| International             | L12N           | Stub |
| ROMFonts                  | Graphics       | Stub |
| GameModes                 | Graphics       | Functional |
| ScreenModes               | Graphics       | Investigate |
| ColourTrans               | Graphics       | Stub |
| Draw                      | Graphics       | Stub |
| DrawFile                  | Graphics       | Stub |
| VideoSW                   | Graphics       | Functional |
| Kernel:Mode               | Graphics       | Stub |
| Kernel:Sprites            | Graphics       | Stub |
| SpriteExtend:Scaling      | Graphics       | Stub |
| SpriteExtend:Transforms   | Graphics       | Stub |
| SpriteExtend:JPEG         | Graphics       | Stub |
| FontManager               | Graphics       | Stub |
| SoundDMA                  | Audio          | Stub |
| SoundChannels             | Audio          | Internals |
| WaveSynth                 | Audio          | Investigate |
| StringLib                 | Audio          | Investigate |
| Percussion                | Audio          | Investigate |
| SoundScheduler            | Audio          | Stub |
| SharedSound               | Audio          | Stub |
| Wimp:SWIs                 | Desktop        | Stub |
| Wimp:TextRender           | Desktop        | Stub |
| Wimp:Introspection        | Desktop        | Stub |
| TaskManager               | Desktop        | Internals |
| DisplayManager            | Desktop        | Internals |
| DragASprite               | Desktop        | Internals |
| Free                      | Desktop        | Stub |
| Desktop                   | Desktop        | Internals |
| Econet                    | Network        | Stub |
| NetI                      | Network        | Investigate |
| NetStatus                 | Network        | Functional |
| Freeway                   | Network        | Functional |
| FreewayHosts              | Network        | Functional |
| BootNet                   | Network        | Investigate |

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
            #automated_none { fill: #903498; opacity: 33%;}
            #automated_none-text { fill: none;}
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%;}
            #built_none-text { fill: none;}
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%;}
            #complete_none-text { fill: none;}
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%;}
            #functional_none-text { fill: none;}
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%;}
            #internals_none-text { fill: none;}
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%;}
            #investigate_none-text { fill: none;}
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%;}
            #prototype_none-text { fill: none;}
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%;}
            #stub_none-text { fill: none;}
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%;}
            #tested_none-text { fill: none;}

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
    title Phase 2: Stub implemented / advancing functionality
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
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section AUNMsgs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section BASIC
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section BlockDevices
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section BootCommands
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section BootNet
    ...    : investigate_none  , 1901, 1y

    section BufferManager
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section CDFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section CDFSResources
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section CLIV
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section ColourTrans
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Conversions
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section DDEUtils
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section Debugger
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Desktop
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section DisplayManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section DragASprite
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Draw
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section DrawFile
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Econet
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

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
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FSCommands
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FileSwitch
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section FileTypes
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section FontManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Free
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Freeway
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section FreewayHosts
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section GameModes
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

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

    section International
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Joystick
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y

    section Kernel:Introspection
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Kernel:Mode
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Kernel:Modules
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Kernel:SWIs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Kernel:Sprites
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Kernel:Vectors
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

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

    section Messages
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section MimeMap
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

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

    section NetI
    ...    : investigate_none  , 1901, 1y

    section NetStatus
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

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

    section OSSWIs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Obey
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

    section PathUtils
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section Percussion
    ...    : investigate_none  , 1901, 1y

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

    section ROMFonts
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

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

    section RemotePrinterMessages
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section RemotePrinterSupport
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section ResourceFS
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section ScreenBlanker
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section ScreenModes
    ...    : investigate_none  , 1901, 1y

    section SharedSound
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SoundChannels
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section SoundDMA
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SoundScheduler
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SpriteExtend:JPEG
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SpriteExtend:Scaling
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SpriteExtend:Transforms
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section SpriteUtils
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y

    section StringLib
    ...    : investigate_none  , 1901, 1y

    section SystemBell
    ✔      : investigate       , 1901, 1y
    ✔      : stub              , 1902, 1y
    ✔      : prototype         , 1903, 1y
    ✔      : built             , 1904, 1y
    ✔      : internals         , 1905, 1y
    ✔      : functional        , 1906, 1y

    section SystemDevices
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section SystemVars
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section TaskManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section TerritoryManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section TimerManager
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section UK
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y

    section UtilityModule
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section VideoGuard
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section VideoSW
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section VideoTTX
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y
    ...    : functional_none   , 1906, 1y

    section WaveSynth
    ...    : investigate_none  , 1901, 1y

    section Wimp:Introspection
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Wimp:SWIs
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y

    section Wimp:Templates
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
    ...    : prototype_none    , 1903, 1y
    ...    : built_none        , 1904, 1y
    ...    : internals_none    , 1905, 1y

    section Wimp:TextRender
    ...    : investigate_none  , 1901, 1y
    ...    : stub_none         , 1902, 1y
```

