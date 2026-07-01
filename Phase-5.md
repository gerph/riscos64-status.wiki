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

![Diagram from Phase-5](https://ro64status.riscos.online/Phase-5-01-1d95d5aa647474e0.png)

