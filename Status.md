# Current status of RISC OS 64 development

## Summary

The tables within this document indicate the status of each component.

* `Lang` indicates the RISC OS Classic implementation
* `Filetype` indicates the filetype (for disc based components)
* `C-State` indicates whether there is a port to C (for Asm components), or `-` if the source is already in C.
* `64-state` indicates how functional the component is in 64-bit.

There are footnotes beside the component state notes which indicate how far the development has progressed, limitations, or changes in the implementation of the component.

For a phase-focused view of the status, see the [Progress page](Progress).

## Terminology

Details of the terminology can be found in the [Terminology document](Terminology).

## RISC OS components

### ROM modules

| Name                      | Lang  | C-state       | 64-state      |
|---------------------------|-------|---------------|---------------|
| Kernel:SystemInit         | Asm   |               |               |
| [Kernel:Introspection](Module_Kernel_Introspection)      | Asm   | Stub          | Stub          |
| [Kernel:Vectors](Module_Kernel_Vectors)            | Asm   |               |               |
| [Kernel:Modules](Module_Kernel_Modules)            | Asm   |               |               |
| Kernel:SWIs               | Asm   |               |               |
| [Kernel:OSByte](Module_Kernel_OSByte)             | Asm   |               |               |
| [Kernel:OSWord](Module_Kernel_OSWord)             | Asm   |               |               |
| [Kernel:Modules](Module_Kernel_Modules)            | Asm   | Stub          | Stub          |
| [Kernel:Vectors](Module_Kernel_Vectors)            | Asm   |               |               |
| [Kernel:Heap](Module_Kernel_Heap)               | Asm   | Internals     | Internals     |
| [Kernel:VDU](Module_Kernel_VDU)                | Asm   |               |               |
| Kernel:MemManagement      | Asm   |               |               |
| Kernel:DAs                | Asm   |               |               |
| [Kernel:VDU](Module_Kernel_VDU)                | Asm   |               |               |
| Kernel:Graphics           | Asm   |               |               |
| [Kernel:Sprites](Module_Kernel_Sprites)            | Asm   | Internals     | Internals<sup><a name="footnotereturn-0"></a>[note 1](#foodnote-1)</sup>  |
| Kernel:Exceptions         | Asm   |               |               |
| Kernel:ProgEnv            | Asm   |               |               |
| Kernel:Time               | Asm   |               |               |
| Kernel:Input              | Asm   |               |               |
| Kernel:Mode               | Asm   |               |               |
| Kernel:IRQs               | Asm   |               |               |
| Kernel:Timers             | Asm   |               |               |
| [UtilityModule](Module_UtilityModule)             | Asm   | Functional    | Functional    |
| [IRQ](Module_IRQ)                       | Asm   |               |               |
| [TimerManager](Module_TimerManager)              | Asm   | Prototype     | Prototype     |
| [Podule](Module_Podule)                    | Asm   |               |               |
| [IIC](Module_IIC)                       | Asm   | Stub          | Stub          |
| [NVRAMHW](Module_NVRAMHW)                   | Asm   | Prototype     | Prototype     |
| [Conversions](Module_Conversions)               | Asm   | Complete      | Complete      |
| [OSSWIs](Module_OSSWIs)                    | Asm   | Functional    | Functional    |
| [EvaluateExpression](Module_EvaluateExpression)        | Asm   | Automated     | Automated     |
| [SystemVars](Module_SystemVars)                | Asm   | Automated     | Automated     |
| [FileTypes](Module_FileTypes)                 | Asm   | Complete      | Complete      |
| [FPEmulator](Module_FPEmulator)                | Asm   |               |               |
| [SharedCLibrary](Module_SharedCLibrary)            | C     | -             |               |
| [UnSqueezeAIF](Module_UnSqueezeAIF)              | Asm   |               |               |
| [AppPatcher](Module_AppPatcher)                | Asm   |               |               |
| [DiagnosticDump](Module_DiagnosticDump)            | C     | -             |               |
| [CFrontDemangler](Module_CFrontDemangler)           | C     | -             |               |
| [ReadLine](Module_ReadLine)                  | Asm   | Functional    | Internals<sup><a name="footnotereturn-1"></a>[note 1](#foodnote-1)</sup>  |
| [CLIV](Module_CLIV)                      | Asm   | Internals     | Internals<sup><a name="footnotereturn-2"></a>[note 1](#foodnote-1)</sup>  |
| [VideoTTX](Module_VideoTTX)                  | C     | -             | Built         |
| [VideoSW](Module_VideoSW)                   | Asm   | Stub          | Stub          |
| [VideoHWVIDC](Module_VideoHWVIDC)               | Asm   |               |               |
| VideoHWVF                 | Asm   |               |               |
| [VideoGuard](Module_VideoGuard)                | C     | Built         | Built         |
| [OSCommands](Module_OSCommands)                | Asm   | Stub          | Stub          |
| [FSCommands](Module_FSCommands)                | Asm   | Functional<sup><a name="footnotereturn-3"></a>[note 2](#foodnote-cmungehelp)</sup>  | Functional<sup><a name="footnotereturn-4"></a>[note 2](#foodnote-cmungehelp)</sup>  |
| [ModuleCommands](Module_ModuleCommands)            | Asm   | Functional<sup><a name="footnotereturn-5"></a>[note 2](#foodnote-cmungehelp)</sup>  | Functional<sup><a name="footnotereturn-6"></a>[note 2](#foodnote-cmungehelp)</sup>  |
| [ARM](Module_ARM)                       | Asm   | Stub          | Stub<sup><a name="footnotereturn-7"></a>[note 5](#foodnote-arm)</sup>  |
| [BufferManager](Module_BufferManager)             | Asm   | Stub          | Stub<sup><a name="footnotereturn-8"></a>[note 6](#foodnote-buffermanager)</sup>  |
| [Debugger](Module_Debugger)                  | Asm   | Functional<sup><a name="footnotereturn-9"></a>[note 4](#foodnote-debugger)</sup>  | Functional<sup><a name="footnotereturn-10"></a>[note 4](#foodnote-debugger)</sup>  |
| [RTC](Module_RTC)                       | Asm   | Functional    | Internals<sup><a name="footnotereturn-11"></a>[note 1](#foodnote-1)</sup>    |
| [DMAManager](Module_DMAManager)                | Asm   |           |           |
| [RTCAdjust](Module_RTCAdjust)                 | Asm   |           |           |
| [RTCHW](Module_RTCHW)                     | Asm   |           |           |
| [OSPointer](Module_OSPointer)                 | Asm   | Functional | Internals<sup><a name="footnotereturn-12"></a>[note 1](#foodnote-1)</sup>  |
| [Hourglass](Module_Hourglass)                 | Asm   | Functional<sup><a name="footnotereturn-13"></a>[note 9](#foodnote-hourglass)</sup>  | Functional<sup><a name="footnotereturn-14"></a>[note 9](#foodnote-hourglass)</sup>  |
| [Portable](Module_Portable)                  | Asm   | Prototype | Prototype |
| [FileSwitch](Module_FileSwitch)                | Asm   |           |           |
| [Squash](Module_Squash)                    | Asm/C |           |           |
| [ResourceFS](Module_ResourceFS)                | Asm   | Internals | Internals |
| [ResourceFiler](Module_ResourceFiler)             | Asm   |           |           |
| [Messages](Module_Messages)                  | Asm   |           |           |
| [MessageTrans](Module_MessageTrans)              | Asm   | Functional<sup><a name="footnotereturn-15"></a>[note 13](#foodnote-messagetrans)</sup>  | Functional<sup><a name="footnotereturn-16"></a>[note 13](#foodnote-messagetrans)</sup>  |
| [FSLock](Module_FSLock)                    | Asm   |           |           |
| [TerritoryManager](Module_TerritoryManager)          | Asm   | Functional<sup><a name="footnotereturn-17"></a>[note 16](#foodnote-territory)</sup>  | Functional<sup><a name="footnotereturn-18"></a>[note 16](#foodnote-territory)</sup>  |
| [UK](Module_UK)                        | Asm   |           |           |
| [International](Module_International)             | Asm   |           |           |
| [SerialDeviceDriver](Module_SerialDeviceDriver)        | Asm   |           |           |
| [SerialDeviceSupport](Module_SerialDeviceSupport)       | Asm   |           |           |
| [Mouse](Module_Mouse)                     | Asm   |           |           |
| [SerialMouse](Module_SerialMouse)               | Asm   |           |           |
| [PS2Driver](Module_PS2Driver)                 | Asm   |           |           |
| InternationalKeyboard     | Asm   |           |           |
| [KeyInput](Module_KeyInput)                  | C     | -         | Built     |
| [FileCore](Module_FileCore)                  | Asm   |           |           |
| [ADFS](Module_ADFS)                      | Asm   |           |           |
| [ADFSFiler](Module_ADFSFiler)                 | Asm   |           |           |
| [RamFS](Module_RamFS)                     | Asm   |           |           |
| [RAMFSFiler](Module_RAMFSFiler)                | Asm   |           |           |
| [CDFS](Module_CDFS)                      | Asm   |           |           |
| [CDFSFiler](Module_CDFSFiler)                 | C     | -         |           |
| [DOSFS](Module_DOSFS)                     | C     | -         |           |
| [SystemDevices](Module_SystemDevices)             | Asm   |           |           |
| [PipeFS](Module_PipeFS)                    | Asm   |           |           |
| [AIF](Module_AIF)                       | Asm   |           |           |
| [TransientUtility](Module_TransientUtility)          | Asm   |           |           |
| [BASIC](Module_BASIC)                     | Asm   | Stub<sup><a name="footnotereturn-19"></a>[note 10](#foodnote-srevill)</sup>  |           |
| BASIC64                   | Asm   |           |           |
| [BASICTrans](Module_BASICTrans)                | Asm   |           |           |
| [Obey](Module_Obey)                      | Asm   | Complete<sup><a name="footnotereturn-20"></a>[note 11](#foodnote-jstamp)</sup>       |           |
| [DDEUtils](Module_DDEUtils)                  | Asm   |           |           |
| [PathUtils](Module_PathUtils)                 | C     | -         | Functional |
| [SysLog](Module_SysLog)                    | C     | -         |           |
| [BootCommands](Module_BootCommands)              | C     | -         | Functional<sup><a name="footnotereturn-21"></a>[note 14](#foodnote-bootcmds)</sup>  |
| [GameModes](Module_GameModes)                 | Asm   |           |           |
| [ScreenModes](Module_ScreenModes)               | Asm   |           |           |
| [ScreenBlanker](Module_ScreenBlanker)             | Asm   |           | Investigate          |
| [ScrSaver](Module_ScrSaver)                  | C     | -         |           |
| [SoundDMA](Module_SoundDMA)                  | Asm   |           |           |
| [SoundChannels](Module_SoundChannels)             | Asm   |           |           |
| [WaveSynth](Module_WaveSynth)                 | Asm   |           |           |
| [StringLib](Module_StringLib)                 | Asm   |           |           |
| [Percussion](Module_Percussion)                | Asm   |           |           |
| [SoundScheduler](Module_SoundScheduler)            | Asm   | Internals | Internals |
| [SharedSound](Module_SharedSound)               | Asm   |           |           |
| [SystemBell](Module_SystemBell)                | Asm   | Functional | Functional |
| [DeviceFS](Module_DeviceFS)                  | Asm   |           |           |
| [ParallelDeviceDriver](Module_ParallelDeviceDriver)      | Asm   |           |           |
| [ColourTrans](Module_ColourTrans)               | Asm   |           |           |
| [Draw](Module_Draw)                      | Asm   | Stub      | Stub      |
| [SpriteExtend](Module_SpriteExtend)              | Asm/C |           |           |
| [ColourMap](Module_ColourMap)                 | C     | -         |           |
| [BlendTable](Module_BlendTable)                | C     | -         | Built     |
| [InverseTable](Module_InverseTable)              | Asm   | Functional | Internals |
| [DrawFile](Module_DrawFile)                  | C     | -         | Built<sup><a name="footnotereturn-22"></a>[note 15](#foodnote-drawfile)</sup>  |
| [FontMap](Module_FontMap)                   | C     | -         |           |
| [ZLib](Module_ZLib)                      | C     | -         | Built     |
| [PNG](Module_PNG)                       | C     | -         |           |
| ROMFonts                  | Asm   |           |           |
| [FontManager](Module_FontManager)               | Asm   | Stub      | Stub      |
| [SuperSample](Module_SuperSample)               | Asm   | Functional | Internals |
| [ImageFileConvert](Module_ImageFileConvert)          | C     | -         |           |
| [CompressJPEG](Module_CompressJPEG)              | C     | -         |           |
| [ConvertPNG](Module_ConvertPNG)                | C     | -         |           |
| [ConvertBMP](Module_ConvertBMP)                | C     | -         | Built     |
| [ConvertDoom](Module_ConvertDoom)               | C     | -         | Built     |
| [ConvertGIF](Module_ConvertGIF)                | C     | -         | Built     |
| [ConvertICO](Module_ConvertICO)                | C     | -         | Built     |
| [ConvertPCX](Module_ConvertPCX)                | C     | -         | Built     |
| [ConvertPNM](Module_ConvertPNM)                | C     | -         | Built     |
| [ConvertSprite](Module_ConvertSprite)             | C     | -         |           |
| [ConvertSun](Module_ConvertSun)                | C     | -         | Built     |
| [ConvertXBM](Module_ConvertXBM)                | C     | -         | Built     |
| [ConvertClear](Module_ConvertClear)              | Asm   |           |           |
| [ImageFileRender](Module_ImageFileRender)           | C     | -         | Functional |
| [ImageFileRender_Artworks](Module_ImageFileRender_Artworks)  | C     | -         |           |
| [Zipper](Module_Zipper)                    | C     | -         |           |
| [PrinterBuffer](Module_PrinterBuffer)             | Asm   | Functional | Functional |
| [PDriver](Module_PDriver)                   | Asm   |           |           |
| [PDriverDP](Module_PDriverDP)                 | Asm   |           |           |
| [PDumperSupport](Module_PDumperSupport)            | Asm   |           |           |
| PDumper24                 | Asm   |           |           |
| PDumperCX                 | Asm   |           |           |
| PDumperDM                 | Asm   |           |           |
| PDumperE2                 | Asm   |           |           |
| PDumperIW                 | Asm   |           |           |
| PDumperLJ                 | Asm   |           |           |
| [PDriverPS](Module_PDriverPS)                 | Asm   | Stub<sup><a name="footnotereturn-23"></a>[note 17](#foodnote-pdriverps)</sup>       |           |
| [MakePSFont](Module_MakePSFont)                | Asm   |           |           |
| [RemotePrinterSupport](Module_RemotePrinterSupport)      | C     | -         | Built     |
| RemotePrinterMessages     | Asm   |           |           |
| [WindowManager](Module_WindowManager)             | Asm/C |           |           |
| [Wimp:CommandWindow](Module_WindowManager_CommandWindow)        | Asm   |           |           |
| Wimp:ErrorBox             | Asm   |           |           |
| [Wimp:Fonts](Module_WindowManager_Fonts)                | Asm   |           |           |
| Wimp:IconBorders          | Asm/C |           |           |
| [Wimp:IconRender](Module_WindowManager_IconRender)           | Asm   | Internals | Internals |
| Wimp:Interaction          | Asm   |           |           |
| [Wimp:Introspection](Module_WindowManager_Introspection)        | Asm   |           |           |
| Wimp:Memory               | Asm   |           |           |
| Wimp:Menus                | Asm   |           |           |
| Wimp:Messages             | Asm   |           |           |
| Wimp:Pointer              | Asm   |           |           |
| Wimp:Polling              | Asm   |           |           |
| [Wimp:SWIs](Module_WindowManager_SWIs)                 | Asm   |           |           |
| Wimp:SpritePools          | Asm   |           |           |
| [Wimp:SpriteRender](Module_WindowManager_SpriteRender)         | Asm   | Functional | Functional |
| Wimp:Startup              | Asm   |           |           |
| Wimp:TaskManagement       | Asm   |           |           |
| [Wimp:Templates](Module_WindowManager_Templates)            | Asm   | Functional | Functional |
| [Wimp:TextRender](Module_WindowManager_TextRender)           | Asm   | Functional | Functional |
| Wimp:Tiling               | Asm/C |           |           |
| Wimp:ValidationStrings    | Asm   |           |           |
| Wimp:WindowManagement     | Asm   |           |           |
| Wimp:WindowRender         | Asm/C |           |           |
| Wimp:WindowStacking       | Asm   |           |           |
| [FilterManager](Module_FilterManager)             | Asm   | Internals | Internals |
| [RedrawManager](Module_RedrawManager)             | Asm   |           |           |
| [Desktop](Module_Desktop)                   | Asm   |           |           |
| [IconBorderBeveled](Module_IconBorderBeveled)         | C     | -         | Built     |
| [IconBorderFob](Module_IconBorderFob)             | C     | -         | Built     |
| [IconBorderCrossy](Module_IconBorderCrossy)          | C     | -         | Built     |
| [IconBorderLoop](Module_IconBorderLoop)            | C     | -         | Built     |
| [IconBorderPlainPopping](Module_IconBorderPlainPopping)    | C     | -         | Built     |
| [IconBorderPlain](Module_IconBorderPlain)           | C     | -         | Built     |
| [IconBorderRound](Module_IconBorderRound)           | C     | -         |           |
| [TaskManager](Module_TaskManager)               | Asm   |           |           |
| [ShellCLI](Module_ShellCLI)                  | Asm   | Internals | Internals |
| [DisplayManager](Module_DisplayManager)            | Asm   |           |           |
| [DragASprite](Module_DragASprite)               | Asm   |           |           |
| [DragAnObject](Module_DragAnObject)              | Asm   |           |           |
| [Filer](Module_Filer)                     | Asm/C |           |           |
| [FilerSWIs](Module_FilerSWIs)                 | Asm   |           |           |
| [Filer_Action](Module_Filer_Action)              | C     | -         |           |
| [Free](Module_Free)                      | Asm   | Investigate | Investigate |
| [Pinboard](Module_Pinboard)                  | Asm   |           |           |
| [ClipboardHolder](Module_ClipboardHolder)           | C     | -         |           |
| [WindowScroll](Module_WindowScroll)              | C     | -         |           |
| [ColourPicker](Module_ColourPicker)              | C     | -         |           |
| [TaskWindow](Module_TaskWindow)                | Asm   |           |           |
| [NetI](Module_NetI)                      | Asm   |           |           |
| [NetFS](Module_NetFS)                     | Asm   |           |           |
| [NetStatus](Module_NetStatus)                 | Asm   | Functional | Functional |
| [NetFiler](Module_NetFiler)                  | Asm   |           |           |
| [NetPrint](Module_NetPrint)                  | Asm   |           |           |
| [MbufManager](Module_MbufManager)               | Asm   |           |           |
| [Internet](Module_Internet)                  | C     | -         |           |
| [InetServices](Module_InetServices)              | C     | -         |           |
| [Resolver](Module_Resolver)                  | C     | -         |           |
| [MimeMap](Module_MimeMap)                   | C     | Built     | Built     |
| [InternetTime](Module_InternetTime)              | C     | -         |           |
| [InetConfigure](Module_InetConfigure)             | C     | -         |           |
| [DHCPClient](Module_DHCPClient)                | C     | -         |           |
| [ZeroConf](Module_ZeroConf)                  | C     | -         |           |
| [RouterDiscovery](Module_RouterDiscovery)           | C     | -         |           |
| [Freeway](Module_Freeway)                   | C     | -         |           |
| [FreewayHosts](Module_FreewayHosts)              | C     | -         |           |
| [ShareFS](Module_ShareFS)                   | C     | -         |           |
| LanManFS                  | C     | -         |           |
| [Toolbox](Module_Toolbox)                   | C     | -         |           |
| [Window](Module_Window)                    | C     | -         |           |
| [Menu](Module_Menu)                      | C     | -         |           |
| [Iconbar](Module_Iconbar)                   | C     | -         |           |
| [ColourDbox](Module_ColourDbox)                | C     | -         |           |
| [ColourMenu](Module_ColourMenu)                | C     | -         |           |
| [DCS](Module_DCS)                       | C     | -         |           |
| [FileInfo](Module_FileInfo)                  | C     | -         |           |
| [FontDbox](Module_FontDbox)                  | C     | -         |           |
| [FontMenu](Module_FontMenu)                  | C     | -         |           |
| [PrintDbox](Module_PrintDbox)                 | C     | -         |           |
| [ProgInfo](Module_ProgInfo)                  | C     | -         |           |
| [SaveAs](Module_SaveAs)                    | C     | -         |           |
| [Scale](Module_Scale)                     | C     | -         |           |
| GDivider                  | C     | -         |           |
| [ToolAction](Module_ToolAction)                | C     | -         |           |
| TextGadgets               | C     | -         |           |
| ImageFileGadget           | C     | -         |           |
| CDFSResources             | Asm   |           |           |
| [CDFSdriver](Module_CDFSdriver)                | Asm   |           |           |
| [CDFSSoftATAPI](Module_CDFSSoftATAPI)             | Asm   |           |           |
| CDFSSoftChinonEESOX       | Asm   |           |           |
| CDFSSoftHitachiEESOX      | Asm   |           |           |
| CDFSSoftPhilipsEESOX      | Asm   |           |           |
| CDFSSoftSonyEESOX         | Asm   |           |           |
| CDFSSoftToshibaEESOX      | Asm   |           |           |
| [LegacyBBC](Module_LegacyBBC)                 | Asm   |           |           |
| [LegacyScreen](Module_LegacyScreen)              | Asm   |           |           |
| [BBCEconet](Module_BBCEconet)                 | Asm   |           |           |
| [Joystick](Module_Joystick)                  | Asm   | Prototype | Prototype |
| [SpriteUtils](Module_SpriteUtils)               | Asm   | Stub<sup><a name="footnotereturn-24"></a>[note 8](#foodnote-spriteutils)</sup>  | Stub<sup><a name="footnotereturn-25"></a>[note 8](#foodnote-spriteutils)</sup>  |
| [OwnerBanner](Module_OwnerBanner)               | Asm   | Functional<sup><a name="footnotereturn-26"></a>[note 7](#foodnote-ownerbanner)</sup>  | Functional<sup><a name="footnotereturn-27"></a>[note 7](#foodnote-ownerbanner)</sup>  |
| [IRQUtils](Module_IRQUtils)                  | Asm   |           |           |
| [WindowUtils](Module_WindowUtils)               | Asm   |           |           |
| [CallASWI](Module_CallASWI)                  | Asm   |           |           |
| [BootNet](Module_BootNet)                   | Asm   |           |           |
| [AUNMsgs](Module_AUNMsgs)                   | Asm   |           |           |
| !Alarm                    | BASIC |           |           |
| [LibraryHelp](Module_LibraryHelp)               | C     | -         | Functional     |
| [ErrorLog](Module_ErrorLog)                  | C     | -         | Built     |

### New ROM modules

| Name                      | C-state   | 64-state  |
|---------------------------|-----------|-----------|
| [SystemVarsDefaults](Module_SystemVarsDefaults)        | Functional     | Functional     |


### System modules

| Name                      | Lang  | C-state   | 64-state  |
|---------------------------|-------|-----------|-----------|
| [RateTracker](Module_RateTracker)               | C     | -         | Built     |

(to be updated)


### Additional modules

| Name                      | Lang  | C-state   | 64-state  |
|---------------------------|-------|-----------|-----------|
| [IconBorderBeveled](Module_IconBorderBeveled)         | C     | -         | Built     |
| [IconBorderCrossy](Module_IconBorderCrossy)          | C     | -         | Built     |
| [IconBorderFob](Module_IconBorderFob)             | C     | -         | Built     |
| [IconBorderPlain](Module_IconBorderPlain)           | C     | -         | Built     |
| [IconBorderPlainPopping](Module_IconBorderPlainPopping)    | C     | -         | Built     |
| [IconBorderSkins](Module_IconBorderSkins)           | C     | -         | Built     |



<sup><a name="foodnote-1"></a>note 1</sup>: Vector claims are not supported yet in RISC OS Pyromaniac or CMunge. [⏎](#footnotereturn-0) [⏎](#footnotereturn-1) [⏎](#footnotereturn-2) [⏎](#footnotereturn-11) [⏎](#footnotereturn-12)


<sup><a name="foodnote-cmungehelp"></a>note 2</sup>: CMunge does not support help code yet. [⏎](#footnotereturn-3) [⏎](#footnotereturn-4) [⏎](#footnotereturn-5) [⏎](#footnotereturn-6)

<sup><a name="foodnote-cmungegeneric"></a>note 3</sup>: CMunge does not support generic veneers yet.

<sup><a name="foodnote-debugger"></a>note 4</sup>: Debugger Functional in 32bit and 64bit, and decodes ARM, Thumb and AArch64. [⏎](#footnotereturn-9) [⏎](#footnotereturn-10)

<sup><a name="foodnote-arm"></a>note 5</sup>: Stub created which has a dummy *Command and that's it. [⏎](#footnotereturn-7)

<sup><a name="foodnote-buffermanager"></a>note 6</sup>: Buffer vectors InsV, RemV, CnPV have very poor interfaces, which should not be propagated into RISC OS 64. [⏎](#footnotereturn-8)

<sup><a name="foodnote-ownerbanner"></a>note 7</sup>: Only the text part of the banner is currently implemented. [⏎](#footnotereturn-26) [⏎](#footnotereturn-27)

<sup><a name="foodnote-spriteutils"></a>note 8</sup>: Does not support the vector handling yet. [⏎](#footnotereturn-24) [⏎](#footnotereturn-25)

<sup><a name="foodnote-hourglass"></a>note 9</sup>: Hourglass still has assembler code, but this has been ported to AArch64 (within a Python generation process). [⏎](#footnotereturn-13) [⏎](#footnotereturn-14)

<sup><a name="foodnote-srevill"></a>note 10</sup>: Being worked on by Steve Revill. [⏎](#footnotereturn-19)

<sup><a name="foodnote-jstamp"></a>note 11</sup>: Completed by Julie Stamp. [⏎](#footnotereturn-20)

<sup><a name="foodnote-crash"></a>note 12</sup>: Current crashes when run.

<sup><a name="foodnote-messagetrans"></a>note 13</sup>: Missing dictionary calls. [⏎](#footnotereturn-15) [⏎](#footnotereturn-16)

<sup><a name="foodnote-bootcmds"></a>note 14</sup>: BootCommands works, but its implementation isn't sane for the `AppSize` command at all - it manipulates the RMA, not the application slot size. [⏎](#footnotereturn-21)

<sup><a name="foodnote-drawfile"></a>note 15</sup>: Built but doesn't work as the structures are not the right sizes in memory. Also doesn't have any colour mapping or IFC support. [⏎](#footnotereturn-22)

<sup><a name="foodnote-territory"></a>note 16</sup>: The TerritoryManager has been converted to C according to RISC OS Open's announcement in March 2026. [⏎](#footnotereturn-17) [⏎](#footnotereturn-18)

<sup><a name="foodnote-pdriverps"></a>note 17</sup>: Piers Wombwell has code which will manage the [PDriverPS](https://www.riscosopen.org/forum/forums/13/topics/20400) and others on the way; no build yes. [⏎](#footnotereturn-23)

### ROM resources

| Name          | Filetype  | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|-----------|
| BootMenu      | Absolute  | C         | -         | Functional<sup><a name="footnotereturn-28"></a>[note 18](#foodnote-network)</sup> <sup><a name="footnotereturn-29"></a>[note 19](#foodnote-link)</sup>  |
| Repeat        | Absolute  | C         | -         |           |


<sup><a name="foodnote-network"></a>note 18</sup>: Network libraries are not currently implemented, so no networking is available. [⏎](#footnotereturn-28) [⏎](#footnotereturn-40) [⏎](#footnotereturn-41) [⏎](#footnotereturn-42) [⏎](#footnotereturn-45)

<sup><a name="foodnote-link"></a>note 19</sup>: Linking isn't available so dynamic loaded entries are not possible. [⏎](#footnotereturn-29)


### Library files

| Name          | Filetype  | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|-----------|
| ForHooks      | Absolute  | C         | -         | Built     |
| ImgConvert    | Absolute  | C         | -         | Built     |
| MiniJTran     | Absolute  | C         | -         | Built     |
| AddApp        | Utility   | Asm       |           |           |
| AppSize       | Utility   | Asm       |           |           |
| CDReinit      | Utility   | Asm       |           |           |
| ClrMonitor    | Absolute  | C         | -         | Built     |
| Do            | Utility   | Asm       |           |           |
| FontChange    | BASIC     | Script    |           |           |
| ForHooks      | Absolute  | C         | -         | Built     |
| HOff          | BASIC     | Script    |           |           |
| HOn           | BASIC     | Script    | -         | Built     |
| IfThere       | Utility   | Asm       |           |           |
| LoadCMOS      | Absolute  | C         | -         | <sup><a name="footnotereturn-30"></a>[note 20](#foodnote-libsupport)</sup>  |
| MD5Hash       | Absolute  | C         | -         | Built     |
| MiniGZip      | Absolute  | C         | -         | <sup><a name="footnotereturn-31"></a>[note 26](#foodnote-libzlib)</sup>  |
| MiniGrep      | Absolute  | C         | -         | Built     |
| MiniUnzip     | Absolute  | C         | -         | Built     |
| MiniZip       | Absolute  | C         | -         | Built     |
| Repeat        | Absolute  | C         | -         | <sup><a name="footnotereturn-32"></a>[note 21](#foodnote-csystem)</sup>  |
| SafeLogon     | Absolute  | C         | -         | Built     |
| ScanLibs      | BASIC     | Script    | -         | Built     |
| SysPaths      | Absolute  | C         | -         | <sup><a name="footnotereturn-33"></a>[note 20](#foodnote-libsupport)</sup>  |
| X             | Utility   | Asm       |           |           |


<sup><a name="foodnote-libsupport"></a>note 20</sup>: The support library doesn't currently build for 64-bit. [⏎](#footnotereturn-30) [⏎](#footnotereturn-33) [⏎](#footnotereturn-34)

<sup><a name="foodnote-csystem"></a>note 21</sup>: The system() call is not currently implemented for 64-bit. [⏎](#footnotereturn-32) [⏎](#footnotereturn-35)

### Boot utilities

| Name          | Filetype  | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|-----------|
| AddToRMA      | Utility   | Asm       |           |           |
| BandLimit     | Absolute  | C         | -         | Built     |
| [BootLog](Module_BootLog)       | Module    | C         | -         | Built     |
| BootRun       | Obey      | Script    |           |           |
| BootVars      | Absolute  | C         | -         | <sup><a name="footnotereturn-34"></a>[note 20](#foodnote-libsupport)</sup>  |
| CheckMouse    | Absolute  | C         | -         | Built     |
| DeskCheck     | BASIC     | Script    |           |           |
| DeskRun       | Obey      | Script    |           |           |
| [Desktop](Module_Desktop)       | Desktop   | Script    |           |           |
| [ErrorLog](Module_ErrorLog)      | Module    | C         | -         | Built     |
| FileCoreCheck | Absolute  | C         | -         | <sup><a name="footnotereturn-35"></a>[note 21](#foodnote-csystem)</sup>  |
| FreePool      | Utility   | Asm       |           |           |
| HWScan        | Absolute  | C         | -         | Built     |
| [LibraryHelp](Module_LibraryHelp)   | Module    | C         | -         | Functional     |
| MemFix        | Module    | Asm       |           |           |
| [AppPatcher](Module_AppPatcher)    | Module    | C         | -         |           |
| SetChoices    | Obey      | Script    |           |           |
| ShrinkRMA     | Utility   | Asm       |           |           |
| Softload      | Absolute  | C         | -         |           |
| UnplugTbox    | BASIC     | Script    | -         |           |
| VProtect      | Module    | Binary    |           |           |


## Libraries

Libraries have a slightly different lifecycle, as they don't produce a tool or module themselves which is usable, but are used by others. As such, the `Built` state indicates that the library has been exported and is available for use - but that it hasn't been validated that it works properly.

| Name          | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|
| C library     | C/Asm     | -         | Functional<sup><a name="footnotereturn-36"></a>[note 22](#foodnote-clib)</sup>  |
| OSLib         | DSL/Asm   |           | Complete<sup><a name="footnotereturn-37"></a>[note 23](#foodnote-oslib)</sup>  |
| Base64        | C         | -         | Built   |
| ANTMemLib     | C         | -         | |
| AOFLink       | C         | -         | <sup><a name="footnotereturn-38"></a>[note 24](#foodnote-aoflink)</sup>  |
| Asm           | Asm       |           | |
| AsmDebug      | Asm       |           | |
| Base64        | C         | -         | Built |
| CLX           | C         | -         | Built |
| Configure     | C         | -         | <sup><a name="footnotereturn-39"></a>[note 25](#foodnote-libtoolbox)</sup>  |
| DES           | C         | -         | Built |
| Desk          | C         | -         | |
| DeskLib       | C         | -         | |
| FindResolver  | C         | -         | <sup><a name="footnotereturn-40"></a>[note 18](#foodnote-network)</sup>  |
| Fortify       | C         | -         | Built |
| GResolve      | C         | -         | <sup><a name="footnotereturn-41"></a>[note 18](#foodnote-network)</sup>  |
| GetOpt        | C         | -         | Built |
| IFCLib        | C         | -         | Built |
| INIRead       | C         | -         | Built |
| Interact      | C         | -         | Built |
| Interfaces    | C         | -         | <sup><a name="footnotereturn-42"></a>[note 18](#foodnote-network)</sup>  |
| JBacktrace    | C         | -         | <sup><a name="footnotereturn-43"></a>[note 28](#foodnote-architecture)</sup>  |
| JavaScript    | C         | -         | |
| LongLong      | C         | -         | |
| MD5           | C         | -         | Built |
| MemCheck      | C         | -         | <sup><a name="footnotereturn-44"></a>[note 28](#foodnote-architecture)</sup>  |
| MiniDump      | C         | -         | |
| ModMalloc     | C         | -         | |
| ModuleTask    | Asm       |           | |
| ModuleWrap    | Asm       |           | |
| PBTS          | C         | -         | |
| PlainArgv     | C         | -         | |
| [PNG](Module_PNG)           | C         | -         | |
| RISC_OSLibSA  | C         | -         | Built |
| ROLib         | C         | -         | Built |
| RegExp        | C         | -         | Built |
| [Resolver](Module_Resolver)      | C         | -         | <sup><a name="footnotereturn-45"></a>[note 18](#foodnote-network)</sup>  |
| SCLStubsG     | C         | -         | <sup><a name="footnotereturn-46"></a>[note 28](#foodnote-architecture)</sup>  |
| SHA1          | C         | -         | Built |
| SQLite        | C         | -         | |
| Support       | C         | -         | Built<sup><a name="footnotereturn-47"></a>[note 27](#foodnote-support)</sup>  |
| TCPIPLibs     | C         | -         | |
| TGRlib        | C         | -         | |
| TIFF          | C         | -         | |
| [TaskWindow](Module_TaskWindow)    | C         | -         | <sup><a name="footnotereturn-48"></a>[note 25](#foodnote-libtoolbox)</sup>  |
| Throwback     | C         | -         | Built |
| URLFetch      | C         | -         | Built |
| WebImage:WebImage | C     | -         | Built |
| WebImage:XBM      | C     | -         | Built |
| WebImage:GIF      | C     | -         | Built |
| WimpKeyName   | C         | -         | Built |
| [Zipper](Module_Zipper)        | C         | -         | Built |
| [ZLib](Module_ZLib)          | C         | -         |  |
| mDNSCore      | C         | -         | Built |


<sup><a name="foodnote-clib"></a>note 22</sup>: C library has been reimplemented, using open source and custom components. [⏎](#footnotereturn-36)

<sup><a name="foodnote-oslib"></a>note 23</sup>: OSLib for RISC OS 64 is now complete. [⏎](#footnotereturn-37)


<sup><a name="foodnote-aoflink"></a>note 24</sup>: AOFLink isn't relevant for 64-bit. [⏎](#footnotereturn-38)

<sup><a name="foodnote-libtoolbox"></a>note 25</sup>: Requires Toolbox libraries. [⏎](#footnotereturn-39) [⏎](#footnotereturn-48)

<sup><a name="foodnote-libzlib"></a>note 26</sup>: Requires ZLib library. [⏎](#footnotereturn-31)

<sup><a name="foodnote-support"></a>note 27</sup>: Support library is mostly built with a few internal libs missing. [⏎](#footnotereturn-47)

<sup><a name="foodnote-architecture"></a>note 28</sup>: Isn't relevant for AArch64? [⏎](#footnotereturn-43) [⏎](#footnotereturn-44) [⏎](#footnotereturn-46)


## Tools

The tools for developing 64-bit components need to be created.
The table below shows information about various tools and their support:

* *Tool*: Describes the intent of the tool.
* *Name*: The particular variant of the tool described.
* *Lang*: The implementation language (if relevant).
* *C-state*: The status of the RISC OS implementation for 32bit.
* *64-state*: The status of the RISC OS implementation for 64bit.
* *Linux*: The status of a Linux version of the tool.
* *Mac*: The status of the Mac version of the tool.
* *Windows*: The status of the Windows version of the tool.

### Primary toolchain

| Tool          | Name                   | Lang      | C-state   | 64-state       | Linux                    | Mac                  | Windows        |
|---------------|------------------------|-----------|-----------|----------------|--------------------------|----------------------|----------------|
| C Compiler    | cc (Norcroft)          | C         | -         | N/A<sup><a name="footnotereturn-49"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| C Compiler    | gcc (GCC)              | C         |           | N/A<sup><a name="footnotereturn-50"></a>[note 35](#foodnote-gcc)</sup>       | Functional<sup><a name="footnotereturn-51"></a>[note 42](#foodnote-riscos64-cc)</sup>  | Via Docker           | Via WSL?       |
| C Compiler    | tcc (as compiler)      | C         |           | Functional<sup><a name="footnotereturn-52"></a>[note 36](#foodnote-tcc)</sup>  | No                     | Functional<sup><a name="footnotereturn-53"></a>[note 36](#foodnote-tcc)</sup>      |                |
| C++ Compiler  | c++ (Norcroft)         | C         | -         | N/A<sup><a name="footnotereturn-54"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-55"></a>[note 30](#foodnote-cfront)</sup>  | N/A             | N/A                  | N/A            |
| Assembler     | objasm (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-56"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Assembler     | gas (GCC)              | C         |           | N/A<sup><a name="footnotereturn-57"></a>[note 37](#foodnote-gas)</sup>       | Functional<sup><a name="footnotereturn-58"></a>[note 43](#foodnote-riscos64-objasm)</sup>   | Via Docker      | Via WSL?       |
| Linker        | link (Norcroft)        | C         | -         | N/A<sup><a name="footnotereturn-59"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Linker        | ld (BinUtils)          | C         |           | N/A<sup><a name="footnotereturn-60"></a>[note 38](#foodnote-ld)</sup>        | Functional<sup><a name="footnotereturn-61"></a>[note 44](#foodnote-riscos64-link)</sup>     | Via Docker      | Via WSL?       |
| Linker        | tcc (as linker)        | C         |           | Built<sup><a name="footnotereturn-62"></a>[note 36](#foodnote-tcc)</sup>     | No                       | Built<sup><a name="footnotereturn-63"></a>[note 36](#foodnote-tcc)</sup>           |                |
| Lib maker     | libfile (Norcroft)     | C         | -         | N/A<sup><a name="footnotereturn-64"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Lib maker     | makealf                | C         | -         | N/A<sup><a name="footnotereturn-65"></a>[note 39](#foodnote-makealf)</sup>   | N/A                      | N/A                  | N/A            |
| Lib maker     | ar (BinUtils)          | C         |           | N/A<sup><a name="footnotereturn-66"></a>[note 40](#foodnote-ar)</sup>        | Functional<sup><a name="footnotereturn-67"></a>[note 45](#foodnote-riscos64-libfile)</sup>  | Via Docker      | Via WSL?       |
| Module header | cmhg (Norcroft)        | C         | -         | N/A<sup><a name="footnotereturn-68"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-69"></a>[note 31](#foodnote-cmhg)</sup>  | N/A               | N/A                  | N/A            |
| Module header | cmunge                 | C         | -         | Functional<sup><a name="footnotereturn-70"></a>[note 34](#foodnote-cmunge)</sup>  | Functional          | Functional           | N/A            |
| Make tool     | amu (Norcroft)         | C         | -         | N/A<sup><a name="footnotereturn-71"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Make tool     | make (GNU)             | C         |           | N/A<sup><a name="footnotereturn-72"></a>[note 41](#foodnote-make)</sup>      | Functional<sup><a name="footnotereturn-73"></a>[note 41](#foodnote-make)</sup>         | Functional<sup><a name="footnotereturn-74"></a>[note 41](#foodnote-make)</sup>     | Via WSL?       |
| AOF-to-C      | aoftoc (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-75"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Bin-to-AOF    | binaof (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-76"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Decode AOF    | decaof (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-77"></a>[note 29](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Code compress | squeeze (Norcroft)     | C         | -         | N/A<sup><a name="footnotereturn-78"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-79"></a>[note 33](#foodnote-squeeze)</sup>  | N/A            | N/A                  | N/A            |
| Code compress | modsqz (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-80"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-81"></a>[note 32](#foodnote-modsqz)</sup>  | N/A             | N/A                  | N/A            |

### Additional tools

| Tool         | Name                   | Lang      | C-state   | 64-state       | Linux                    | Mac                  | Windows        |
|--------------|------------------------|-----------|-----------|----------------|--------------------------|----------------------|----------------|
| Perl         | perl (5.001)           | C         | -         | Functional<sup><a name="footnotereturn-82"></a>[note 46](#foodnote-perl)</sup>  |                       |                      |                |
| Fortran      | GNU Fortran            | C         | -         |                | Functional<sup><a name="footnotereturn-83"></a>[note 47](#foodnote-riscos64-fortran)</sup>  |                 |                |
| Pascal       | P2C (Gillespie)        | C         | -         |                | Functional<sup><a name="footnotereturn-84"></a>[note 48](#foodnote-riscos64-pascal)</sup>  | Functional<sup><a name="footnotereturn-85"></a>[note 48](#foodnote-riscos64-pascal)</sup>  |                |
| Rust         | Rust                   | C         | -         |                | Prototype<sup><a name="footnotereturn-86"></a>[note 49](#foodnote-rust)</sup>          |                 |                |
| Detokeniser  | basicdetokenise        | C         | -         |                |                          |                      |                |
| Tokeniser    | basictokenise          | Perl      |           |                | Functional               | Functional           |                |
| Parser gen   | bison                  | C         | -         | Built<sup><a name="footnotereturn-87"></a>[note 50](#foodnote-bison)</sup>   |                          |                      |                |
| OSLib gen    | defmod                 | C         | -         |                | N/A<sup><a name="footnotereturn-88"></a>[note 52](#foodnote-defmod)</sup>              |                      |                |
| OSLib gen    | oslib parser           | Python    |           |                | Functional<sup><a name="footnotereturn-89"></a>[note 52](#foodnote-defmod)</sup>       | Works<sup><a name="footnotereturn-90"></a>[note 52](#foodnote-defmod)</sup>        |                |
| Lex analyser | flex                   | C         | -         | Built<sup><a name="footnotereturn-91"></a>[note 51](#foodnote-flex)</sup>    |                          |                      |                |
| Header maker | hdrtoh                 | Perl      |           |                |                          |                      |                |
| Cat file     | kitten                 | C         | -         | Functional<sup><a name="footnotereturn-92"></a>[note 54](#foodnote-kitten)</sup>  |                     |                      |                |
| Mod decoder  | modservices            | C         | -         | Functional<sup><a name="footnotereturn-93"></a>[note 55](#foodnote-modservices)</sup>  |                |                      |                |
| Stream edit  | sed                    | C         | -         | Built<sup><a name="footnotereturn-94"></a>[note 56](#foodnote-sed)</sup>     |                          |                      |                |
| Version Trans | vtranslate            | C         | -         | Functional<sup><a name="footnotereturn-95"></a>[note 57](#foodnote-vtranslate)</sup> |                  |                      |                |
| Binary includes | binaof              | C         | -         | N/A<sup><a name="footnotereturn-96"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-97"></a>[note 58](#foodnote-binaof)</sup>  | N/A             | N/A                  | N/A            |
| Resource mods | modgen                | C         | -         | Functional<sup><a name="footnotereturn-98"></a>[note 59](#foodnote-modgen)</sup>  | N/A                 | N/A                  | N/A            |
| Resource includes | resgen            | C         | -         | N/A<sup><a name="footnotereturn-99"></a>[note 29](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-100"></a>[note 60](#foodnote-resgen)</sup>  | N/A             | N/A                  | N/A            |

See also [Languages](https://github.com/gerph/riscos64-status/wiki/Languages)


<sup><a name="foodnote-norcroft"></a>note 29</sup>: The Norcroft toolchain only builds 32-bit binaries, so it is not useful to port this to RISC OS 64. As other compilers exist for AArch64 code, it is more sensible to use them instead of updating the aging Norcroft toolchain. [⏎](#footnotereturn-49) [⏎](#footnotereturn-54) [⏎](#footnotereturn-56) [⏎](#footnotereturn-59) [⏎](#footnotereturn-64) [⏎](#footnotereturn-68) [⏎](#footnotereturn-71) [⏎](#footnotereturn-75) [⏎](#footnotereturn-76) [⏎](#footnotereturn-77) [⏎](#footnotereturn-78) [⏎](#footnotereturn-80) [⏎](#footnotereturn-96) [⏎](#footnotereturn-99)

<sup><a name="foodnote-cfront"></a>note 30</sup>: CFront hasn't even been attempted, as it is ancient and doesn't really support modern C++. It also doesn't built itself with C++ compilers. [⏎](#footnotereturn-55)

<sup><a name="foodnote-cmhg"></a>note 31</sup>: CMHG constructs the module header from binary code fragments, which would need to have significant changes to make it work with AArch64. CMunge is a better solution as it creates assembler files which can be examined and modified easily. [⏎](#footnotereturn-69)

<sup><a name="foodnote-modsqz"></a>note 32</sup>: Code compression is redundant these days as disc is cheap and fast. [⏎](#footnotereturn-81)

<sup><a name="foodnote-squeeze"></a>note 33</sup>: Code compression is redundant these days as disc is cheap and fast. [⏎](#footnotereturn-79)

<sup><a name="foodnote-cmunge"></a>note 34</sup>: CMunge has been updated to generate AArch64 module headers. Not all the interfaces are complete; in particular vector handlers cannot claim the vector as yet. [⏎](#footnotereturn-70)

<sup><a name="foodnote-gcc"></a>note 35</sup>: GCC has not been ported to RISC OS 64. [⏎](#footnotereturn-50)

<sup><a name="foodnote-tcc"></a>note 36</sup>: TCC has been ported to RISC OS 64 and demonstrated to create objects that are linkable. It can be compiled for macOS and will create code suitable for use on RISC OS 64. [⏎](#footnotereturn-52) [⏎](#footnotereturn-53) [⏎](#footnotereturn-62) [⏎](#footnotereturn-63)

<sup><a name="foodnote-gas"></a>note 37</sup>: GAS has not been ported to RISC OS 64. GAS has an ugly syntax, but can be used to build AArch64 binaries on other platforms. [⏎](#footnotereturn-57)

<sup><a name="foodnote-ld"></a>note 38</sup>: ld has not been ported to RISC OS 64. [⏎](#footnotereturn-60)

<sup><a name="foodnote-makealf"></a>note 39</sup>: MakeALF only operates on ALF files so has not been ported to RISC OS 64. [⏎](#footnotereturn-65)

<sup><a name="foodnote-ar"></a>note 40</sup>: ar has not been ported to RISC OS 64. [⏎](#footnotereturn-66)

<sup><a name="foodnote-make"></a>note 41</sup>: GNU make has not been ported to RISC OS 64. It can be used to orchestrate the building of AArch64 binaries for use with RISC OS 64 on other platforms, as a native tool. [⏎](#footnotereturn-72) [⏎](#footnotereturn-73) [⏎](#footnotereturn-74)

<sup><a name="foodnote-riscos64-cc"></a>note 42</sup>: The `riscos64-cc` tool has been created as a wrapper around `gcc` which sets up the necessary environment for building RISC OS 64 binaries. [⏎](#footnotereturn-51)

<sup><a name="foodnote-riscos64-objasm"></a>note 43</sup>: The `riscos64-objasm` tool has been created as a wrapper around `objasm2gas` and `as` which translates sources in `objasm` format to those that can be used by `as`, as ObjAsm is a much more familiar format for RISC OS users. [⏎](#footnotereturn-58)

<sup><a name="foodnote-riscos64-link"></a>note 44</sup>: The `riscos64-link` tool has been created as a wrapper around `ld` (with other tooling for function signatures and relocation code) to build RISC OS 64 binaries (AIF, RMF, Utility). [⏎](#footnotereturn-61)

<sup><a name="foodnote-riscos64-libfile"></a>note 45</sup>: The `riscos64-libfile` tool has been created as a wrapper around `ar`, which has `libfile` syntax to create libraries for RISC OS 64 (as a syntactic sugar). [⏎](#footnotereturn-67)

<sup><a name="foodnote-perl"></a>note 46</sup>: Perl in RISC OS 64 is functional, but cannot invoke commands due to the lack of `system` in the C library. [⏎](#footnotereturn-82)

<sup><a name="foodnote-riscos64-fortran"></a>note 47</sup>: GNU Fortran has not been ported to RISC OS 64. The Linux version can be used to build Fortran binaries to run on RISC OS 64. [⏎](#footnotereturn-83)

<sup><a name="foodnote-riscos64-pascal"></a>note 48</sup>: P2C can be used to convert Pascal to C, which is then compiled by either the Norcroft or GNU compiler to create runnable code. Module code has been made work in the past but has not been tested. [⏎](#footnotereturn-84) [⏎](#footnotereturn-85)

<sup><a name="foodnote-rust"></a>note 49</sup>: Prototype code has been built into a RISC OS AIF file from within Rust, and run on RISC OS 64. [⏎](#footnotereturn-86)

<sup><a name="foodnote-bison"></a>note 50</sup>: Bison has been built but not tested in its built form. [⏎](#footnotereturn-87)

<sup><a name="foodnote-flex"></a>note 51</sup>: Flex has been built but not tested in its built form. [⏎](#footnotereturn-91)

<sup><a name="foodnote-defmod"></a>note 52</sup>: Defmod relies on AArch32 output, so is not useful for AArch64. [⏎](#footnotereturn-88) [⏎](#footnotereturn-89) [⏎](#footnotereturn-90)

<sup><a name="foodnote-oslib-parser"></a>note 53</sup>: The Python OSLib Parser can generate AArch64 code from OSLib def files.

<sup><a name="foodnote-kitten"></a>note 54</sup>: A small version of cat. [⏎](#footnotereturn-92)

<sup><a name="foodnote-modservices"></a>note 55</sup>: Lists services used by modules. For AArch64 this is only dispatched through a table, so is trivial to decode. [⏎](#footnotereturn-93)

<sup><a name="foodnote-sed"></a>note 56</sup>: SEd has been built but not tested in its built form. [⏎](#footnotereturn-94)

<sup><a name="foodnote-vtranslate"></a>note 57</sup>: Version number translator has been built and works. [⏎](#footnotereturn-95)

<sup><a name="foodnote-binaof"></a>note 58</sup>: BinAOF creates AOF files directly, so isn't useful for non-32bit systems. Similar tools like `bin2c` might be a suitable alternative in the future. [⏎](#footnotereturn-97)

<sup><a name="foodnote-modgen"></a>note 59</sup>: ModGen creates a module which just contains resources (like the Messages module). [⏎](#footnotereturn-98)

<sup><a name="foodnote-resgen"></a>note 60</sup>: ResGen builds resource contents that we can register, but as an AOF file. It would be handy to replace this with a tool that created ELF as well. [⏎](#footnotereturn-100)

The Docker build environment provides the build tooling for 32bit and 64bit systems.
The environment is functional as a tooling environment for building applications, utilities and modules.
It currently uses GCC 12 (crosstool-NG-1.26.0).


### Norcroft tools

This section lists the build system components from the regular Norcroft toolchain used on RISC OS, and how they have been addressed with the 64-bit world.

* `amu` - make tool

  Makefile tools can use the standard GNU `make`. Or RISC OS AMU if necessary.

* `cc` - C compiler

  Norcroft is not necessary; GNU `gcc` will work fine. CLI transform can be used
  to manipulate the command line to handle RISC OS style filenames.

* `objasm` - Assembler

  Norcroft is not necessary; GNU `as` will work fine. However, `as` has ugly
  syntax, so a wrapper can be provided which transforms `objasm` syntax into `as`
  assembler.

* `link` - Linker

  Norcroft is not necessary; GNU `ld` will work fine, with a suitable linker
  script. Function signatures can be added with post-processing. Run time
  relocation can be added as necessary.

* `cmhg` - Module header generator

  Norcroft is not necessary; CMunge can be used, with suitable modifications.

  Outstanding issues: Not all interfaces implemented yet.

* `squeeze`/`modsqz` - binary compressor

  Not required, as disk space is cheap, and transmission time is low.



## Services

* RISC OS Pyromaniac demo shell - example RISC OS environment.

  Available in 32bit and 64bit variants, with example applications present.

* RISC OS Build service - API for building RISC OS applications.

  Can run RISC OS Pyromaniac in 32-bit and 64-bit environments, allowing testing
  of built RISC OS 64-bit utilities, absolutes and modules.
