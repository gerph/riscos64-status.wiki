# Module: ColourPicker

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ColourPicker | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ColourPicker](https://ro64status.riscos.online/Module_ColourPicker-01-ffad2c8dae534872.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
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
| :white_check_mark:      | :black_square_button:       | Desktop filter |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*ModelList` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ColourPicker_RegisterModel` (&47700) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_DeregisterModel` (&47701) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_OpenDialogue` (&47702) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_CloseDialogue` (&47703) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_UpdateDialogue` (&47704) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_ReadDialogue` (&47705) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_SetColour` (&47706) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_HelpReply` (&47707) |
| :white_check_mark:      | :black_square_button:       | `ColourPicker_ModelSWI` (&47708) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_ColourPickerLoaded` |
| :white_check_mark:      | :black_square_button:       | `Service_ModeChange` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :white_check_mark:      | :black_square_button:       | `Service_TerritoryStarted` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpCloseDown` |
| :white_check_mark:      | :black_square_button:       | `Service_WimpPalette` |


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
| :white_check_mark:      | :black_square_button:       | `Service_ColourPickerLoaded` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourPicker`
* `ColourTrans`
* `Filter`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `TaskManager`
* `Territory`
* `Wimp`


