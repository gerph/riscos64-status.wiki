# Module: SerialDeviceDriver

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/serparpt.html)

## Discovered features


* Has background processing
* Has nvram state
* Has services
* Has services fast
* Is hardware specific
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |
| :black_square_button:      | :black_square_button:       | Resourcefs files |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSCloseRequest` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSStarting` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarting` |
| :black_square_button:      | :black_square_button:       | `Service_SerialDevice` |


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
| :black_square_button:      | :black_square_button:       | `Service_SerialDevice` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `INSV` |
| :black_square_button:      | :black_square_button:       | `REMV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_RS423Error` |


### UpCalls


*None*


### Modules


* `DeviceFS`
* `MessageTrans`
* `Portable`
* `ResourceFS`


