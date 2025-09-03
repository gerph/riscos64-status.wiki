# Module: SoundDMA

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


