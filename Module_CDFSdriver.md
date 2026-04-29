# Module: CDFSdriver

## Development status

![Diagram from Module_CDFSdriver](https://ro64status.riscos.online/Module_CDFSdriver-01-67c773f8c3ce58b1.png)



### Completeness

| SWIs | Vectors | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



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
| :black_square_button:      | :black_square_button:       | `CD_ReadData` (&41241) |
| :black_square_button:      | :black_square_button:       | `CD_SeekTo` (&41242) |
| :black_square_button:      | :black_square_button:       | `CD_DriveStatus` (&41243) |
| :black_square_button:      | :black_square_button:       | `CD_DriveReady` (&41244) |
| :black_square_button:      | :black_square_button:       | `CD_GetParameters` (&41245) |
| :black_square_button:      | :black_square_button:       | `CD_SetParameters` (&41246) |
| :black_square_button:      | :black_square_button:       | `CD_OpenDrawer` (&41247) |
| :black_square_button:      | :black_square_button:       | `CD_EjectButton` (&41248) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireAddress` (&41249) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireDataMode` (&4124A) |
| :black_square_button:      | :black_square_button:       | `CD_PlayAudio` (&4124B) |
| :black_square_button:      | :black_square_button:       | `CD_PlayTrack` (&4124C) |
| :black_square_button:      | :black_square_button:       | `CD_AudioPause` (&4124D) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireTrack` (&4124E) |
| :black_square_button:      | :black_square_button:       | `CD_ReadSubChannel` (&4124F) |
| :black_square_button:      | :black_square_button:       | `CD_CheckDrive` (&41250) |
| :black_square_button:      | :black_square_button:       | `CD_DiscChanged` (&41251) |
| :black_square_button:      | :black_square_button:       | `CD_StopDisc` (&41252) |
| :black_square_button:      | :black_square_button:       | `CD_DiscUsed` (&41253) |
| :black_square_button:      | :black_square_button:       | `CD_AudioStatus` (&41254) |
| :black_square_button:      | :black_square_button:       | `CD_Inquiry` (&41255) |
| :black_square_button:      | :black_square_button:       | `CD_DiscHasChanged` (&41256) |
| :black_square_button:      | :black_square_button:       | `CD_Control` (&41257) |
| :black_square_button:      | :black_square_button:       | `CD_Supported` (&41258) |
| :black_square_button:      | :black_square_button:       | `CD_Prefetch` (&41259) |
| :black_square_button:      | :black_square_button:       | `CD_Reset` (&4125A) |
| :black_square_button:      | :black_square_button:       | `CD_CloseDrawer` (&4125B) |
| :black_square_button:      | :black_square_button:       | `CD_IsDrawerLocked` (&4125C) |
| :black_square_button:      | :black_square_button:       | `CD_AudioControl` (&4125D) |
| :black_square_button:      | :black_square_button:       | `CD_LastError` (&4125E) |
| :black_square_button:      | :black_square_button:       | `CD_AudioLevel` (&4125F) |
| :black_square_button:      | :black_square_button:       | `CD_Register` (&41260) |
| :black_square_button:      | :black_square_button:       | `CD_Unregister` (&41261) |
| :black_square_button:      | :black_square_button:       | `CD_ByteCopy` (&41262) |
| :black_square_button:      | :black_square_button:       | `CD_Identify` (&41263) |
| :black_square_button:      | :black_square_button:       | `CD_ConvertToLBA` (&41264) |
| :black_square_button:      | :black_square_button:       | `CD_ConvertToMSF` (&41265) |
| :black_square_button:      | :black_square_button:       | `CD_ReadAudio` (&41266) |
| :black_square_button:      | :black_square_button:       | `CD_ReadUserData` (&41267) |
| :black_square_button:      | :black_square_button:       | `CD_SeekUserData` (&41268) |
| :black_square_button:      | :black_square_button:       | `CD_GetAudioParms` (&41269) |
| :black_square_button:      | :black_square_button:       | `CD_SetAudioParms` (&4126A) |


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


