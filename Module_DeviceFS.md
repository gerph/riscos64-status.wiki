# Module: DeviceFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DeviceFS | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DeviceFS](https://ro64status.riscos.online/Module_DeviceFS-01-0ef632629fa72288.png)



### Completeness

| Functionality | SWIs | Services | Vectors | Uses Services | Uses Vectors | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

DeviceFS is a pseudo-filesystem and device registry for character and block devices. Drivers register devices/objects with it; it implements FileSwitch-facing stream operations, manages buffers and thresholds, and translates buffer/device activity into device callbacks, upcalls and events.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/devicefs.html)


## Relationships

![Diagram from Module_DeviceFS](https://ro64status.riscos.online/Module_DeviceFS-02-195cd15432dcbcc4.png)

![Diagram from Module_DeviceFS](https://ro64status.riscos.online/Module_DeviceFS-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Buffers |
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DeviceFS_Register` (&42740) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_Deregister` (&42741) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_RegisterObjects` (&42742) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_DeregisterObjects` (&42743) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_CallDevice` (&42744) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_Threshold` (&42745) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_ReceivedCharacter` (&42746) |
| :black_square_button:      | :black_square_button:       | `DeviceFS_TransmitCharacter` (&42747) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DeviceDead` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSCloseRequest` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_DeviceFSStarting` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_DeviceOverRun` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_DeviceRxDataPresent` |
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |
| :black_square_button:      | :black_square_button:       | `UpCall_StreamClosed` |
| :black_square_button:      | :black_square_button:       | `UpCall_StreamCreated` |


### Modules


* `Buffer`
* `MessageTrans`


