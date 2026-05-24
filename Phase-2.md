# Phase 2: Stub implemented / advancing functionality

[![Progress of phase 2](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-2.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-2)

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
| [Kernel:Introspection](Module_Kernel_Introspection)      | Kernel         | Stub |
| [Kernel:Vectors](Module_Kernel_Vectors)            | Kernel         | Internals |
| [Kernel:Modules](Module_Kernel_Modules)            | Kernel         | Internals |
| Kernel:SWIs               | Kernel         | Internals |
| [Conversions](Module_Conversions)               | Kernel         | Functional |
| [EvaluateExpression](Module_EvaluateExpression)        | Kernel         | Functional |
| [OSSWIs](Module_OSSWIs)                    | Kernel         | Stub |
| [SystemVars](Module_SystemVars)                | Kernel         | Functional |
| [BASIC](Module_BASIC)                     | Core           | Functional |
| [Obey](Module_Obey)                      | Core           | Functional |
| [DDEUtils](Module_DDEUtils)                  | Core           | Functional |
| [OwnerBanner](Module_OwnerBanner)               | Core           | Stub |
| [FileSwitch](Module_FileSwitch)                | FS             | Stub | (split out components?)
| CDFSResources             | FS             | Stub |
| [CDFS](Module_CDFS)                      | FS             | Internals |
| [MimeMap](Module_MimeMap)                   | FS             | Functional |
| BlockDevices              | FS             | Functional |
| [SystemDevices](Module_SystemDevices)             | FS             | Internals |
| [Joystick](Module_Joystick)                  | I/O            | Prototype |
| [Messages](Module_Messages)                  | I18N           | Stub |
| RemotePrinterMessages     | Printing       | Stub |
| [AUNMsgs](Module_AUNMsgs)                   | Network        | Stub |
| [TerritoryManager](Module_TerritoryManager)          | L12N           | Stub |
| [UK](Module_UK)                        | L12N           | Prototype |
| [International](Module_International)             | L12N           | Stub |
| ROMFonts                  | Graphics       | Stub |
| [GameModes](Module_GameModes)                 | Graphics       | Functional |
| [ScreenModes](Module_ScreenModes)               | Graphics       | Investigate |
| [ColourTrans](Module_ColourTrans)               | Graphics       | Stub |
| [Draw](Module_Draw)                      | Graphics       | Stub |
| [DrawFile](Module_DrawFile)                  | Graphics       | Stub |
| [VideoSW](Module_VideoSW)                   | Graphics       | Functional |
| Kernel:Mode               | Graphics       | Stub |
| [Kernel:Sprites](Module_Kernel_Sprites)            | Graphics       | Stub |
| SpriteExtend:Scaling      | Graphics       | Stub |
| SpriteExtend:Transforms   | Graphics       | Stub |
| SpriteExtend:JPEG         | Graphics       | Stub |
| [FontManager](Module_FontManager)               | Graphics       | Stub |
| [SoundDMA](Module_SoundDMA)                  | Audio          | Stub |
| [SoundChannels](Module_SoundChannels)             | Audio          | Internals |
| [WaveSynth](Module_WaveSynth)                 | Audio          | Investigate |
| [StringLib](Module_StringLib)                 | Audio          | Investigate |
| [Percussion](Module_Percussion)                | Audio          | Investigate |
| [SoundScheduler](Module_SoundScheduler)            | Audio          | Stub |
| [SharedSound](Module_SharedSound)               | Audio          | Stub |
| [Wimp:SWIs](Module_WindowManager_SWIs)                 | Desktop        | Stub |
| [Wimp:TextRender](Module_WindowManager_TextRender)           | Desktop        | Stub |
| [Wimp:Introspection](Module_WindowManager_Introspection)        | Desktop        | Stub |
| [TaskManager](Module_TaskManager)               | Desktop        | Internals |
| [DisplayManager](Module_DisplayManager)            | Desktop        | Internals |
| [DragASprite](Module_DragASprite)               | Desktop        | Internals |
| [Free](Module_Free)                      | Desktop        | Stub |
| [Desktop](Module_Desktop)                   | Desktop        | Internals |
| [Econet](Module_Econet)                    | Network        | Stub |
| [NetI](Module_NetI)                      | Network        | Investigate |
| [NetStatus](Module_NetStatus)                 | Network        | Functional |
| [Freeway](Module_Freeway)                   | Network        | Functional |
| [FreewayHosts](Module_FreewayHosts)              | Network        | Functional |
| [BootNet](Module_BootNet)                   | Network        | Investigate |

<!-- Charts go here -->

## Progress chart

The faded sections indicate the intended scope of the phase.

The marked sections indicate completed functionality of components.

![Diagram from Phase-2](https://ro64status.riscos.online/Phase-2-01-98f926acdd4e6f50.png)
