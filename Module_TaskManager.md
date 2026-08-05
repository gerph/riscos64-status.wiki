# Module: Switcher

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| TaskManager | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_TaskManager](https://ro64status.riscos.online/Module_TaskManager-01-4d16a6031e37d895.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Switcher is the desktop task-switcher and task-management UI. It tracks Wimp/Filer lifetime, screen-mode and dynamic-area changes, and TaskManager acknowledgements so it can show and switch the set of runnable desktop tasks, including their resource use.



## Relationships

![Diagram from Module_TaskManager](https://ro64status.riscos.online/Module_TaskManager-02-c0758bbb02bbf95d.png)

![Diagram from Module_TaskManager](https://ro64status.riscos.online/Module_TaskManager-03-ba44670b423e3d18.png)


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
| :black_square_button:      | :black_square_button:       | Desktop control icon |
| :black_square_button:      | :black_square_button:       | License info window |
| :black_square_button:      | :black_square_button:       | Displays running tasks |
| :black_square_button:      | :black_square_button:       | Displays memory usage for tasks |
| :black_square_button:      | :black_square_button:       | Displays module tasks separately |
| :black_square_button:      | :black_square_button:       | Tracks task initialisation and shutdown |
| :black_square_button:      | :black_square_button:       | Performs desktop shutdown |
| :black_square_button:      | :black_square_button:       | Displays next and free memory |
| :black_square_button:      | :black_square_button:       | Displays dynamic area usage |
| :black_square_button:      | :black_square_button:       | Tracks dynamic area creation and removal |
| :black_square_button:      | :black_square_button:       | Tracks dynamic area resizes |
| :black_square_button:      | :black_square_button:       | Handles TaskWindow hot key |
| :black_square_button:      | :black_square_button:       | Handles Command prompt hot key |
| :black_square_button:      | :black_square_button:       | Can quit applications |
| :black_square_button:      | :black_square_button:       | Confirmation of shutdown is configurable |
| :black_square_button:      | :black_square_button:       | Reboot option after shutdown |
| :black_square_button:      | :black_square_button:       | Automated reboot after shutdown is supported |
| :black_square_button:      | :black_square_button:       | Automated poweroff after shutdown is supported |
| :black_square_button:      | :black_square_button:       | Displays OS version in info box |
| :black_square_button:      | :black_square_button:       | Can launch !Configure |
| :black_square_button:      | :black_square_button:       | Can issue `Wimp_StartTask` queued from outside desktop |
| :black_square_button:      | :black_square_button:       | Can run commands from menu |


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


