# Module: Switcher

## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Is desktop application
* Sets variables
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |
| :black_square_button:      | :black_square_button:       | Desktop filer icon |
| :black_square_button:      | :black_square_button:       | License info |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_ConfirmShutdown` |
| :black_square_button:      | :black_square_button:       | `*Desktop_TaskManager` |
| :black_square_button:      | :black_square_button:       | `*StartDesktopTask` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `TaskManager_TaskNameFromHandle` (&42680) |
| :black_square_button:      | :black_square_button:       | `TaskManager_EnumerateTasks` (&42681) |
| :black_square_button:      | :black_square_button:       | `TaskManager_Shutdown` (&42682) |
| :black_square_button:      | :black_square_button:       | `TaskManager_StartTask` (&42683) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaCreate` |
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaRemove` |
| :black_square_button:      | :black_square_button:       | `Service_DynamicAreaRenumber` |
| :black_square_button:      | :black_square_button:       | `Service_FilerDying` |
| :black_square_button:      | :black_square_button:       | `Service_MemoryMoved` |
| :black_square_button:      | :black_square_button:       | `Service_MessageFileClosed` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDown` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDownComplete` |
| :black_square_button:      | :black_square_button:       | `Service_ShutDownDismounting` |
| :black_square_button:      | :black_square_button:       | `Service_StartedFiler` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `Font`
* `Hourglass`
* `MessageTrans`
* `Portable`
* `Squash`
* `TaskManager`
* `Wimp`


