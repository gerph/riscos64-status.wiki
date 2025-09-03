# Module: ParallelDeviceDriver

## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis
* Is hardware specific
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Parallel_HardwareAddress` (&42EC0) |
| :black_square_button:      | :black_square_button:       | `Parallel_Op` (&42EC1) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DeviceDead` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSStarting` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_DeviceError` |
| :black_square_button:      | :black_square_button:       | `UpCall_MediaNotPresent` |
| :black_square_button:      | :black_square_button:       | `UpCall_MediaSearchEndMessage` |


### Modules


* `Buffer`
* `DeviceFS`
* `MessageTrans`
* `Portable`


