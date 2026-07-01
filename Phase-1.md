# Phase 1: Simple modules and stubs

[![Progress of phase 1](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-1.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-1)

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

![Diagram from Phase-1](https://ro64status.riscos.online/Phase-1-01-af83e783577749e2.png)

