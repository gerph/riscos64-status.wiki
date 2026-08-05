# Module: ParallelDeviceDriver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ParallelDeviceDriver | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ParallelDeviceDriver](https://ro64status.riscos.online/Module_ParallelDeviceDriver-01-abeaf0bfd08a7a07.png)



### Completeness

| Functionality | SWIs | Services | Vectors | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

ParallelDeviceDriver implements the parallel-printer/device port across IOC, IOMD/IOEB and FastCent variants. It uses DeviceFS streams and BufferManager buffering to provide interrupt-driven parallel output.



## Relationships

![Diagram from Module_ParallelDeviceDriver](https://ro64status.riscos.online/Module_ParallelDeviceDriver-02-ed1802034f7f1db3.png)

![Diagram from Module_ParallelDeviceDriver](https://ro64status.riscos.online/Module_ParallelDeviceDriver-03-ba44670b423e3d18.png)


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


