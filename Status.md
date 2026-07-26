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

| Name | Lang | C-state | 64-state | Claimant | Source |
|------|------|---------|----------|----------|--------|
| Kernel:SystemInit | Asm |  |  |  |  |
| [Kernel:Introspection](Module_Kernel_Introspection) | Asm | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-kernel-introspection) |
| [Kernel:Vectors](Module_Kernel_Vectors) | Asm |  |  | Gerph |  |
| [Kernel:Modules](Module_Kernel_Modules) | Asm |  |  |  |  |
| Kernel:SWIs | Asm |  |  |  |  |
| [Kernel:OSByte](Module_Kernel_OSByte) | Asm |  |  |  |  |
| [Kernel:OSWord](Module_Kernel_OSWord) | Asm |  |  |  |  |
| [Kernel:Heap](Module_Kernel_Heap) | Asm | Internals | Internals | Gerph |  |
| [Kernel:MemManagement](Module_Kernel_MemManagement) | Asm | Stub | Stub | Gerph |  |
| Kernel:DAs | Asm |  |  |  |  |
| [Kernel:VDU](Module_Kernel_VDU) | Asm | Stub | Stub | Gerph |  |
| Kernel:Graphics | Asm |  |  |  |  |
| [Kernel:Sprites](Module_Kernel_Sprites) | Asm | Internals | Internals<sup>[note 1](#status-note-1)</sup> | Gerph |  |
| Kernel:Exceptions | Asm |  |  |  |  |
| Kernel:ProgEnv | Asm |  |  |  |  |
| Kernel:Time | Asm |  |  |  |  |
| Kernel:Input | Asm |  |  |  |  |
| Kernel:Mode | Asm |  |  |  |  |
| Kernel:IRQs | Asm |  |  |  |  |
| Kernel:Timers | Asm |  |  |  |  |
| [UtilityModule](Module_UtilityModule) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-gos) |
| [IRQ](Module_IRQ) | Asm |  |  |  |  |
| [TimerManager](Module_TimerManager) | Asm | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-timermanager) |
| [Podule](Module_Podule) | Asm |  |  |  |  |
| [IIC](Module_IIC) | Asm | Stub | Stub | Gerph |  |
| [NVRAMHW](Module_NVRAMHW) | Asm | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-nvramhw) |
| [Conversions](Module_Conversions) | Asm | Complete | Complete | Gerph |  |
| [OSSWIs](Module_OSSWIs) | Asm | Functional | Functional | Gerph |  |
| [EvaluateExpression](Module_EvaluateExpression) | Asm | Automated | Automated | Gerph |  |
| [SystemVars](Module_SystemVars) | Asm | Automated | Automated | Gerph | [GitHub](https://github.com/gerph/riscos-systemvars) |
| [FileTypes](Module_FileTypes) | Asm | Complete | Complete | Gerph |  |
| [FPEmulator](Module_FPEmulator) | Asm |  |  |  |  |
| [SharedCLibrary](Module_SharedCLibrary) | C | - |  |  |  |
| [UnSqueezeAIF](Module_UnSqueezeAIF) | Asm |  |  |  |  |
| [AppPatcher](Module_AppPatcher) | Asm |  |  |  |  |
| [DiagnosticDump](Module_DiagnosticDump) | C | - |  |  |  |
| [CFrontDemangler](Module_CFrontDemangler) | C | - |  |  |  |
| [ReadLine](Module_ReadLine) | Asm | Functional | Internals<sup>[note 1](#status-note-1)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-readline) |
| [CLIV](Module_CLIV) | Asm | Internals | Internals<sup>[note 1](#status-note-1)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-cliv) |
| [VideoTTX](Module_VideoTTX) | C | - | Functional | Gerph |  |
| [VideoSW](Module_VideoSW) | Asm | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-videosw) |
| [VideoHWVIDC](Module_VideoHWVIDC) | Asm |  |  |  |  |
| VideoHWVF | Asm |  |  |  |  |
| [VideoGuard](Module_VideoGuard) | C | Built | Built | Gerph |  |
| [OSCommands](Module_OSCommands) | Asm | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-gos) |
| [FSCommands](Module_FSCommands) | Asm | Functional<sup>[note 2](#status-note-cmungehelp)</sup> | Functional<sup>[note 2](#status-note-cmungehelp)</sup> | Gerph |  |
| [ModuleCommands](Module_ModuleCommands) | Asm | Functional<sup>[note 2](#status-note-cmungehelp)</sup> | Functional<sup>[note 2](#status-note-cmungehelp)</sup> | Gerph |  |
| [ARM](Module_ARM) | Asm | Stub | Stub<sup>[note 5](#status-note-arm)</sup> | Gerph |  |
| [BufferManager](Module_BufferManager) | Asm | Internals | Internals<sup>[note 6](#status-note-buffermanager)</sup> | Gerph |  |
| [Debugger](Module_Debugger) | Asm | Functional<sup>[note 4](#status-note-debugger)</sup> | Functional<sup>[note 4](#status-note-debugger)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-debugger-c) |
| [RTC](Module_RTC) | Asm | Functional | Internals<sup>[note 1](#status-note-1)</sup> | Gerph |  |
| [DMAManager](Module_DMAManager) | Asm |  |  |  |  |
| [RTCAdjust](Module_RTCAdjust) | Asm |  |  |  |  |
| [RTCHW](Module_RTCHW) | Asm |  |  |  |  |
| [OSPointer](Module_OSPointer) | Asm | Functional | Internals<sup>[note 1](#status-note-1)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-ospointer) |
| [Hourglass](Module_Hourglass) | Asm | Functional<sup>[note 8](#status-note-hourglass)</sup> | Functional<sup>[note 8](#status-note-hourglass)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-hourglass-maker) |
| [Portable](Module_Portable) | Asm | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-portable-prototype) |
| [FileSwitch](Module_FileSwitch) | Asm | Stub | Stub | Gerph |  |
| [Squash](Module_Squash) | Asm/C |  |  |  |  |
| [ResourceFS](Module_ResourceFS) | Asm | Internals | Internals | Gerph |  |
| [ResourceFiler](Module_ResourceFiler) | Asm |  |  |  |  |
| [Messages](Module_Messages) | Asm |  |  |  |  |
| [MessageTrans](Module_MessageTrans) | Asm | Functional<sup>[note 12](#status-note-messagetrans)</sup> | Functional<sup>[note 12](#status-note-messagetrans)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos-messagetrans) |
| [FSLock](Module_FSLock) | Asm |  |  |  |  |
| [TerritoryManager](Module_TerritoryManager) | Asm | Functional<sup>[note 15](#status-note-territory)</sup> | Functional<sup>[note 15](#status-note-territory)</sup> | macpato82 | [GitHub](https://github.com/macpato82/TerritoryManager/) |
| [UK](Module_UK) | Asm |  |  |  |  |
| [International](Module_International) | Asm | Functional | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-international/) |
| [SerialDeviceDriver](Module_SerialDeviceDriver) | Asm |  |  |  |  |
| [SerialDeviceSupport](Module_SerialDeviceSupport) | Asm |  |  |  |  |
| [Mouse](Module_Mouse) | Asm | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-mouse) |
| [SerialMouse](Module_SerialMouse) | Asm | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-serialmouse) |
| [PS2Driver](Module_PS2Driver) | Asm | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-ps2driver) |
| InternationalKeyboard | Asm |  |  |  |  |
| [KeyInput](Module_KeyInput) | C | - | Built | Gerph |  |
| [FileCore](Module_FileCore) | Asm |  |  |  |  |
| [ADFS](Module_ADFS) | Asm | Functional |  | macpato82 | [GitHub](https://github.com/macpato82/ADFS) |
| [ADFSFiler](Module_ADFSFiler) | Asm |  |  |  |  |
| [RamFS](Module_RamFS) | Asm |  |  |  |  |
| [RAMFSFiler](Module_RAMFSFiler) | Asm |  |  |  |  |
| [CDFS](Module_CDFS) | Asm |  |  |  |  |
| [CDFSFiler](Module_CDFSFiler) | C | - |  |  |  |
| [DOSFS](Module_DOSFS) | C | - |  |  |  |
| [SystemDevices](Module_SystemDevices) | Asm |  |  |  |  |
| [PipeFS](Module_PipeFS) | Asm |  |  |  |  |
| [AIF](Module_AIF) | Asm |  |  |  |  |
| [TransientUtility](Module_TransientUtility) | Asm |  |  |  |  |
| [BASIC](Module_BASIC) | Asm | Stub<sup>[note 9](#status-note-srevill)</sup> |  | Steve Revill |  |
| BASIC64 | Asm |  |  |  |  |
| [BASICTrans](Module_BASICTrans) | Asm |  |  |  |  |
| [Obey](Module_Obey) | Asm | Complete<sup>[note 10](#status-note-jstamp)</sup> |  | Julie Stamp | [RISC OS Open](https://gitlab.riscosopen.org/jstamp/Obey/-/tree/CObey) |
| [DDEUtils](Module_DDEUtils) | Asm | Internals | Internals | Gerph | Private |
| [PathUtils](Module_PathUtils) | C | - | Functional | Gerph |  |
| [SysLog](Module_SysLog) | C | - |  | Gerph |  |
| [BootCommands](Module_BootCommands) | C | - | Functional<sup>[note 13](#status-note-bootcmds)</sup> | Gerph |  |
| [GameModes](Module_GameModes) | Asm |  |  |  |  |
| [ScreenModes](Module_ScreenModes) | Asm |  |  |  |  |
| [ScreenBlanker](Module_ScreenBlanker) | Asm |  | Investigate | Gerph |  |
| [ScrSaver](Module_ScrSaver) | C | - |  |  |  |
| [SoundDMA](Module_SoundDMA) | Asm |  |  |  |  |
| [SoundChannels](Module_SoundChannels) | Asm |  |  |  |  |
| [WaveSynth](Module_WaveSynth) | Asm |  |  |  |  |
| [StringLib](Module_StringLib) | Asm |  |  |  |  |
| [Percussion](Module_Percussion) | Asm |  |  |  |  |
| [SoundScheduler](Module_SoundScheduler) | Asm | Internals | Internals | Gerph |  |
| [SharedSound](Module_SharedSound) | Asm |  |  |  |  |
| [SystemBell](Module_SystemBell) | Asm | Functional | Functional | Gerph |  |
| [DeviceFS](Module_DeviceFS) | Asm |  |  |  |  |
| [ParallelDeviceDriver](Module_ParallelDeviceDriver) | Asm |  |  |  |  |
| [ColourTrans](Module_ColourTrans) | Asm | Stub | Stub | Gerph |  |
| [Draw](Module_Draw) | Asm | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-draw-c) |
| [SpriteExtend](Module_SpriteExtend) | Asm/C |  |  |  |  |
| [ColourMap](Module_ColourMap) | C | - | Stub | Gerph |  |
| [BlendTable](Module_BlendTable) | C | - | Built | Gerph |  |
| [InverseTable](Module_InverseTable) | Asm | Functional | Internals | Gerph |  |
| [DrawFile](Module_DrawFile) | C | - | Built<sup>[note 14](#status-note-drawfile)</sup> | Gerph |  |
| [FontMap](Module_FontMap) | C | - |  | Gerph |  |
| [ZLib](Module_ZLib) | C | - | Built | Gerph |  |
| [PNG](Module_PNG) | C | - |  | Gerph |  |
| ROMFonts | Asm |  |  |  |  |
| [FontManager](Module_FontManager) | Asm | Stub | Stub | Gerph |  |
| [SuperSample](Module_SuperSample) | Asm | Functional | Internals | Gerph |  |
| [ImageFileConvert](Module_ImageFileConvert) | C | - |  |  |  |
| [CompressJPEG](Module_CompressJPEG) | C | - |  |  |  |
| [ConvertPNG](Module_ConvertPNG) | C | - |  |  |  |
| [ConvertBMP](Module_ConvertBMP) | C | - | Built | Gerph |  |
| [ConvertDoom](Module_ConvertDoom) | C | - | Built | Gerph |  |
| [ConvertGIF](Module_ConvertGIF) | C | - | Built | Gerph |  |
| [ConvertICO](Module_ConvertICO) | C | - | Built | Gerph |  |
| [ConvertPCX](Module_ConvertPCX) | C | - | Built | Gerph |  |
| [ConvertPNM](Module_ConvertPNM) | C | - | Built | Gerph |  |
| [ConvertSprite](Module_ConvertSprite) | C | - |  |  |  |
| [ConvertSun](Module_ConvertSun) | C | - | Built | Gerph |  |
| [ConvertXBM](Module_ConvertXBM) | C | - | Built | Gerph |  |
| [ConvertClear](Module_ConvertClear) | Asm | Functional | Functional | Gerph |  |
| [ImageFileRender](Module_ImageFileRender) | C | - | Functional | Gerph |  |
| [ImageFileRender_Artworks](Module_ImageFileRender_Artworks) | C | - |  |  |  |
| [Zipper](Module_Zipper) | C | - |  |  |  |
| [PrinterBuffer](Module_PrinterBuffer) | Asm | Functional | Functional | Gerph |  |
| [PDriver](Module_PDriver) | Asm |  |  |  |  |
| [PDriverDP](Module_PDriverDP) | Asm | Prototype<sup>[note 17](#status-note-pdriverdp)</sup> |  | Piers Wombwell |  |
| [PDumperSupport](Module_PDumperSupport) | Asm |  |  |  |  |
| PDumper24 | Asm |  |  |  |  |
| PDumperCX | Asm |  |  |  |  |
| PDumperDM | Asm |  |  |  |  |
| PDumperE2 | Asm |  |  |  |  |
| PDumperIW | Asm |  |  |  |  |
| PDumperLJ | Asm |  |  |  |  |
| [PDriverPS](Module_PDriverPS) | Asm | Functional<sup>[note 16](#status-note-pdriverps)</sup> |  | Piers Wombwell |  |
| [MakePSFont](Module_MakePSFont) | Asm |  |  |  |  |
| [RemotePrinterSupport](Module_RemotePrinterSupport) | C | - | Built | Gerph |  |
| RemotePrinterMessages | Asm |  |  |  |  |
| [WindowManager](Module_WindowManager) | Asm/C |  |  |  |  |
| [Wimp:CommandWindow](Module_WindowManager_CommandWindow) | Asm |  |  |  |  |
| Wimp:ErrorBox | Asm |  |  |  |  |
| [Wimp:Fonts](Module_WindowManager_Fonts) | Asm |  |  |  |  |
| Wimp:IconBorders | Asm/C |  |  |  |  |
| [Wimp:IconRender](Module_WindowManager_IconRender) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-iconrender) |
| Wimp:Interaction | Asm |  |  |  |  |
| [Wimp:Introspection](Module_WindowManager_Introspection) | Asm |  |  |  |  |
| Wimp:Memory | Asm |  |  |  |  |
| Wimp:Menus | Asm |  |  |  |  |
| Wimp:Messages | Asm |  |  |  |  |
| Wimp:Pointer | Asm |  |  |  |  |
| Wimp:Polling | Asm |  |  |  |  |
| [Wimp:SWIs](Module_WindowManager_SWIs) | Asm |  |  |  |  |
| Wimp:SpritePools | Asm |  |  | Gerph |  |
| [Wimp:SpriteRender](Module_WindowManager_SpriteRender) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-spriterender) |
| Wimp:Startup | Asm |  |  |  |  |
| Wimp:TaskManagement | Asm |  |  |  |  |
| [Wimp:Templates](Module_WindowManager_Templates) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-templates) |
| [Wimp:TextRender](Module_WindowManager_TextRender) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-textrender) |
| Wimp:Tiling | Asm/C |  |  | Gerph |  |
| Wimp:ValidationStrings | Asm |  |  | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-validationstrings) |
| Wimp:WindowManagement | Asm |  |  | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-window) |
| Wimp:WindowRender | Asm/C |  |  |  |  |
| Wimp:WindowStacking | Asm |  |  |  |  |
| [FilterManager](Module_FilterManager) | Asm | Internals | Internals | Gerph |  |
| [RedrawManager](Module_RedrawManager) | Asm |  |  |  |  |
| [Desktop](Module_Desktop) | Asm | Internals | Internals | Gerph |  |
| [IconBorderBeveled](Module_IconBorderBeveled) | C | - | Built | Gerph |  |
| [IconBorderFob](Module_IconBorderFob) | C | - | Built | Gerph | [GitHub](https://github.com/gerph/iconborders-fob) |
| [IconBorderCrossy](Module_IconBorderCrossy) | C | - | Built | Gerph |  |
| [IconBorderLoop](Module_IconBorderLoop) | C | - | Built | Gerph |  |
| [IconBorderPlainPopping](Module_IconBorderPlainPopping) | C | - | Built | Gerph |  |
| [IconBorderPlain](Module_IconBorderPlain) | C | - | Built | Gerph |  |
| [IconBorderRound](Module_IconBorderRound) | C | - |  | Gerph |  |
| [TaskManager](Module_TaskManager) | Asm |  |  |  |  |
| [ShellCLI](Module_ShellCLI) | Asm | Internals | Internals | Gerph |  |
| [DisplayManager](Module_DisplayManager) | C | Built | Built | Martin Eastwood | [GitHub](https://github.com/macpato82/DisplayManager) |
| [DragASprite](Module_DragASprite) | Asm |  |  |  |  |
| [DragAnObject](Module_DragAnObject) | Asm |  |  |  |  |
| [Filer](Module_Filer) | C | Internals | Stub | Martin Eastwood |  |
| [FilerSWIs](Module_FilerSWIs) | Asm | Internals | Internals | Gerph |  |
| [Filer_Action](Module_Filer_Action) | C | - |  |  |  |
| [Free](Module_Free) | Asm | Investigate | Investigate | Gerph |  |
| [Pinboard](Module_Pinboard) | Asm |  |  |  |  |
| [ClipboardHolder](Module_ClipboardHolder) | C | - |  |  |  |
| [WindowScroll](Module_WindowScroll) | C | - |  |  |  |
| [ColourPicker](Module_ColourPicker) | C | - |  |  |  |
| [TaskWindow](Module_TaskWindow) | Asm |  |  |  |  |
| [NetI](Module_NetI) | Asm |  |  |  |  |
| [NetFS](Module_NetFS) | Asm |  |  |  |  |
| [NetStatus](Module_NetStatus) | Asm | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-netstatus) |
| [NetFiler](Module_NetFiler) | Asm |  |  |  |  |
| [NetPrint](Module_NetPrint) | Asm | Internals | Internals | Gerph |  |
| [MbufManager](Module_MbufManager) | Asm |  |  |  |  |
| [Internet](Module_Internet) | C | - |  |  |  |
| [InetServices](Module_InetServices) | C | - |  |  |  |
| [Resolver](Module_Resolver) | C | - |  |  |  |
| [MimeMap](Module_MimeMap) | C | Built | Built | Gerph |  |
| [InternetTime](Module_InternetTime) | C | - |  |  |  |
| [InetConfigure](Module_InetConfigure) | C | - |  |  |  |
| [DHCPClient](Module_DHCPClient) | C | - |  |  |  |
| [ZeroConf](Module_ZeroConf) | C | - |  |  |  |
| [RouterDiscovery](Module_RouterDiscovery) | C | - |  |  |  |
| [Freeway](Module_Freeway) | C | - |  |  |  |
| [FreewayHosts](Module_FreewayHosts) | C | - |  |  |  |
| [ShareFS](Module_ShareFS) | C | - |  |  |  |
| LanManFS | C | - |  |  |  |
| [Toolbox](Module_Toolbox) | C | - |  |  |  |
| [Window](Module_Window) | C | - |  |  |  |
| [Menu](Module_Menu) | C | - |  |  |  |
| [Iconbar](Module_Iconbar) | C | - |  |  |  |
| [ColourDbox](Module_ColourDbox) | C | - |  |  |  |
| [ColourMenu](Module_ColourMenu) | C | - |  |  |  |
| [DCS](Module_DCS) | C | - |  |  |  |
| [FileInfo](Module_FileInfo) | C | - |  |  |  |
| [FontDbox](Module_FontDbox) | C | - |  |  |  |
| [FontMenu](Module_FontMenu) | C | - |  |  |  |
| [PrintDbox](Module_PrintDbox) | C | - |  |  |  |
| [ProgInfo](Module_ProgInfo) | C | - |  |  |  |
| [SaveAs](Module_SaveAs) | C | - |  |  |  |
| [Scale](Module_Scale) | C | - |  |  |  |
| GDivider | C | - |  |  |  |
| [ToolAction](Module_ToolAction) | C | - |  |  |  |
| TextGadgets | C | - |  |  |  |
| ImageFileGadget | C | - |  |  |  |
| CDFSResources | Asm |  |  |  |  |
| [CDFSdriver](Module_CDFSdriver) | Asm | Internals | Internals | Gerph |  |
| [CDFSSoftATAPI](Module_CDFSSoftATAPI) | Asm |  |  |  |  |
| CDFSSoftChinonEESOX | Asm |  |  |  |  |
| CDFSSoftHitachiEESOX | Asm |  |  |  |  |
| CDFSSoftPhilipsEESOX | Asm |  |  |  |  |
| CDFSSoftSonyEESOX | Asm |  |  |  |  |
| CDFSSoftToshibaEESOX | Asm |  |  |  |  |
| [LegacyBBC](Module_LegacyBBC) | Asm |  |  |  |  |
| [LegacyScreen](Module_LegacyScreen) | Asm |  |  |  |  |
| [BBCEconet](Module_BBCEconet) | Asm |  |  |  |  |
| [Joystick](Module_Joystick) | Asm | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-joystick-ai) |
| [SpriteUtils](Module_SpriteUtils) | Asm | Stub<sup>[note 7](#status-note-spriteutils)</sup> | Stub<sup>[note 7](#status-note-spriteutils)</sup> | Gerph |  |
| [OwnerBanner](Module_OwnerBanner) | Asm | Functional | Functional | Gerph |  |
| [IRQUtils](Module_IRQUtils) | Asm |  |  |  |  |
| [WindowUtils](Module_WindowUtils) | Asm |  |  |  |  |
| [CallASWI](Module_CallASWI) | Asm |  |  |  |  |
| [BootNet](Module_BootNet) | Asm |  |  |  |  |
| [AUNMsgs](Module_AUNMsgs) | Asm |  |  |  |  |
| !Alarm | BASIC |  |  |  |  |
| [LibraryHelp](Module_LibraryHelp) | C | - | Functional | Gerph |  |
| [ErrorLog](Module_ErrorLog) | C | - | Functional | Gerph |  |

<sup><a name="status-note-1"></a>note 1</sup>: Vector claims are not supported yet in 64-bit in RISC OS Pyromaniac or CMunge.

<sup><a name="status-note-cmungehelp"></a>note 2</sup>: CMunge does not support help code yet.

<sup><a name="status-note-arm"></a>note 5</sup>: Stub created which has a dummy *Command and that's it.

<sup><a name="status-note-buffermanager"></a>note 6</sup>: Buffer vectors InsV, RemV, CnPV have very poor interfaces, which should not be propagated into RISC OS 64.

<sup><a name="status-note-debugger"></a>note 4</sup>: Debugger Functional in 32bit and 64bit, and decodes ARM, Thumb and AArch64.

<sup><a name="status-note-hourglass"></a>note 8</sup>: Hourglass still has assembler code, but this has been ported to AArch64 (within a Python generation process).

<sup><a name="status-note-messagetrans"></a>note 12</sup>: Missing dictionary calls.

<sup><a name="status-note-territory"></a>note 15</sup>: The TerritoryManager has been converted to C according to RISC OS Open's announcement in March 2026.

<sup><a name="status-note-srevill"></a>note 9</sup>: Being worked on by Steve Revill.

<sup><a name="status-note-jstamp"></a>note 10</sup>: Completed by Julie Stamp.

<sup><a name="status-note-bootcmds"></a>note 13</sup>: BootCommands works, but its implementation isn't sane for the `AppSize` command at all - it manipulates the RMA, not the application slot size.

<sup><a name="status-note-drawfile"></a>note 14</sup>: Built but doesn't work as the structures are not the right sizes in memory. Also doesn't have any colour mapping or IFC support.

<sup><a name="status-note-pdriverdp"></a>note 17</sup>: Piers Wombwell has built this, but it's not been properly tested yet.

<sup><a name="status-note-pdriverps"></a>note 16</sup>: Piers Wombwell has code which will manage the [PDriverPS](https://www.riscosopen.org/forum/forums/13/topics/20400) and others on the way; no build yes.

<sup><a name="status-note-spriteutils"></a>note 7</sup>: Does not support the vector handling yet.


### New ROM modules

| Name | C-state | 64-state | Claimant | Source |
|------|---------|----------|----------|--------|
| [SystemVarsDefaults](Module_SystemVarsDefaults) | Functional | Functional | Gerph |  |

### System modules

| Name | Lang | C-state | 64-state | Claimant | Source |
|------|------|---------|----------|----------|--------|
| [RateTracker](Module_RateTracker) | C | - | Built | Gerph |  |

### Additional modules

| Name | Lang | C-state | 64-state | Claimant | Source |
|------|------|---------|----------|----------|--------|
| [IconBorderBeveled](Module_IconBorderBeveled) | C | - | Built | Gerph |  |
| [IconBorderCrossy](Module_IconBorderCrossy) | C | - | Built | Gerph |  |
| [IconBorderFob](Module_IconBorderFob) | C | - | Built | Gerph | [GitHub](https://github.com/gerph/iconborders-fob) |
| [IconBorderPlain](Module_IconBorderPlain) | C | - | Built | Gerph |  |
| [IconBorderPlainPopping](Module_IconBorderPlainPopping) | C | - | Built | Gerph |  |
| [IconBorderSkins](Module_IconBorderSkins) | C | - | Built | Gerph |  |

### ROM resources

| Name | Filetype | Lang | C-state | 64-state | Claimant | Source |
|------|----------|------|---------|----------|----------|--------|
| BootMenu | Absolute | C | - | Functional<sup>[note 18](#status-note-network)</sup><sup>[note 19](#status-note-link)</sup> | Gerph |  |
| Repeat | Absolute | C | - |  |  |  |

<sup><a name="status-note-network"></a>note 18</sup>: Network libraries are not currently implemented, so no networking is available.

<sup><a name="status-note-link"></a>note 19</sup>: Linking isn't available so dynamic loaded entries are not possible.


### Library files

| Name | Filetype | Lang | C-state | 64-state | Claimant | Source |
|------|----------|------|---------|----------|----------|--------|
| ForHooks | Absolute | C | - | Built | Gerph |  |
| ImgConvert | Absolute | C | - | Built | Gerph |  |
| MiniJTran | Absolute | C | - | Built | Gerph |  |
| AddApp | Utility | Asm |  |  |  |  |
| AppSize | Utility | Asm |  |  |  |  |
| CDReinit | Utility | Asm |  |  |  |  |
| ClrMonitor | Absolute | C | - | Built | Gerph |  |
| Do | Utility | Asm |  |  |  |  |
| FontChange | BASIC | Script |  |  |  |  |
| HOff | BASIC | Script |  |  |  |  |
| HOn | BASIC | Script | - | Built | Gerph |  |
| IfThere | Utility | Asm |  |  |  |  |
| LoadCMOS | Absolute | C | - | <sup>[note 20](#status-note-libsupport)</sup> |  |  |
| MD5Hash | Absolute | C | - | Built | Gerph |  |
| MiniGZip | Absolute | C | - | <sup>[note 26](#status-note-libzlib)</sup> |  |  |
| MiniGrep | Absolute | C | - | Built | Gerph |  |
| MiniUnzip | Absolute | C | - | Built | Gerph |  |
| MiniZip | Absolute | C | - | Built | Gerph |  |
| Repeat | Absolute | C | - | <sup>[note 21](#status-note-csystem)</sup> |  |  |
| SafeLogon | Absolute | C | - | Built | Gerph |  |
| ScanLibs | BASIC | Script | - | Built | Gerph |  |
| SysPaths | Absolute | C | - | <sup>[note 20](#status-note-libsupport)</sup> | Gerph |  |
| X | Utility | Asm |  |  |  |  |

<sup><a name="status-note-libsupport"></a>note 20</sup>: The support library doesn't currently build for 64-bit.

<sup><a name="status-note-libzlib"></a>note 26</sup>: Requires ZLib library.

<sup><a name="status-note-csystem"></a>note 21</sup>: The system() call is not currently implemented for 64-bit.


### Boot utilities

| Name | Filetype | Lang | C-state | 64-state | Claimant | Source |
|------|----------|------|---------|----------|----------|--------|
| AddToRMA | Utility | Asm |  |  | Gerph |  |
| BandLimit | Absolute | C | - | Built | Gerph |  |
| [BootLog](Module_BootLog) | Module | C | - | Built | Gerph |  |
| BootRun | Obey | Script |  |  |  |  |
| BootVars | Absolute | C | - | <sup>[note 20](#status-note-libsupport)</sup> |  |  |
| CheckMouse | Absolute | C | - | Built | Gerph |  |
| DeskCheck | BASIC | Script |  |  |  |  |
| DeskRun | Obey | Script |  |  |  |  |
| [Desktop](Module_Desktop) | Desktop | Script |  |  |  |  |
| [ErrorLog](Module_ErrorLog) | Module | C | - | Built | Gerph |  |
| FileCoreCheck | Absolute | C | - | <sup>[note 21](#status-note-csystem)</sup> |  |  |
| FreePool | Utility | Asm |  |  |  |  |
| HWScan | Absolute | C | - | Built | Gerph |  |
| [LibraryHelp](Module_LibraryHelp) | Module | C | - | Functional | Gerph |  |
| MemFix | Module | Asm |  |  |  |  |
| [AppPatcher](Module_AppPatcher) | Module | C | - |  |  |  |
| SetChoices | Obey | Script |  |  |  |  |
| ShrinkRMA | Utility | Asm |  |  |  |  |
| Softload | Absolute | C | - |  |  |  |
| UnplugTbox | BASIC | Script | - |  |  |  |
| VProtect | Module | Binary |  |  |  |  |

<sup><a name="status-note-libsupport"></a>note 20</sup>: The support library doesn't currently build for 64-bit.

<sup><a name="status-note-csystem"></a>note 21</sup>: The system() call is not currently implemented for 64-bit.


## Libraries

Libraries have a slightly different lifecycle, as they don't produce a tool or module themselves which is usable, but are used by others. As such, the `Built` state indicates that the library has been exported and is available for use, but that it has not been validated that it works properly.

### Libraries

| Name | Lang | C-state | 64-state | Claimant | Source |
|------|------|---------|----------|----------|--------|
| C library | C/Asm | - | Functional<sup>[note 22](#status-note-clib)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos64-clib) |
| OSLib | DSL/Asm |  | Complete<sup>[note 23](#status-note-oslib)</sup> | Gerph | [GitHub](https://github.com/gerph/riscos64-oslib) |
| Base64 | C | - | Built | Gerph |  |
| ANTMemLib | C | - |  |  |  |
| AOFLink | C | - | <sup>[note 24](#status-note-aoflink)</sup> |  |  |
| Asm | Asm | Functional |  | Gerph | [GitHub](https://github.com/gerph/riscos-libasm) |
| AsmDebug | Asm |  |  |  |  |
| CLX | C | - | Built | Gerph |  |
| Configure | C | - | <sup>[note 25](#status-note-libtoolbox)</sup> |  |  |
| DES | C | - | Built | Gerph |  |
| Desk | C | - |  |  |  |
| DeskLib | C | - |  |  |  |
| FindResolver | C | - | <sup>[note 18](#status-note-network)</sup> |  |  |
| Fortify | C | - | Built | Gerph |  |
| GResolve | C | - | <sup>[note 18](#status-note-network)</sup> |  |  |
| GetOpt | C | - | Built | Gerph |  |
| IFCLib | C | - | Built | Gerph |  |
| INIRead | C | - | Built | Gerph |  |
| Interact | C | - | Built | Gerph |  |
| Interfaces | C | - | <sup>[note 18](#status-note-network)</sup> |  |  |
| JBacktrace | C | - | <sup>[note 28](#status-note-architecture)</sup> |  |  |
| JavaScript | C | - |  |  |  |
| LongLong | C | - |  |  |  |
| MD5 | C | - | Built | Gerph |  |
| MemCheck | C | - | <sup>[note 28](#status-note-architecture)</sup> |  |  |
| MiniDump | C | - |  |  |  |
| ModMalloc | C | - |  |  |  |
| ModuleTask | Asm |  |  |  |  |
| ModuleWrap | Asm |  |  |  |  |
| PBTS | C | - |  |  |  |
| PlainArgv | C | - |  |  |  |
| PNG | C | - |  |  |  |
| RISC_OSLibSA | C | - | Built | Gerph |  |
| ROLib | C | - | Built | Gerph |  |
| RegExp | C | - | Built | Gerph |  |
| Resolver | C | - | <sup>[note 18](#status-note-network)</sup> |  |  |
| SCLStubsG | C | - | <sup>[note 28](#status-note-architecture)</sup> |  |  |
| SHA1 | C | - | Built | Gerph |  |
| SQLite | C | - |  |  |  |
| Support | C | - | Built<sup>[note 27](#status-note-support)</sup> | Gerph |  |
| TCPIPLibs | C | - |  |  |  |
| TGRlib | C | - |  |  |  |
| TIFF | C | - |  |  |  |
| TaskWindow | C | - | <sup>[note 25](#status-note-libtoolbox)</sup> |  |  |
| Throwback | C | - | Built | Gerph |  |
| URLFetch | C | - | Built | Gerph |  |
| WebImage:WebImage | C | - | Built | Gerph |  |
| WebImage:XBM | C | - | Built | Gerph |  |
| WebImage:GIF | C | - | Built | Gerph |  |
| WimpKeyName | C | - | Built | Gerph |  |
| Zipper | C | - | Built | Gerph |  |
| ZLib | C | - |  |  |  |
| mDNSCore | C | - | Built | Gerph |  |

<sup><a name="status-note-clib"></a>note 22</sup>: C library has been reimplemented, using open source and custom components.

<sup><a name="status-note-oslib"></a>note 23</sup>: OSLib for RISC OS 64 is now complete.

<sup><a name="status-note-aoflink"></a>note 24</sup>: AOFLink isn't relevant for 64-bit.

<sup><a name="status-note-libtoolbox"></a>note 25</sup>: Requires Toolbox libraries.

<sup><a name="status-note-network"></a>note 18</sup>: Network libraries are not currently implemented, so no networking is available.

<sup><a name="status-note-architecture"></a>note 28</sup>: Isn't relevant for AArch64?

<sup><a name="status-note-support"></a>note 27</sup>: Support library is mostly built with a few internal libs missing.


## Tools

The tools for developing 64-bit components need to be created.
The table below shows information about various tools and their support:

* `Tool`: Describes the intent of the tool.
* `Name`: The particular variant of the tool described.
* `Lang`: The implementation language, if relevant.
* `C-state`: The status of the RISC OS implementation for 32-bit.
* `64-state`: The status of the RISC OS implementation for 64-bit.
* `Linux`: The status of a Linux version of the tool.
* `Mac`: The status of the Mac version of the tool.
* `Windows`: The status of the Windows version of the tool.

### Primary toolchain

| Tool | Name | Lang | C-state | 64-state | Linux | Mac | Windows | Claimant | Source |
|------|------|------|---------|----------|-------|-----|---------|----------|--------|
| C Compiler | cc (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A |  |  |
| C Compiler | gcc (GCC) | C |  | N/A<sup>[note 35](#status-note-gcc)</sup> | Functional<sup>[note 42](#status-note-riscos64-cc)</sup> | Via Docker | Via WSL? |  |  |
| C Compiler | tcc (as compiler) | C |  | Functional<sup>[note 36](#status-note-tcc)</sup> | No | Functional<sup>[note 36](#status-note-tcc)</sup> |  | Gerph |  |
| C++ Compiler | c++ (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 30](#status-note-cfront)</sup> | N/A | N/A | N/A |  |  |
| Assembler | objasm (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A |  |  |
| Assembler | gas (GCC) | C |  | N/A<sup>[note 37](#status-note-gas)</sup> | Functional<sup>[note 43](#status-note-riscos64-objasm)</sup> | Via Docker | Via WSL? |  |  |
| Linker | link (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A |  |  |
| Linker | ld (BinUtils) | C |  | N/A<sup>[note 38](#status-note-ld)</sup> | Functional<sup>[note 44](#status-note-riscos64-link)</sup> | Via Docker | Via WSL? |  |  |
| Linker | tcc (as linker) | C |  | Built<sup>[note 36](#status-note-tcc)</sup> | No | Built<sup>[note 36](#status-note-tcc)</sup> |  | Gerph |  |
| Lib maker | libfile (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A |  |  |
| Lib maker | makealf | C | - | N/A<sup>[note 39](#status-note-makealf)</sup> | N/A | N/A | N/A |  |  |
| Lib maker | ar (BinUtils) | C |  | N/A<sup>[note 40](#status-note-ar)</sup> | Functional<sup>[note 45](#status-note-riscos64-libfile)</sup> | Via Docker | Via WSL? |  |  |
| Module header | cmhg (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 31](#status-note-cmhg)</sup> | N/A | N/A | N/A |  |  |
| Module header | cmunge | C | - | Functional<sup>[note 34](#status-note-cmunge)</sup> | Functional | Functional | N/A | Gerph | [GitHub](https://github.com/gerph/riscos-cmunge) |
| Make tool | amu (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A |  |  |
| Make tool | make (GNU) | C |  | N/A<sup>[note 41](#status-note-make)</sup> | Functional<sup>[note 41](#status-note-make)</sup> | Functional<sup>[note 41](#status-note-make)</sup> | Via WSL? |  |  |
| AOF-to-C | aoftoc (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A | Gerph |  |
| Bin-to-AOF | binaof (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A | Gerph |  |
| Decode AOF | decaof (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup> | N/A | N/A | N/A | Gerph |  |
| Code compress | squeeze (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 33](#status-note-squeeze)</sup> | N/A | N/A | N/A | Gerph |  |
| Code compress | modsqz (Norcroft) | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 32](#status-note-modsqz)</sup> | N/A | N/A | N/A | Gerph |  |

<sup><a name="status-note-norcroft"></a>note 29</sup>: The Norcroft toolchain only builds 32-bit binaries, so it is not useful to port this to RISC OS 64. As other compilers exist for AArch64 code, it is more sensible to use them instead of updating the aging Norcroft toolchain.

<sup><a name="status-note-gcc"></a>note 35</sup>: GCC has not been ported to RISC OS 64.

<sup><a name="status-note-riscos64-cc"></a>note 42</sup>: The `riscos64-cc` tool has been created as a wrapper around `gcc` which sets up the necessary environment for building RISC OS 64 binaries.

<sup><a name="status-note-tcc"></a>note 36</sup>: TCC has been ported to RISC OS 64 and demonstrated to create objects that are linkable. It can be compiled for macOS and will create code suitable for use on RISC OS 64.

<sup><a name="status-note-cfront"></a>note 30</sup>: CFront hasn't even been attempted, as it is ancient and doesn't really support modern C++. It also doesn't built itself with C++ compilers.

<sup><a name="status-note-gas"></a>note 37</sup>: GAS has not been ported to RISC OS 64. GAS has an ugly syntax, but can be used to build AArch64 binaries on other platforms.

<sup><a name="status-note-riscos64-objasm"></a>note 43</sup>: The `riscos64-objasm` tool has been created as a wrapper around `objasm2gas` and `as` which translates sources in `objasm` format to those that can be used by `as`, as ObjAsm is a much more familiar format for RISC OS users.

<sup><a name="status-note-ld"></a>note 38</sup>: ld has not been ported to RISC OS 64.

<sup><a name="status-note-riscos64-link"></a>note 44</sup>: The `riscos64-link` tool has been created as a wrapper around `ld` (with other tooling for function signatures and relocation code) to build RISC OS 64 binaries (AIF, RMF, Utility).

<sup><a name="status-note-makealf"></a>note 39</sup>: MakeALF only operates on ALF files so has not been ported to RISC OS 64.

<sup><a name="status-note-ar"></a>note 40</sup>: ar has not been ported to RISC OS 64.

<sup><a name="status-note-riscos64-libfile"></a>note 45</sup>: The `riscos64-libfile` tool has been created as a wrapper around `ar`, which has `libfile` syntax to create libraries for RISC OS 64 (as a syntactic sugar).

<sup><a name="status-note-cmhg"></a>note 31</sup>: CMHG constructs the module header from binary code fragments, which would need to have significant changes to make it work with AArch64. CMunge is a better solution as it creates assembler files which can be examined and modified easily.

<sup><a name="status-note-cmunge"></a>note 34</sup>: CMunge has been updated to generate AArch64 module headers. Not all the interfaces are complete; in particular vector handlers cannot claim the vector as yet.

<sup><a name="status-note-make"></a>note 41</sup>: GNU make has not been ported to RISC OS 64. It can be used to orchestrate the building of AArch64 binaries for use with RISC OS 64 on other platforms, as a native tool.

<sup><a name="status-note-squeeze"></a>note 33</sup>: Code compression is redundant these days as disc is cheap and fast.

<sup><a name="status-note-modsqz"></a>note 32</sup>: Code compression is redundant these days as disc is cheap and fast.


### Additional tools

| Tool | Name | Lang | C-state | 64-state | Linux | Mac | Windows | Claimant | Source |
|------|------|------|---------|----------|-------|-----|---------|----------|--------|
| Perl | perl (5.001) | C | - | Functional<sup>[note 46](#status-note-perl)</sup> |  |  |  | Gerph |  |
| Fortran | GNU Fortran | C | - |  | Functional<sup>[note 47](#status-note-riscos64-fortran)</sup> |  |  |  |  |
| Pascal | P2C (Gillespie) | C | - |  | Functional<sup>[note 48](#status-note-riscos64-pascal)</sup> | Functional<sup>[note 48](#status-note-riscos64-pascal)</sup> |  | Gerph |  |
| Rust | Rust | C | - |  | Prototype<sup>[note 49](#status-note-rust)</sup> |  |  |  |  |
| Detokeniser | basicdetokenise | C | - |  |  |  |  | Gerph | [GitHub](https://github.com/gerph/riscos-basic-detokenise) |
| Tokeniser | basictokenise | Perl |  |  | Functional | Functional |  | Gerph |  |
| Parser gen | bison | C | - | Built<sup>[note 50](#status-note-bison)</sup> |  |  |  | Gerph |  |
| OSLib gen | defmod | C | - |  | N/A<sup>[note 52](#status-note-defmod)</sup> |  |  | Gerph |  |
| OSLib gen | oslib parser | Python |  |  | Functional<sup>[note 52](#status-note-defmod)</sup> | Works<sup>[note 52](#status-note-defmod)</sup> |  | Gerph | [GitHub](https://github.com/gerph/riscos-oslib-parser) |
| Lex analyser | flex | C | - | Built<sup>[note 51](#status-note-flex)</sup> |  |  |  | Gerph |  |
| Header maker | hdrtoh | Perl |  |  |  |  |  | Gerph |  |
| Cat file | kitten | C | - | Functional<sup>[note 54](#status-note-kitten)</sup> |  |  |  | Gerph |  |
| Mod decoder | modservices | C | - | Functional<sup>[note 55](#status-note-modservices)</sup> |  |  |  | Gerph |  |
| Stream edit | sed | C | - | Built<sup>[note 56](#status-note-sed)</sup> |  |  |  | Gerph |  |
| Version Trans | vtranslate | C | - | Functional<sup>[note 57](#status-note-vtranslate)</sup> |  |  |  | Gerph |  |
| Binary includes | binaof | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 58](#status-note-binaof)</sup> | N/A | N/A | N/A | Gerph |  |
| Resource mods | modgen | C | - | Functional<sup>[note 59](#status-note-modgen)</sup> | N/A | N/A | N/A | Gerph |  |
| Resource includes | resgen | C | - | N/A<sup>[note 29](#status-note-norcroft)</sup><sup>[note 60](#status-note-resgen)</sup> | N/A | N/A | N/A | Gerph |  |

<sup><a name="status-note-perl"></a>note 46</sup>: Perl in RISC OS 64 is functional, but cannot invoke commands due to the lack of `system` in the C library.

<sup><a name="status-note-riscos64-fortran"></a>note 47</sup>: GNU Fortran has not been ported to RISC OS 64. The Linux version can be used to build Fortran binaries to run on RISC OS 64.

<sup><a name="status-note-riscos64-pascal"></a>note 48</sup>: P2C can be used to convert Pascal to C, which is then compiled by either the Norcroft or GNU compiler to create runnable code. Module code has been made work in the past but has not been tested.

<sup><a name="status-note-rust"></a>note 49</sup>: Prototype code has been built into a RISC OS AIF file from within Rust, and run on RISC OS 64.

<sup><a name="status-note-bison"></a>note 50</sup>: Bison has been built but not tested in its built form.

<sup><a name="status-note-defmod"></a>note 52</sup>: Defmod relies on AArch32 output, so is not useful for AArch64.

<sup><a name="status-note-flex"></a>note 51</sup>: Flex has been built but not tested in its built form.

<sup><a name="status-note-kitten"></a>note 54</sup>: A small version of cat.

<sup><a name="status-note-modservices"></a>note 55</sup>: Lists services used by modules. For AArch64 this is only dispatched through a table, so is trivial to decode.

<sup><a name="status-note-sed"></a>note 56</sup>: SEd has been built but not tested in its built form.

<sup><a name="status-note-vtranslate"></a>note 57</sup>: Version number translator has been built and works.

<sup><a name="status-note-norcroft"></a>note 29</sup>: The Norcroft toolchain only builds 32-bit binaries, so it is not useful to port this to RISC OS 64. As other compilers exist for AArch64 code, it is more sensible to use them instead of updating the aging Norcroft toolchain.

<sup><a name="status-note-binaof"></a>note 58</sup>: BinAOF creates AOF files directly, so isn't useful for non-32bit systems. Similar tools like `bin2c` might be a suitable alternative in the future.

<sup><a name="status-note-modgen"></a>note 59</sup>: ModGen creates a module which just contains resources (like the Messages module).

<sup><a name="status-note-resgen"></a>note 60</sup>: ResGen builds resource contents that we can register, but as an AOF file. It would be handy to replace this with a tool that created ELF as well.



See also [Languages](https://github.com/gerph/riscos64-status/wiki/Languages)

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
