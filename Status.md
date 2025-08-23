# Current status of RISC OS 64 development

## Summary

The tables within this document indicate the status of each component.

* `Lang` indicates the RISC OS Classic implementation
* `Filetype` indicates the filetype (for disc based components)
* `C-State` indicates whether there is a port to C (for Asm components), or `-` if the source is already in C.
* `64-state` indicates whether the port Functional in 64-bit.

There are footnotes beside the component state notes which indicate how far the development has progressed, limitations, or changes in the implementation of the component.

For a phase-focused view of the status, see the [Progress page](Progress).

## Terminology

The state of each component can be described in terms of how far developed it is.
Whilst there will always be caveats on some components, using terminology that is
understood will give a useful picture of the progress of the project.


* `Investigate` - decide how to proceed
* `Stub` - just the interface to the OS; no implementation.
* `Prototype` - largely functional, but hardware implementation missing.
* `Built` - component has been built into a binary, but it's not understooed whether it is working, or even useful.
* `Internals` - internal implementation, but no OS wiring.
* `Functional` - wired from OS interface to internals, but may be missing less used features, including I18N.
* `Complete` - implemented completely.
* `Tested` - implemented and tested manually.
* `Automated` - testing has been automated.

Although the functionality key covers `Complete`, `Tested`, and `Automated`, these stages are not part of the current phasing. These states are expected to be developed on an as-needed basis, as `Complete` would require a complete agreement on what was the complete functionality required, which it will be difficult to do.

Prototype implementations are useful to allow hardware developers to integrate hardware specific components into the module for their specialised environment. As such a prototype component may bifurcate - there may remain a prototype implementation, which is complete and tested, and there may be a specialisation for hardware environments.

The following diagram shows the expected flow for most components. There may be deviation in some cases, but in general many will follow this pattern.


```mermaid
flowchart TD
    Start[Investigate] --> Stub
    Start --> Internals
    Stub -->|Hardware dependant| Prototype
    Stub -->|Already in C| Built
    Stub -->|Implemented| Internals

    Built --> Functional
    Prototype --> Functional
    Internals --> Functional
    Functional --> Complete
    Complete --> Tested
    Tested --> Automated
```


## RISC OS components

### ROM modules

