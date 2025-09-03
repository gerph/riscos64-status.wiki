# Module: SoundChannels

## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has sound output
* Has swis
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ChannelVoice` |
| :black_square_button:      | :black_square_button:       | `*Configure SoundDefault` |
| :black_square_button:      | :black_square_button:       | `*Sound` |
| :black_square_button:      | :black_square_button:       | `*Tuning` |
| :black_square_button:      | :black_square_button:       | `*Voices` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Sound_Volume` (&40180) |
| :black_square_button:      | :black_square_button:       | `Sound_SoundLog` (&40181) |
| :black_square_button:      | :black_square_button:       | `Sound_LogScale` (&40182) |
| :black_square_button:      | :black_square_button:       | `Sound_InstallVoice` (&40183) |
| :black_square_button:      | :black_square_button:       | `Sound_RemoveVoice` (&40184) |
| :black_square_button:      | :black_square_button:       | `Sound_AttachVoice` (&40185) |
| :black_square_button:      | :black_square_button:       | `Sound_ControlPacked` (&40186) |
| :black_square_button:      | :black_square_button:       | `Sound_Tuning` (&40187) |
| :black_square_button:      | :black_square_button:       | `Sound_Pitch` (&40188) |
| :black_square_button:      | :black_square_button:       | `Sound_Control` (&40189) |
| :black_square_button:      | :black_square_button:       | `Sound_AttachNamedVoice` (&4018A) |
| :black_square_button:      | :black_square_button:       | `Sound_ReadControlBlock` (&4018B) |
| :black_square_button:      | :black_square_button:       | `Sound_WriteControlBlock` (&4018C) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_Sound` |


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
| :black_square_button:      | :black_square_button:       | `Service_Sound` |
| :black_square_button:      | :black_square_button:       | `Service_SoundControl` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Sound`


