# Module: CDFSdriver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| CDFSdriver | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_CDFSdriver](https://ro64status.riscos.online/Module_CDFSdriver-01-82ef1ff830111681.png)



### Completeness

| SWIs | Vectors | TOTAL |
| --- | --- | --- |
|  95.24% |   0.00% |  93.02% |


## Discovered features


* Has cd access
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `CD_ReadData` (&41241) |
| :white_check_mark:      | :white_check_mark:       | `CD_SeekTo` (&41242) |
| :white_check_mark:      | :white_check_mark:       | `CD_DriveStatus` (&41243) |
| :white_check_mark:      | :white_check_mark:       | `CD_DriveReady` (&41244) |
| :white_check_mark:      | :white_check_mark:       | `CD_GetParameters` (&41245) |
| :white_check_mark:      | :white_check_mark:       | `CD_SetParameters` (&41246) |
| :white_check_mark:      | :white_check_mark:       | `CD_OpenDrawer` (&41247) |
| :white_check_mark:      | :white_check_mark:       | `CD_EjectButton` (&41248) |
| :white_check_mark:      | :white_check_mark:       | `CD_EnquireAddress` (&41249) |
| :white_check_mark:      | :white_check_mark:       | `CD_EnquireDataMode` (&4124A) |
| :white_check_mark:      | :white_check_mark:       | `CD_PlayAudio` (&4124B) |
| :white_check_mark:      | :white_check_mark:       | `CD_PlayTrack` (&4124C) |
| :white_check_mark:      | :white_check_mark:       | `CD_AudioPause` (&4124D) |
| :white_check_mark:      | :white_check_mark:       | `CD_EnquireTrack` (&4124E) |
| :white_check_mark:      | :white_check_mark:       | `CD_ReadSubChannel` (&4124F) |
| :white_check_mark:      | :white_check_mark:       | `CD_CheckDrive` (&41250) |
| :white_check_mark:      | :white_check_mark:       | `CD_DiscChanged` (&41251) |
| :white_check_mark:      | :white_check_mark:       | `CD_StopDisc` (&41252) |
| :white_check_mark:      | :white_check_mark:       | `CD_DiscUsed` (&41253) |
| :white_check_mark:      | :white_check_mark:       | `CD_AudioStatus` (&41254) |
| :white_check_mark:      | :white_check_mark:       | `CD_Inquiry` (&41255) |
| :white_check_mark:      | :white_check_mark:       | `CD_DiscHasChanged` (&41256) |
| :white_check_mark:      | :white_check_mark:       | `CD_Control` (&41257) |
| :white_check_mark:      | :white_check_mark:       | `CD_Supported` (&41258) |
| :white_check_mark:      | :white_check_mark:       | `CD_Prefetch` (&41259) |
| :white_check_mark:      | :white_check_mark:       | `CD_Reset` (&4125A) |
| :white_check_mark:      | :white_check_mark:       | `CD_CloseDrawer` (&4125B) |
| :white_check_mark:      | :white_check_mark:       | `CD_IsDrawerLocked` (&4125C) |
| :white_check_mark:      | :white_check_mark:       | `CD_AudioControl` (&4125D) |
| :black_square_button:      | :black_square_button:       | `CD_LastError` (&4125E) |
| :white_check_mark:      | :white_check_mark:       | `CD_AudioLevel` (&4125F) |
| :white_check_mark:      | :white_check_mark:       | `CD_Register` (&41260) |
| :white_check_mark:      | :white_check_mark:       | `CD_Unregister` (&41261) |
| :black_square_button:      | :black_square_button:       | `CD_ByteCopy` (&41262) |
| :white_check_mark:      | :white_check_mark:       | `CD_Identify` (&41263) |
| :white_check_mark:      | :white_check_mark:       | `CD_ConvertToLBA` (&41264) |
| :white_check_mark:      | :white_check_mark:       | `CD_ConvertToMSF` (&41265) |
| :white_check_mark:      | :white_check_mark:       | `CD_ReadAudio` (&41266) |
| :white_check_mark:      | :white_check_mark:       | `CD_ReadUserData` (&41267) |
| :white_check_mark:      | :white_check_mark:       | `CD_SeekUserData` (&41268) |
| :white_check_mark:      | :white_check_mark:       | `CD_GetAudioParms` (&41269) |
| :white_check_mark:      | :white_check_mark:       | `CD_SetAudioParms` (&4126A) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UKSWIV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `CD`
* `MessageTrans`
* `SCSI`

