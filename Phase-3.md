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
| [Kernel:Heap](Module_Kernel_Heap)               | Kernel         | Functional |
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
| [Wimp:CommandWindow](Module_WindowManager_CommandWindow)        | Desktop        | Internals |
| Wimp:ValidationStrings    | Desktop        | Internals |
| [Wimp:IconRender](Module_WindowManager_IconRender)           | Desktop        | Internals |
| [Wimp:SpriteRender](Module_WindowManager_SpriteRender)         | Desktop        | Internals |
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

![Diagram from Phase-3](https://ro64status.riscos.online/Phase-3-01-803ef48495c4ca94.png)

