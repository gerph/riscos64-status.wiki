# Module: SoundDMA

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SoundDMA | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SoundDMA](https://ro64status.riscos.online/Module_SoundDMA-01-ebac2bea4985f91e.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

SoundDMA is the Level 0 hardware sound-output driver. It owns and refills the double-buffered sound DMA stream across the supported VIDC/MEMC/IOMD variants (including the VIDC1 A5000 path and VIDC20/IOMD or MEMC configurations). It accepts the legacy 8-bit mu-law multi-channel stream from SoundChannels, then—when configured for 16-bit output—converts it to signed 16-bit stereo, optionally lets an installed linear mixer overwrite or mix the buffer, and performs mono/oversampling processing. At each DMA buffer interrupt it invokes the registered Level 2 SoundScheduler before the Level 1 fill routine. This is the hardware-facing root of the traditional three-level RISC OS sound system.



## Relationships

![Diagram from Module_SoundDMA](https://ro64status.riscos.online/Module_SoundDMA-02-475ff58765493283.png)

![Diagram from Module_SoundDMA](https://ro64status.riscos.online/Module_SoundDMA-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Is hardware specific
* Uses console output
* Uses dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |
| :black_square_button:      | :black_square_button:       | Issues service on start and shutdown |
| :black_square_button:      | :black_square_button:       | Provides/calls Log handler |
| :black_square_button:      | :black_square_button:       | Provides/calls Linear handler |
| :black_square_button:      | :black_square_button:       | Provides/calls scheduler |
| :black_square_button:      | :black_square_button:       | Enumerates provided sample rates |
| :black_square_button:      | :black_square_button:       | Allows selection of sample rates |
| :black_square_button:      | :black_square_button:       | Can disable sound |
| :black_square_button:      | :black_square_button:       | Can route to speaker or jack |



### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Audio` |
| :black_square_button:      | :black_square_button:       | `*Configure SoundSystem` |
| :black_square_button:      | :black_square_button:       | `*SoundGain` |
| :black_square_button:      | :black_square_button:       | `*Speaker` |
| :black_square_button:      | :black_square_button:       | `*Stereo` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Sound_Configure` (&40140) |
| :black_square_button:      | :black_square_button:       | `Sound_Enable` (&40141) |
| :black_square_button:      | :black_square_button:       | `Sound_Stereo` (&40142) |
| :black_square_button:      | :black_square_button:       | `Sound_Speaker` (&40143) |
| :black_square_button:      | :black_square_button:       | `Sound_Mode` (&40144) |
| :black_square_button:      | :black_square_button:       | `Sound_LinearHandler` (&40145) |
| :black_square_button:      | :black_square_button:       | `Sound_SampleRate` (&40146) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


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


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Portable`
* `Sound`


