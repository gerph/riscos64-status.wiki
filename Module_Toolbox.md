# Module: Toolbox

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Toolbox | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Toolbox](https://ro64status.riscos.online/Module_Toolbox-01-d7ce98a4e91982d3.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Toolbox is the object-oriented GUI framework above Wimp. It creates, shows, hides, copies and destroys objects from templates; registers object modules and Wimp filters; owns Toolbox task lifetime; raises Toolbox events; and provides timers/resources. Object-class modules register with it rather than having applications manipulate all Wimp details directly.



## Relationships

![Diagram from Module_Toolbox](https://ro64status.riscos.online/Module_Toolbox-02-d994f25eb4ee40f1.png)

![Diagram from Module_Toolbox](https://ro64status.riscos.online/Module_Toolbox-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Has services
* Has services fast
* Has swis
* Is c
* Is desktop application
* Sets variables
* Uses dynamic area
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filter |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Toolbox_Objects` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Toolbox_CreateObject` (&44EC0) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_DeleteObject` (&44EC1) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_CopyObject` (&44EC2) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_ShowObject` (&44EC3) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_HideObject` (&44EC4) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetObjectInfo` (&44EC5) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_ObjectMiscOp` (&44EC6) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_SetClientHandle` (&44EC7) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetClientHandle` (&44EC8) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetObjectClass` (&44EC9) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetParent` (&44ECA) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetAncestor` (&44ECB) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetTemplateName` (&44ECC) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RaiseToolboxEvent` (&44ECD) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetSysInfo` (&44ECE) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_Initialise` (&44ECF) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_LoadResources` (&44ED0) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_NULL` (&44ED1) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_TimerOp` (&44EF8) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_Memory` (&44EF9) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_DeRegisterObjectModule` (&44EFA) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_TemplateLookUp` (&44EFB) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_GetInternalHandle` (&44EFC) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterObjectModule` (&44EFD) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterPreFilter` (&44EFE) |
| :white_check_mark:      | :black_square_button:       | `Toolbox_RegisterPostFilter` (&44EFF) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DynamicAreaRenumber` |
| :white_check_mark:      | :black_square_button:       | `Service_FilterManagerInstalled` |
| :white_check_mark:      | :black_square_button:       | `Service_Memory` |
| :white_check_mark:      | :black_square_button:       | `Service_PostInit` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |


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
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxDying` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxSubMenu` |
| :white_check_mark:      | :black_square_button:       | `Service_ToolboxTaskBorn` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Filter`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Toolbox`
* `Wimp`


