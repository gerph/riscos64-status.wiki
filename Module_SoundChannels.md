# Module: SoundChannels

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SoundChannels | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SoundChannels](https://ro64status.riscos.online/Module_SoundChannels-01-9f29e4a3b4c0d76a.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

SoundChannels is the Level 1 legacy sound synthesiser and mixer. It exposes the SOUND-style control SWIs, manages channel control blocks and attached voice generators, and is called by SoundDMA to fill each 8-bit mu-law buffer. It converts foreground Sound_Control requests into channel gate/update state, provides volume and pitch control, and publishes a Service_SoundControl interception point so another module can suppress or alter a requested note.



## Relationships

![Diagram from Module_SoundChannels](https://ro64status.riscos.online/Module_SoundChannels-02-0aeef1864acd8d25.png)

![Diagram from Module_SoundChannels](https://ro64status.riscos.online/Module_SoundChannels-03-ba44670b423e3d18.png)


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
| :black_square_button:      | :black_square_button:       | Supports registration of multiple voices |
| :black_square_button:      | :black_square_button:       | Supports mapping of voices to channels |
| :black_square_button:      | :black_square_button:       | Issues service when `Sound_Control` issued |
| :black_square_button:      | :black_square_button:       | Can enumerate installed voices |
| :black_square_button:      | :black_square_button:       | Can enumerate channel mappings |
| :black_square_button:      | :black_square_button:       | Registers with SoundDMA / SharedSound |
| :black_square_button:      | :black_square_button:       | Calls mapped channel voices on fill |
| :black_square_button:      | :black_square_button:       | Performs transformation of Log handler to Linear PCM |
| :black_square_button:      | :black_square_button:       | Provides lookup table for log/linear translation |
| :black_square_button:      | :black_square_button:       | Re-registers on SoundDMA start |
| :black_square_button:      | :black_square_button:       | Issues service on start and shutdown |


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


