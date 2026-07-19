# Module: Window

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Window | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Window](https://ro64status.riscos.online/Module_Window-01-43fbc2ba32360f76.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Discovered features


* Has dynamic code
* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |
| :white_check_mark:      | :black_square_button:       | Desktop filter redraw |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |
| :white_check_mark:      | :black_square_button:       | Toolbox object |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Window_Gadgets` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Window_ClassSWI` (&82880) |
| :white_check_mark:      | :black_square_button:       | `Window_PostFilter` (&82881) |
| :white_check_mark:      | :black_square_button:       | `Window_PreFilter` (&82882) |
| :white_check_mark:      | :black_square_button:       | `Window_GetPointerInfo` (&82883) |
| :white_check_mark:      | :black_square_button:       | `Window_WimpToToolbox` (&82884) |
| :white_check_mark:      | :black_square_button:       | `Window_RegisterExternal` (&82885) |
| :white_check_mark:      | :black_square_button:       | `Window_DeregisterExternal` (&82886) |
| :white_check_mark:      | :black_square_button:       | `Window_SupportExternal` (&82887) |
| :white_check_mark:      | :black_square_button:       | `Window_RegisterFilter` (&82888) |
| :white_check_mark:      | :black_square_button:       | `Window_DeregisterFilter` (&82889) |
| :white_check_mark:      | :black_square_button:       | `Window_EnumerateGadgets` (&8288A) |
| :white_check_mark:      | :black_square_button:       | `Window_GadgetGetIconList` (&8288B) |
| :white_check_mark:      | :black_square_button:       | `Window_12` (&8288C) |
| :white_check_mark:      | :black_square_button:       | `Window_13` (&8288D) |
| :white_check_mark:      | :black_square_button:       | `Window_14` (&8288E) |
| :white_check_mark:      | :black_square_button:       | `Window_15` (&8288F) |
| :white_check_mark:      | :black_square_button:       | `Window_16` (&82890) |
| :white_check_mark:      | :black_square_button:       | `Window_17` (&82891) |
| :white_check_mark:      | :black_square_button:       | `Window_18` (&82892) |
| :white_check_mark:      | :black_square_button:       | `Window_19` (&82893) |
| :white_check_mark:      | :black_square_button:       | `Window_20` (&82894) |
| :white_check_mark:      | :black_square_button:       | `Window_21` (&82895) |
| :white_check_mark:      | :black_square_button:       | `Window_22` (&82896) |
| :white_check_mark:      | :black_square_button:       | `Window_23` (&82897) |
| :white_check_mark:      | :black_square_button:       | `Window_24` (&82898) |
| :white_check_mark:      | :black_square_button:       | `Window_25` (&82899) |
| :white_check_mark:      | :black_square_button:       | `Window_26` (&8289A) |
| :white_check_mark:      | :black_square_button:       | `Window_27` (&8289B) |
| :white_check_mark:      | :black_square_button:       | `Window_28` (&8289C) |
| :white_check_mark:      | :black_square_button:       | `Window_29` (&8289D) |
| :white_check_mark:      | :black_square_button:       | `Window_30` (&8289E) |
| :white_check_mark:      | :black_square_button:       | `Window_31` (&8289F) |
| :white_check_mark:      | :black_square_button:       | `Window_32` (&828A0) |
| :white_check_mark:      | :black_square_button:       | `Window_33` (&828A1) |
| :white_check_mark:      | :black_square_button:       | `Window_34` (&828A2) |
| :white_check_mark:      | :black_square_button:       | `Window_35` (&828A3) |
| :white_check_mark:      | :black_square_button:       | `Window_36` (&828A4) |
| :white_check_mark:      | :black_square_button:       | `Window_37` (&828A5) |
| :white_check_mark:      | :black_square_button:       | `Window_38` (&828A6) |
| :white_check_mark:      | :black_square_button:       | `Window_39` (&828A7) |
| :white_check_mark:      | :black_square_button:       | `Window_40` (&828A8) |
| :white_check_mark:      | :black_square_button:       | `Window_41` (&828A9) |
| :white_check_mark:      | :black_square_button:       | `Window_42` (&828AA) |
| :white_check_mark:      | :black_square_button:       | `Window_43` (&828AB) |
| :white_check_mark:      | :black_square_button:       | `Window_44` (&828AC) |
| :white_check_mark:      | :black_square_button:       | `Window_45` (&828AD) |
| :white_check_mark:      | :black_square_button:       | `Window_46` (&828AE) |
| :white_check_mark:      | :black_square_button:       | `Window_47` (&828AF) |
| :white_check_mark:      | :black_square_button:       | `Window_48` (&828B0) |
| :white_check_mark:      | :black_square_button:       | `Window_49` (&828B1) |
| :white_check_mark:      | :black_square_button:       | `Window_50` (&828B2) |
| :white_check_mark:      | :black_square_button:       | `Window_51` (&828B3) |
| :white_check_mark:      | :black_square_button:       | `Window_52` (&828B4) |
| :white_check_mark:      | :black_square_button:       | `Window_53` (&828B5) |
| :white_check_mark:      | :black_square_button:       | `Window_54` (&828B6) |
| :white_check_mark:      | :black_square_button:       | `Window_55` (&828B7) |
| :white_check_mark:      | :black_square_button:       | `Window_56` (&828B8) |
| :white_check_mark:      | :black_square_button:       | `Window_57` (&828B9) |
| :white_check_mark:      | :black_square_button:       | `Window_58` (&828BA) |
| :white_check_mark:      | :black_square_button:       | `Window_59` (&828BB) |
| :white_check_mark:      | :black_square_button:       | `Window_60` (&828BC) |
| :white_check_mark:      | :black_square_button:       | `Window_61` (&828BD) |
| :white_check_mark:      | :black_square_button:       | `Window_ExtractGadgetInfo` (&828BE) |
| :white_check_mark:      | :black_square_button:       | `Window_PlotGadget` (&828BF) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ModeChange` |
| :white_check_mark:      | :black_square_button:       | `Service_RedrawManagerInstalled` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskBorn` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskDied` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_WindowModuleDying` |
| :white_check_mark:      | :black_square_button:       | `Service_WindowModuleStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `DragAnObject`
* `DragASprite`
* `Font`
* `MessageTrans`
* `Redraw`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Toolbox`
* `Wimp`


