# Module: SerialDeviceDriver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SerialDeviceDriver | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SerialDeviceDriver](https://ro64status.riscos.online/Module_SerialDeviceDriver-01-1a1f0f3c3b7bc4b0.png)



### Completeness

| Functionality | Services | Uses Services | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

SerialDeviceDriver implements the standard serial port using supported 6551 and 710 controller variants. It registers serial streams with DeviceFS and uses BufferManager for interrupt-driven receive/transmit.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/serparpt.html)


## Relationships

![Diagram from Module_SerialDeviceDriver](https://ro64status.riscos.online/Module_SerialDeviceDriver-02-7eebfd7d262e7815.png)

![Diagram from Module_SerialDeviceDriver](https://ro64status.riscos.online/Module_SerialDeviceDriver-03-ba44670b423e3d18.png)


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


