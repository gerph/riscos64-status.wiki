# Module: WindowManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| WindowManager | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

Wimp is the Window Manager Protocol implementation: it owns RISC OS desktop windows, icons, menus, pointer/keyboard dispatch and task-to-task Wimp messaging. It is the foundational desktop service used by Filer, Pinboard, Switcher, TaskWindow, Toolbox and almost every GUI application; it reacts to memory/mode/resource changes so those clients see a consistent desktop.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)


## Relationships

![Diagram from Module_WindowManager](https://ro64status.riscos.online/Module_WindowManager-01-0c08b2c3200fdd55.png)

![Diagram from Module_WindowManager](https://ro64status.riscos.online/Module_WindowManager-02-ba44670b423e3d18.png)


## Discovered features


* Accesses page table
* Accesses task memory
* Has application environment
* Has argument parsing
* Has background processing
* Has directory access
* Has file access
* Has nvram state
* Has pointer control
* Has services
* Has services fast
* Has swis
* Is desktop application
* Sets variables
* Uses clipboard
* Uses console input
* Uses console output
* Uses dynamic area
* Uses graphics output
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Code variables |
| :black_square_button:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure WimpAutoFrontDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpAutoFrontIconBar` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpAutoMenuDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpAutoScrollDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpButtonType` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpClickSubmenu` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpDoubleClickDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpDoubleClickMove` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpDragDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpDragMove` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpFlags` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpFont` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpIconBarAcceleration` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpIconBarSpeed` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpIconiseButton` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpMenuDragDelay` |
| :black_square_button:      | :black_square_button:       | `*Configure WimpSpritePrecedence` |
| :black_square_button:      | :black_square_button:       | `*IconSprites` |
| :black_square_button:      | :black_square_button:       | `*Pointer` |
| :black_square_button:      | :black_square_button:       | `*ToolSprites` |
| :black_square_button:      | :black_square_button:       | `*WimpKillSprite` |
| :black_square_button:      | :black_square_button:       | `*WimpMode` |
| :black_square_button:      | :black_square_button:       | `*WimpPalette` |
| :black_square_button:      | :black_square_button:       | `*WimpSlot` |
| :black_square_button:      | :black_square_button:       | `*WimpTask` |
| :black_square_button:      | :black_square_button:       | `*WimpTextSelection` |
| :black_square_button:      | :black_square_button:       | `*WimpToolOrder` |
| :black_square_button:      | :black_square_button:       | `*WimpVisualFlags` |
| :black_square_button:      | :black_square_button:       | `*WimpWriteDir` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_Initialise` (&400C0) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateWindow` (&400C1) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateIcon` (&400C2) |
| :black_square_button:      | :black_square_button:       | `Wimp_DeleteWindow` (&400C3) |
| :black_square_button:      | :black_square_button:       | `Wimp_DeleteIcon` (&400C4) |
| :black_square_button:      | :black_square_button:       | `Wimp_OpenWindow` (&400C5) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseWindow` (&400C6) |
| :black_square_button:      | :black_square_button:       | `Wimp_Poll` (&400C7) |
| :black_square_button:      | :black_square_button:       | `Wimp_RedrawWindow` (&400C8) |
| :black_square_button:      | :black_square_button:       | `Wimp_UpdateWindow` (&400C9) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetRectangle` (&400CA) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowState` (&400CB) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowInfo` (&400CC) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetIconState` (&400CD) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetIconState` (&400CE) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetPointerInfo` (&400CF) |
| :black_square_button:      | :black_square_button:       | `Wimp_DragBox` (&400D0) |
| :black_square_button:      | :black_square_button:       | `Wimp_ForceRedraw` (&400D1) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetCaretPosition` (&400D2) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetCaretPosition` (&400D3) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateMenu` (&400D4) |
| :black_square_button:      | :black_square_button:       | `Wimp_DecodeMenu` (&400D5) |
| :black_square_button:      | :black_square_button:       | `Wimp_WhichIcon` (&400D6) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetExtent` (&400D7) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetPointerShape` (&400D8) |
| :black_square_button:      | :black_square_button:       | `Wimp_OpenTemplate` (&400D9) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseTemplate` (&400DA) |
| :black_square_button:      | :black_square_button:       | `Wimp_LoadTemplate` (&400DB) |
| :black_square_button:      | :black_square_button:       | `Wimp_ProcessKey` (&400DC) |
| :black_square_button:      | :black_square_button:       | `Wimp_CloseDown` (&400DD) |
| :black_square_button:      | :black_square_button:       | `Wimp_StartTask` (&400DE) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReportError` (&400DF) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetWindowOutline` (&400E0) |
| :black_square_button:      | :black_square_button:       | `Wimp_PollIdle` (&400E1) |
| :black_square_button:      | :black_square_button:       | `Wimp_PlotIcon` (&400E2) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetMode` (&400E3) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetPalette` (&400E4) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadPalette` (&400E5) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetColour` (&400E6) |
| :black_square_button:      | :black_square_button:       | `Wimp_SendMessage` (&400E7) |
| :black_square_button:      | :black_square_button:       | `Wimp_CreateSubMenu` (&400E8) |
| :black_square_button:      | :black_square_button:       | `Wimp_SpriteOp` (&400E9) |
| :black_square_button:      | :black_square_button:       | `Wimp_BaseOfSprites` (&400EA) |
| :black_square_button:      | :black_square_button:       | `Wimp_BlockCopy` (&400EB) |
| :black_square_button:      | :black_square_button:       | `Wimp_SlotSize` (&400EC) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadPixTrans` (&400ED) |
| :black_square_button:      | :black_square_button:       | `Wimp_ClaimFreeMemory` (&400EE) |
| :black_square_button:      | :black_square_button:       | `Wimp_CommandWindow` (&400EF) |
| :black_square_button:      | :black_square_button:       | `Wimp_TextColour` (&400F0) |
| :black_square_button:      | :black_square_button:       | `Wimp_TransferBlock` (&400F1) |
| :black_square_button:      | :black_square_button:       | `Wimp_ReadSysInfo` (&400F2) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetFontColours` (&400F3) |
| :black_square_button:      | :black_square_button:       | `Wimp_GetMenuState` (&400F4) |
| :black_square_button:      | :black_square_button:       | `Wimp_RegisterFilter` (&400F5) |
| :black_square_button:      | :black_square_button:       | `Wimp_AddMessages` (&400F6) |
| :black_square_button:      | :black_square_button:       | `Wimp_RemoveMessages` (&400F7) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetColourMapping` (&400F8) |
| :black_square_button:      | :black_square_button:       | `Wimp_TextOp` (&400F9) |
| :black_square_button:      | :black_square_button:       | `Wimp_SetWatchdogState` (&400FA) |
| :black_square_button:      | :black_square_button:       | `Wimp_Extend` (&400FB) |
| :black_square_button:      | :black_square_button:       | `Wimp_ResizeIcon` (&400FC) |
| :black_square_button:      | :black_square_button:       | `Wimp_AutoScroll` (&400FD) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_NewApplication` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |
| :black_square_button:      | :black_square_button:       | `Service_ValidateAddress` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `WrchV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Keyboard` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ErrorButtonPressed` |
| :black_square_button:      | :black_square_button:       | `Service_ErrorEnding` |
| :black_square_button:      | :black_square_button:       | `Service_ErrorStarting` |
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_MouseTrap` |
| :black_square_button:      | :black_square_button:       | `Service_TaskPageOut` |
| :black_square_button:      | :black_square_button:       | `Service_WimpCloseDown` |
| :black_square_button:      | :black_square_button:       | `Service_WimpPalette` |
| :black_square_button:      | :black_square_button:       | `Service_WimpRegisterFilters` |
| :black_square_button:      | :black_square_button:       | `Service_WimpReportError` |
| :black_square_button:      | :black_square_button:       | `Service_WimpSpritesMoved` |
| :black_square_button:      | :black_square_button:       | `Service_WimpToolSpritesMoved` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ClipboardHolder`
* `ColourMap`
* `ColourTrans`
* `Font`
* `Hourglass`
* `MessageTrans`
* `PDriver`
* `Portable`
* `ResourceFS`
* `ScreenBlanker`
* `TaskManager`
* `Territory`
* `Wimp`