| Name                      | Lang  | C-state       | 64-state      |
|---------------------------|-------|---------------|---------------|
| UtilityModule             | Asm   |               |               |
| IRQ                       | Asm   |               |               |
| TimerManager              | Asm   |               |               |
| Podule                    | Asm   |               |               |
| IIC                       | Asm   |               |               |
| NVRAMHW                   | Asm   |               |               |
| Conversions               | Asm   |               |               |
| OSSWIs                    | Asm   |               |               |
| EvaluateExpression        | Asm   |               |               |
| SystemVars                | Asm   |               |               |
| FileTypes                 | Asm   | Functional    | Functional    |
| FPEmulator                | Asm   |               |               |
| SharedCLibrary            | C     | -             |               |
| UnSqueezeAIF              | Asm   |               |               |
| AppPatcher                | Asm   |               |               |
| DiagnosticDump            | C     | -             |               |
| CFrontDemangler           | C     | -             |               |
| ReadLine                  | Asm   | Functional    | Internals<sup><a name="footnotereturn-0"></a>[note 1](#foodnote-1)</sup>  |
| CLIV                      | Asm   |               |           |
| VideoTTX                  | C     | -             |           |
| VideoSW                   | Asm   |               |           |
| VideoHWVIDC               | Asm   |               |           |
| VideoHWVF                 | Asm   |               |           |
| VideoGuard                | Asm   |               |           |
| OSCommands                | Asm   | Stub          | Stub      |
| FSCommands                | Asm   |               |           |
| ModuleCommands            | Asm   | Functional<sup><a name="footnotereturn-1"></a>[note 2](#foodnote-cmungehelp)</sup>  | Functional<sup><a name="footnotereturn-2"></a>[note 2](#foodnote-cmungehelp)</sup>  |
| ARM                       | Asm   |               |           |
| BufferManager             | Asm   | Stub          | Stub<sup><a name="footnotereturn-3"></a>[note 5](#foodnote-buffermanager)</sup>  |
| Debugger                  | Asm   | Functional<sup><a name="footnotereturn-4"></a>[note 4](#foodnote-debugger)</sup>  | Functional<sup><a name="footnotereturn-5"></a>[note 4](#foodnote-debugger)</sup>  |
| RTC                       | Asm   | Functional    | Internals<sup><a name="footnotereturn-6"></a>[note 1](#foodnote-1)</sup>    |
| DMAManager                | Asm   |           |           |
| RTCAdjust                 | Asm   |           |           |
| RTCHW                     | Asm   |           |           |
| OSPointer                 | Asm   |           |           |
| Hourglass                 | Asm   | Prototype<sup><a name="footnotereturn-7"></a>[note 8](#foodnote-hourglass)</sup>  |           |
| Portable                  | Asm   | Prototype | Prototype |
| FileSwitch                | Asm   |           |           |
| Squash                    | Asm/C |           |           |
| ResourceFS                | Asm   |           |           |
| ResourceFiler             | Asm   |           |           |
| Messages                  | Asm   |           |           |
| MessageTrans              | Asm   | Functional<sup><a name="footnotereturn-8"></a>[note 12](#foodnote-messagetrans)</sup>  | Functional<sup><a name="footnotereturn-9"></a>[note 12](#foodnote-messagetrans)</sup>  |
| FSLock                    | Asm   |           |           |
| TerritoryManager          | Asm   |           |           |
| UK                        | Asm   |           |           |
| International             | Asm   |           |           |
| SerialDeviceDriver        | Asm   |           |           |
| SerialDeviceSupport       | Asm   |           |           |
| Mouse                     | Asm   |           |           |
| SerialMouse               | Asm   |           |           |
| PS2Driver                 | Asm   |           |           |
| InternationalKeyboard     | Asm   |           |           |
| KeyInput                  | C     | -         | Built     |
| FileCore                  | Asm   |           |           |
| ADFS                      | Asm   |           |           |
| ADFSFiler                 | Asm   |           |           |
| RamFS                     | Asm   |           |           |
| RAMFSFiler                | Asm   |           |           |
| CDFS                      | Asm   |           |           |
| CDFSFiler                 | C     | -         |           |
| DOSFS                     | C     | -         |           |
| SystemDevices             | Asm   |           |           |
| PipeFS                    | Asm   |           |           |
| AIF                       | Asm   |           |           |
| TransientUtility          | Asm   |           |           |
| BASIC                     | Asm   | Stub<sup><a name="footnotereturn-10"></a>[note 9](#foodnote-srevill)</sup>  |           |
| BASIC64                   | Asm   |           |           |
| BASICTrans                | Asm   |           |           |
| Obey                      | Asm   | Complete<sup><a name="footnotereturn-11"></a>[note 10](#foodnote-jstamp)</sup>       |           |
| DDEUtils                  | Asm   |           |           |
| PathUtils                 | C     | -         | Functional |
| SysLog                    | C     | -         |           |
| BootCommands              | C     | -         |           |
| GameModes                 | Asm   |           |           |
| ScreenModes               | Asm   |           |           |
| ScreenBlanker             | Asm   |           |           |
| ScrSaver                  | C     | -         |           |
| SoundDMA                  | Asm   |           |           |
| SoundChannels             | Asm   |           |           |
| WaveSynth                 | Asm   |           |           |
| StringLib                 | Asm   |           |           |
| Percussion                | Asm   |           |           |
| SoundScheduler            | Asm   |           |           |
| SharedSound               | Asm   |           |           |
| SystemBell                | Asm   | Functional | Functional |
| DeviceFS                  | Asm   |           |           |
| ParallelDeviceDriver      | Asm   |           |           |
| ColourTrans               | Asm   |           |           |
| Draw                      | Asm   |           |           |
| SpriteExtend              | Asm/C |           |           |
| ColourMap                 | C     | -         |           |
| BlendTable                | C     | -         | Built     |
| InverseTable              | Asm   |           |           |
| DrawFile                  | C     | -         |           |
| FontMap                   | C     | -         |           |
| ZLib                      | C     | -         | Built     |
| PNG                       | C     | -         |           |
| ROMFonts                  | Asm   |           |           |
| FontManager               | Asm   |           |           |
| SuperSample               | Asm   |           |           |
| ImageFileConvert          | C     | -         |           |
| CompressJPEG              | C     | -         |           |
| ConvertPNG                | C     | -         |           |
| ConvertBMP                | C     | -         |           |
| ConvertGIF                | C     | -         |           |
| ConvertICO                | C     | -         |           |
| ConvertPNM                | C     | -         |           |
| ConvertSprite             | C     | -         |           |
| ConvertSun                | C     | -         |           |
| ConvertXBM                | C     | -         |           |
| ConvertPCX                | C     | -         |           |
| ConvertClear              | C     | -         |           |
| ImageFileRender           | C     | -         | Functional |
| ImageFileRender_Artworks  | C     | -         |           |
| Zipper                    | C     | -         |           |
| PrinterBuffer             | Asm   | Functional | Functional |
| PDriver                   | Asm   |           |           |
| PDriverDP                 | Asm   |           |           |
| PDumperSupport            | Asm   |           |           |
| PDumper24                 | Asm   |           |           |
| PDumperCX                 | Asm   |           |           |
| PDumperDM                 | Asm   |           |           |
| PDumperE2                 | Asm   |           |           |
| PDumperIW                 | Asm   |           |           |
| PDumperLJ                 | Asm   |           |           |
| PDriverPS                 | Asm   |           |           |
| MakePSFont                | Asm   |           |           |
| RemotePrinterSupport      | C     | -         |           |
| RemotePrinterMessages     | Asm   |           |           |
| WindowManager             | Asm/C |           |           |
| FilterManager             | Asm   |           |           |
| RedrawManager             | Asm   |           |           |
| Desktop                   | Asm   |           |           |
| IconBorderPlain           | C     | -         |           |
| IconBorderRound           | C     | -         |           |
| TaskManager               | Asm   |           |           |
| ShellCLI                  | Asm   |           |           |
| DisplayManager            | Asm   |           |           |
| DragASprite               | Asm   |           |           |
| DragAnObject              | Asm   |           |           |
| Filer                     | Asm/C |           |           |
| FilerSWIs                 | Asm   |           |           |
| Filer_Action              | C     | -         |           |
| Free                      | Asm   |           |           |
| Pinboard                  | Asm   |           |           |
| ClipboardHolder           | C     | -         |           |
| WindowScroll              | C     | -         |           |
| ColourPicker              | C     | -         |           |
| TaskWindow                | Asm   |           |           |
| NetI                      | Asm   |           |           |
| NetFS                     | Asm   |           |           |
| NetStatus                 | Asm   |           |           |
| NetFiler                  | Asm   |           |           |
| NetPrint                  | Asm   |           |           |
| MbufManager               | Asm   |           |           |
| Internet                  | C     | -         |           |
| InetServices              | C     | -         |           |
| Resolver                  | C     | -         |           |
| MimeMap                   | C     | -         |           |
| InternetTime              | C     | -         |           |
| InetConfigure             | C     | -         |           |
| DHCPClient                | C     | -         |           |
| ZeroConf                  | C     | -         |           |
| RouterDiscovery           | C     | -         |           |
| Freeway                   | C     | -         |           |
| FreewayHosts              | C     | -         |           |
| ShareFS                   | C     | -         |           |
| LanManFS                  | C     | -         |           |
| Toolbox                   | C     | -         |           |
| Window                    | C     | -         |           |
| Menu                      | C     | -         |           |
| Iconbar                   | C     | -         |           |
| ColourDbox                | C     | -         |           |
| ColourMenu                | C     | -         |           |
| DCS                       | C     | -         |           |
| FileInfo                  | C     | -         |           |
| FontDbox                  | C     | -         |           |
| FontMenu                  | C     | -         |           |
| PrintDbox                 | C     | -         |           |
| ProgInfo                  | C     | -         |           |
| SaveAs                    | C     | -         |           |
| Scale                     | C     | -         |           |
| GDivider                  | C     | -         |           |
| ToolAction                | C     | -         |           |
| TextGadgets               | C     | -         |           |
| ImageFileGadget           | C     | -         |           |
| CDFSResources             | Asm   |           |           |
| CDFSdriver                | Asm   |           |           |
| CDFSSoftATAPI             | Asm   |           |           |
| CDFSSoftChinonEESOX       | Asm   |           |           |
| CDFSSoftHitachiEESOX      | Asm   |           |           |
| CDFSSoftPhilipsEESOX      | Asm   |           |           |
| CDFSSoftSonyEESOX         | Asm   |           |           |
| CDFSSoftToshibaEESOX      | Asm   |           |           |
| LegacyBBC                 | Asm   |           |           |
| LegacyScreen              | Asm   |           |           |
| BBCEconet                 | Asm   |           |           |
| SpriteUtils               | Asm   | Stub<sup><a name="footnotereturn-12"></a>[note 7](#foodnote-spriteutils)</sup>  | Stub<sup><a name="footnotereturn-13"></a>[note 7](#foodnote-spriteutils)</sup>  |
| OwnerBanner               | Asm   | Functional<sup><a name="footnotereturn-14"></a>[note 6](#foodnote-ownerbanner)</sup>  | Functional<sup><a name="footnotereturn-15"></a>[note 6](#foodnote-ownerbanner)</sup>  |
| IRQUtils                  | Asm   |           |           |
| WindowUtils               | Asm   |           |           |
| CallASWI                  | Asm   |           |           |
| BootNet                   | Asm   |           |           |
| AUNMsgs                   | Asm   |           |           |
| !Alarm                    | BASIC |           |           |
| LibraryHelp               | C     | -         | Functional     |
| ErrorLog                  | C     | -         | Built     |

### New ROM modules

| Name                      | C-state   | 64-state  |
|---------------------------|-----------|-----------|
| SystemVarsDefaults        | Functional     | Functional     |


### System modules

| Name                      | Lang  | C-state   | 64-state  |
|---------------------------|-------|-----------|-----------|
| RateTracker               | C     | -         | Built     |

(to be updated)


### Additional modules

| Name                      | Lang  | C-state   | 64-state  |
|---------------------------|-------|-----------|-----------|
| IconBorderBeveled         | C     | -         | Built     |
| IconBorderCrossy          | C     | -         | Built     |
| IconBorderFob             | C     | -         | Built     |
| IconBorderPlain           | C     | -         | Built     |
| IconBorderPlainPopping    | C     | -         | Built     |
| IconBorderSkins           | C     | -         | Built     |



<sup><a name="foodnote-1"></a>note 1</sup>: Vector claims are not supported yet in RISC OS Pyromaniac or CMunge. [⏎](#footnotereturn-0) [⏎](#footnotereturn-6)


<sup><a name="foodnote-cmungehelp"></a>note 2</sup>: CMunge does not support help code yet. [⏎](#footnotereturn-1) [⏎](#footnotereturn-2)

<sup><a name="foodnote-cmungegeneric"></a>note 3</sup>: CMunge does not support generic veneers yet.

<sup><a name="foodnote-debugger"></a>note 4</sup>: Debugger Functional in 32bit and 64bit, and decodes ARM, Thumb and AArch64. [⏎](#footnotereturn-4) [⏎](#footnotereturn-5)

<sup><a name="foodnote-buffermanager"></a>note 5</sup>: Buffer vectors InsV, RemV, CnPV have very poor interfaces, which should not be propagated into RISC OS 64. [⏎](#footnotereturn-3)

<sup><a name="foodnote-ownerbanner"></a>note 6</sup>: Only the text part of the banner is currently implemented. [⏎](#footnotereturn-14) [⏎](#footnotereturn-15)

<sup><a name="foodnote-spriteutils"></a>note 7</sup>: Does not support the vector handling yet. [⏎](#footnotereturn-12) [⏎](#footnotereturn-13)

<sup><a name="foodnote-hourglass"></a>note 8</sup>: Although the base is in C, the generated sections are in assembler. [⏎](#footnotereturn-7)

<sup><a name="foodnote-srevill"></a>note 9</sup>: Being worked on by Steve Revill. [⏎](#footnotereturn-10)

<sup><a name="foodnote-jstamp"></a>note 10</sup>: Completed by Julie Stamp. [⏎](#footnotereturn-11)

<sup><a name="foodnote-crash"></a>note 11</sup>: Current crashes when run.

<sup><a name="foodnote-messagetrans"></a>note 12</sup>: Missing dictionary calls. [⏎](#footnotereturn-8) [⏎](#footnotereturn-9)

### ROM resources

| Name          | Filetype  | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|-----------|
| BootMenu      | Absolute  | C         | -         | Functional<sup><a name="footnotereturn-16"></a>[note 13](#foodnote-network)</sup> <sup><a name="footnotereturn-17"></a>[note 14](#foodnote-link)</sup>  |
| Repeat        | Absolute  | C         | -         |           |


<sup><a name="foodnote-network"></a>note 13</sup>: Network libraries are not currently implemented, so no networking is available. [⏎](#footnotereturn-16) [⏎](#footnotereturn-28) [⏎](#footnotereturn-29) [⏎](#footnotereturn-30) [⏎](#footnotereturn-33)

<sup><a name="foodnote-link"></a>note 14</sup>: Linking isn't available so dynamic loaded entries are not possible. [⏎](#footnotereturn-17)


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
| LoadCMOS      | Absolute  | C         | -         | <sup><a name="footnotereturn-18"></a>[note 15](#foodnote-libsupport)</sup>  |
| MD5Hash       | Absolute  | C         | -         | Built     |
| MiniGZip      | Absolute  | C         | -         | <sup><a name="footnotereturn-19"></a>[note 21](#foodnote-libzlib)</sup>  |
| MiniGrep      | Absolute  | C         | -         | Built     |
| MiniUnzip     | Absolute  | C         | -         | Built     |
| MiniZip       | Absolute  | C         | -         | Built     |
| Repeat        | Absolute  | C         | -         | <sup><a name="footnotereturn-20"></a>[note 16](#foodnote-csystem)</sup>  |
| SafeLogon     | Absolute  | C         | -         | Built     |
| ScanLibs      | BASIC     | Script    | -         | Built     |
| SysPaths      | Absolute  | C         | -         | <sup><a name="footnotereturn-21"></a>[note 15](#foodnote-libsupport)</sup>  |
| X             | Utility   | Asm       |           |           |


<sup><a name="foodnote-libsupport"></a>note 15</sup>: The support library doesn't currently build for 64-bit. [⏎](#footnotereturn-18) [⏎](#footnotereturn-21) [⏎](#footnotereturn-22)

<sup><a name="foodnote-csystem"></a>note 16</sup>: The system() call is not currently implemented for 64-bit. [⏎](#footnotereturn-20) [⏎](#footnotereturn-23)

### Boot utilities

| Name          | Filetype  | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|-----------|
| AddToRMA      | Utility   | Asm       |           |           |
| BandLimit     | Absolute  | C         | -         | Built     |
| BootLog       | Module    | C         | -         | Built     |
| BootRun       | Obey      | Script    |           |           |
| BootVars      | Absolute  | C         | -         | <sup><a name="footnotereturn-22"></a>[note 15](#foodnote-libsupport)</sup>  |
| CheckMouse    | Absolute  | C         | -         | Built     |
| DeskCheck     | BASIC     | Script    |           |           |
| DeskRun       | Obey      | Script    |           |           |
| Desktop       | Desktop   | Script    |           |           |
| ErrorLog      | Module    | C         | -         | Built     |
| FileCoreCheck | Absolute  | C         | -         | <sup><a name="footnotereturn-23"></a>[note 16](#foodnote-csystem)</sup>  |
| FreePool      | Utility   | Asm       |           |           |
| HWScan        | Absolute  | C         | -         |           |
| LibraryHlp    | Module    | C         | -         | Functional     |
| MemFix        | Module    | Asm       |           |           |
| PatchApp      | Module    | C         | -         |           |
| SetChoices    | Obey      | Script    |           |           |
| ShrinkRMA     | Utility   | Asm       |           |           |
| Softload      | Absolute  | C         | -         |           |
| UnplugTbox    | BASIC     | Script    | -         |           |
| VProtect      | Module    | Binary    |           |           |


## Libraries

Libraries have a slightly different lifecycle, as they don't produce a tool or module themselves which is usable, but are used by others. As such, the `Built` state indicates that the library has been exported and is available for use - but that it hasn't been validated that it works properly.

| Name          | Lang      | C-state   | 64-state  |
|---------------|-----------|-----------|-----------|
| C library     | C/Asm     | -         | Functional<sup><a name="footnotereturn-24"></a>[note 17](#foodnote-clib)</sup>  |
| OSLib         | DSL/Asm   |           | Functional<sup><a name="footnotereturn-25"></a>[note 18](#foodnote-oslib)</sup>  |
| Base64        | C         | -         | Built   |
| ANTMemLib     | C         | -         | |
| AOFLink       | C         | -         | <sup><a name="footnotereturn-26"></a>[note 19](#foodnote-aoflink)</sup>  |
| Asm           | Asm       |           | |
| AsmDebug      | Asm       |           | |
| Base64        | C         | -         | Built |
| CLX           | C         | -         | Built |
| Configure     | C         | -         | <sup><a name="footnotereturn-27"></a>[note 20](#foodnote-libtoolbox)</sup>  |
| DES           | C         | -         | Built |
| Desk          | C         | -         | |
| DeskLib       | C         | -         | |
| FindResolver  | C         | -         | <sup><a name="footnotereturn-28"></a>[note 13](#foodnote-network)</sup>  |
| Fortify       | C         | -         | Built |
| GResolve      | C         | -         | <sup><a name="footnotereturn-29"></a>[note 13](#foodnote-network)</sup>  |
| GetOpt        | C         | -         | Built |
| IFCLib        | C         | -         | Built |
| INIRead       | C         | -         | Built |
| Interact      | C         | -         | Built |
| Interfaces    | C         | -         | <sup><a name="footnotereturn-30"></a>[note 13](#foodnote-network)</sup>  |
| JBacktrace    | C         | -         | <sup><a name="footnotereturn-31"></a>[note 22](#foodnote-architecture)</sup>  |
| JavaScript    | C         | -         | |
| LongLong      | C         | -         | |
| MD5           | C         | -         | Built |
| MemCheck      | C         | -         | <sup><a name="footnotereturn-32"></a>[note 22](#foodnote-architecture)</sup>  |
| MiniDump      | C         | -         | |
| ModMalloc     | C         | -         | |
| ModuleTask    | Asm       |           | |
| ModuleWrap    | Asm       |           | |
| PBTS          | C         | -         | |
| PlainArgv     | C         | -         | |
| RISC_OSLib    | C         | -         | |
| RISC_OSLibSA  | C         | -         | |
| ROLib         | C         | -         | Built |
| RegExp        | C         | -         | Built |
| Resolver      | C         | -         | <sup><a name="footnotereturn-33"></a>[note 13](#foodnote-network)</sup>  |
| SCLStubsG     | C         | -         | <sup><a name="footnotereturn-34"></a>[note 22](#foodnote-architecture)</sup>  |
| SHA1          | C         | -         | Built |
| SQLite        | C         | -         | |
| Support       | C         | -         | |
| TCPIPLibs     | C         | -         | |
| TGRlib        | C         | -         | |
| TIFF          | C         | -         | |
| TaskWindow    | C         | -         | <sup><a name="footnotereturn-35"></a>[note 20](#foodnote-libtoolbox)</sup>  |
| Throwback     | C         | -         | Built |
| URLFetch      | C         | -         | Built |
| WebImage      | C         | -         | |
| WimpKeyName   | C         | -         | Built |
| Zipper        | C         | -         | Built |
| mDNSCore      | C         | -         | Built |


<sup><a name="foodnote-clib"></a>note 17</sup>: C library has been reimplemented, using open source and custom components. [⏎](#footnotereturn-24)

<sup><a name="foodnote-oslib"></a>note 18</sup>: Most OSLib SWI interfaces have been implemented and exported, although some are not functional. [⏎](#footnotereturn-25)


<sup><a name="foodnote-aoflink"></a>note 19</sup>: AOFLink isn't relevant for 64-bit. [⏎](#footnotereturn-26)

<sup><a name="foodnote-libtoolbox"></a>note 20</sup>: Requires Toolbox libraries. [⏎](#footnotereturn-27) [⏎](#footnotereturn-35)

<sup><a name="foodnote-libzlib"></a>note 21</sup>: Requires ZLib library. [⏎](#footnotereturn-19)

<sup><a name="foodnote-architecture"></a>note 22</sup>: Isn't relevant for AArch64? [⏎](#footnotereturn-31) [⏎](#footnotereturn-32) [⏎](#footnotereturn-34)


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
| C Compiler    | cc (Norcroft)          | C         | -         | N/A<sup><a name="footnotereturn-36"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| C Compiler    | gcc (GCC)              | C         |           | N/A<sup><a name="footnotereturn-37"></a>[note 29](#foodnote-gcc)</sup>       | Functional<sup><a name="footnotereturn-38"></a>[note 36](#foodnote-riscos64-cc)</sup>  | Via Docker           | Via WSL?       |
| C Compiler    | tcc (as compiler)      | C         |           | Functional<sup><a name="footnotereturn-39"></a>[note 30](#foodnote-tcc)</sup>  | No                     | Functional<sup><a name="footnotereturn-40"></a>[note 30](#foodnote-tcc)</sup>      |                |
| C++ Compiler  | c++ (Norcroft)         | C         | -         | N/A<sup><a name="footnotereturn-41"></a>[note 23](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-42"></a>[note 24](#foodnote-cfront)</sup>  | N/A             | N/A                  | N/A            |
| Assembler     | objasm (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-43"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Assembler     | gas (GCC)              | C         |           | N/A<sup><a name="footnotereturn-44"></a>[note 31](#foodnote-gas)</sup>       | Functional<sup><a name="footnotereturn-45"></a>[note 37](#foodnote-riscos64-objasm)</sup>   | Via Docker      | Via WSL?       |
| Linker        | link (Norcroft)        | C         | -         | N/A<sup><a name="footnotereturn-46"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Linker        | ld (BinUtils)          | C         |           | N/A<sup><a name="footnotereturn-47"></a>[note 32](#foodnote-ld)</sup>        | Functional<sup><a name="footnotereturn-48"></a>[note 38](#foodnote-riscos64-link)</sup>     | Via Docker      | Via WSL?       |
| Linker        | tcc (as linker)        | C         |           | Built<sup><a name="footnotereturn-49"></a>[note 30](#foodnote-tcc)</sup>     | No                       | Built<sup><a name="footnotereturn-50"></a>[note 30](#foodnote-tcc)</sup>           |                |
| Lib maker     | libfile (Norcroft)     | C         | -         | N/A<sup><a name="footnotereturn-51"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Lib maker     | makealf                | C         | -         | N/A<sup><a name="footnotereturn-52"></a>[note 33](#foodnote-makealf)</sup>   | N/A                      | N/A                  | N/A            |
| Lib maker     | ar (BinUtils)          | C         |           | N/A<sup><a name="footnotereturn-53"></a>[note 34](#foodnote-ar)</sup>        | Functional<sup><a name="footnotereturn-54"></a>[note 39](#foodnote-riscos64-libfile)</sup>  | Via Docker      | Via WSL?       |
| Module header | cmhg (Norcroft)        | C         | -         | N/A<sup><a name="footnotereturn-55"></a>[note 23](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-56"></a>[note 25](#foodnote-cmhg)</sup>  | N/A               | N/A                  | N/A            |
| Module header | cmunge                 | C         | -         | Functional<sup><a name="footnotereturn-57"></a>[note 28](#foodnote-cmunge)</sup>  | Functional          | Functional           | N/A            |
| Make tool     | amu (Norcroft)         | C         | -         | N/A<sup><a name="footnotereturn-58"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Make tool     | make (GNU)             | C         |           | N/A<sup><a name="footnotereturn-59"></a>[note 35](#foodnote-make)</sup>      | Functional<sup><a name="footnotereturn-60"></a>[note 35](#foodnote-make)</sup>         | Functional<sup><a name="footnotereturn-61"></a>[note 35](#foodnote-make)</sup>     | Via WSL?       |
| AOF-to-C      | aoftoc (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-62"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Bin-to-AOF    | binaof (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-63"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Decode AOF    | decaof (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-64"></a>[note 23](#foodnote-norcroft)</sup>  | N/A                      | N/A                  | N/A            |
| Code compress | squeeze (Norcroft)     | C         | -         | N/A<sup><a name="footnotereturn-65"></a>[note 23](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-66"></a>[note 27](#foodnote-squeeze)</sup>  | N/A            | N/A                  | N/A            |
| Code compress | modsqz (Norcroft)      | C         | -         | N/A<sup><a name="footnotereturn-67"></a>[note 23](#foodnote-norcroft)</sup> <sup><a name="footnotereturn-68"></a>[note 26](#foodnote-modsqz)</sup>  | N/A             | N/A                  | N/A            |



### Additional tools

| Tool         | Name                   | Lang      | C-state   | 64-state       | Linux                    | Mac                  | Windows        |
|--------------|------------------------|-----------|-----------|----------------|--------------------------|----------------------|----------------|
| Perl         | perl (5.001)           | C         | -         | Functional<sup><a name="footnotereturn-69"></a>[note 40](#foodnote-perl)</sup>  |                       |                      |                |
| Detokeniser  | basicdetokenise        | C         | -         |                |                          |                      |                |
| Tokeniser    | basictokenise          | Perl      |           |                | Functional               | Functional                |                |
| Parser gen   | bison                  | C         | -         | Built<sup><a name="footnotereturn-70"></a>[note 41](#foodnote-bison)</sup>   |                          |                      |                |
| OSLib gen    | defmod                 | C         | -         |                | N/A<sup><a name="footnotereturn-71"></a>[note 43](#foodnote-defmod)</sup>              |                      |                |
| OSLib gen    | oslib parser           | Python    |           |                | Functional<sup><a name="footnotereturn-72"></a>[note 43](#foodnote-defmod)</sup>       | Works<sup><a name="footnotereturn-73"></a>[note 43](#foodnote-defmod)</sup>        |                |
| Lex analyser | flex                   | C         | -         | Built<sup><a name="footnotereturn-74"></a>[note 42](#foodnote-flex)</sup>    |                          |                      |                |
| Header maker | hdrtoh                 | Perl      |           |                |                          |                      |                |
| Cat file     | kitten                 | C         | -         | Functional<sup><a name="footnotereturn-75"></a>[note 45](#foodnote-kitten)</sup>  |                     |                      |                |
| Mod decoder  | modservices            | C         | -         | Functional<sup><a name="footnotereturn-76"></a>[note 46](#foodnote-modservices)</sup>  |                |                      |                |
| Stream edit  | sed                    | C         | -         | Built<sup><a name="footnotereturn-77"></a>[note 47](#foodnote-sed)</sup>     |                          |                      |                |
| Version Trans | vtranslate            | C         | -         | Functional<sup><a name="footnotereturn-78"></a>[note 48](#foodnote-vtranslate)</sup> |                  |                      |                |


<sup><a name="foodnote-norcroft"></a>note 23</sup>: The Norcroft toolchain only builds 32-bit binaries, so it is not useful to port this to RISC OS 64. As other compilers exist for AArch64 code, it is more sensible to use them instead of updating the aging Norcroft toolchain. [⏎](#footnotereturn-36) [⏎](#footnotereturn-41) [⏎](#footnotereturn-43) [⏎](#footnotereturn-46) [⏎](#footnotereturn-51) [⏎](#footnotereturn-55) [⏎](#footnotereturn-58) [⏎](#footnotereturn-62) [⏎](#footnotereturn-63) [⏎](#footnotereturn-64) [⏎](#footnotereturn-65) [⏎](#footnotereturn-67)

<sup><a name="foodnote-cfront"></a>note 24</sup>: CFront hasn't even been attempted, as it is ancient and doesn't really support modern C++. It also doesn't built itself with C++ compilers. [⏎](#footnotereturn-42)

<sup><a name="foodnote-cmhg"></a>note 25</sup>: CMHG constructs the module header from binary code fragments, which would need to have significant changes to make it work with AArch64. CMunge is a better solution as it creates assembler files which can be examined and modified easily. [⏎](#footnotereturn-56)

<sup><a name="foodnote-modsqz"></a>note 26</sup>: Code compression is redundant these days as disc is cheap and fast. [⏎](#footnotereturn-68)

<sup><a name="foodnote-squeeze"></a>note 27</sup>: Code compression is redundant these days as disc is cheap and fast. [⏎](#footnotereturn-66)

<sup><a name="foodnote-cmunge"></a>note 28</sup>: CMunge has been updated to generate AArch64 module headers. Not all the interfaces are complete; in particular vector handlers cannot claim the vector as yet. [⏎](#footnotereturn-57)

<sup><a name="foodnote-gcc"></a>note 29</sup>: GCC has not been ported to RISC OS 64. [⏎](#footnotereturn-37)

<sup><a name="foodnote-tcc"></a>note 30</sup>: TCC has been ported to RISC OS 64 and demonstrated to create objects that are linkable. It can be compiled for macOS and will create code suitable for use on RISC OS 64. [⏎](#footnotereturn-39) [⏎](#footnotereturn-40) [⏎](#footnotereturn-49) [⏎](#footnotereturn-50)

<sup><a name="foodnote-gas"></a>note 31</sup>: GAS has not been ported to RISC OS 64. GAS has an ugly syntax, but can be used to build AArch64 binaries on other platforms. [⏎](#footnotereturn-44)

<sup><a name="foodnote-ld"></a>note 32</sup>: ld has not been ported to RISC OS 64. [⏎](#footnotereturn-47)

<sup><a name="foodnote-makealf"></a>note 33</sup>: MakeALF only operates on ALF files so has not been ported to RISC OS 64. [⏎](#footnotereturn-52)

<sup><a name="foodnote-ar"></a>note 34</sup>: ar has not been ported to RISC OS 64. [⏎](#footnotereturn-53)

<sup><a name="foodnote-make"></a>note 35</sup>: GNU make has not been ported to RISC OS 64. It can be used to orchestrate the building of AArch64 binaries for use with RISC OS 64 on other platforms, as a native tool. [⏎](#footnotereturn-59) [⏎](#footnotereturn-60) [⏎](#footnotereturn-61)

<sup><a name="foodnote-riscos64-cc"></a>note 36</sup>: The `riscos64-cc` tool has been created as a wrapper around `gcc` which sets up the necessary environment for building RISC OS 64 binaries. [⏎](#footnotereturn-38)

<sup><a name="foodnote-riscos64-objasm"></a>note 37</sup>: The `riscos64-objasm` tool has been created as a wrapper around `objasm2gas` and `as` which translates sources in `objasm` format to those that can be used by `as`, as ObjAsm is a much more familiar format for RISC OS users. [⏎](#footnotereturn-45)

<sup><a name="foodnote-riscos64-link"></a>note 38</sup>: The `riscos64-link` tool has been created as a wrapper around `ld` (with other tooling for function signatures and relocation code) to build RISC OS 64 binaries (AIF, RMF, Utility). [⏎](#footnotereturn-48)

<sup><a name="foodnote-riscos64-libfile"></a>note 39</sup>: The `riscos64-libfile` tool has been created as a wrapper around `ar`, which has `libfile` syntax to create libraries for RISC OS 64 (as a syntactic sugar). [⏎](#footnotereturn-54)

<sup><a name="foodnote-perl"></a>note 40</sup>: Perl in RISC OS 64 is functional, but cannot invoke commands due to the lack of `system` in the C library. [⏎](#footnotereturn-69)

<sup><a name="foodnote-bison"></a>note 41</sup>: Bison has been built but not tested in its built form. [⏎](#footnotereturn-70)

<sup><a name="foodnote-flex"></a>note 42</sup>: Flex has been built but not tested in its built form. [⏎](#footnotereturn-74)

<sup><a name="foodnote-defmod"></a>note 43</sup>: Defmod relies on AArch32 output, so is not useful for AArch64. [⏎](#footnotereturn-71) [⏎](#footnotereturn-72) [⏎](#footnotereturn-73)

<sup><a name="foodnote-oslib-parser"></a>note 44</sup>: The Python OSLib Parser can generate AArch64 code from OSLib def files.

<sup><a name="foodnote-kitten"></a>note 45</sup>: A small version of cat. [⏎](#footnotereturn-75)

<sup><a name="foodnote-modservices"></a>note 46</sup>: Lists services used by modules. For AArch64 this is only dispatched through a table, so is trivial to decode. [⏎](#footnotereturn-76)

<sup><a name="foodnote-sed"></a>note 47</sup>: SEd has been built but not tested in its built form. [⏎](#footnotereturn-77)

<sup><a name="foodnote-vtranslate"></a>note 48</sup>: Version number translator has been built and works. [⏎](#footnotereturn-78)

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
