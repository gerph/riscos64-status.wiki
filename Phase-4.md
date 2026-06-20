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
| [Kernel:Introspection](Module_Kernel_Introspection)      | Kernel         | Functional |
| Kernel:SystemInit         | Kernel         | Functional |
| [Kernel:MemManagement](Module_Kernel_MemManagement)      | Kernel         | Functional |
| Kernel:DAs                | Kernel         | Functional |
| [Kernel:VDU](Module_Kernel_VDU)                | Kernel         | Functional |
| Kernel:Graphics           | Kernel         | Functional |
| [Kernel:Sprites](Module_Kernel_Sprites)            | Kernel         | Functional |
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
| [Wimp:CommandWindow](Module_WindowManager_CommandWindow)        | Desktop        | Functional |
| [Wimp:Introspection](Module_WindowManager_Introspection)        | Desktop        | Functional |
| Wimp:Startup              | Desktop        | Functional |
| [Wimp:SWIs](Module_WindowManager_SWIs)                 | Desktop        | Functional |
| [Wimp:Fonts](Module_WindowManager_Fonts)                | Desktop        | Functional |
| Wimp:Menus                | Desktop        | Functional |
| Wimp:Messages             | Desktop        | Functional |
| [Wimp:SpriteRender](Module_WindowManager_SpriteRender)         | Desktop        | Functional |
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

![Diagram from Phase-4](https://ro64status.riscos.online/Phase-4-01-a3575f7d91dbca3e.png)
