# Module: SerialDeviceSupport

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SerialDeviceSupport | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SerialDeviceSupport](https://ro64status.riscos.online/Module_SerialDeviceSupport-01-bcda234b4ee9e2ee.png)



### Completeness

| Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

SerialDeviceSupport is common support for serial drivers, separating shared serial configuration/device logic from the hardware-specific Serial and DualSerial drivers.



## Relationships

![Diagram from Module_SerialDeviceSupport](https://ro64status.riscos.online/Module_SerialDeviceSupport-02-dbb7e61c90172502.png)

![Diagram from Module_SerialDeviceSupport](https://ro64status.riscos.online/Module_SerialDeviceSupport-03-ba44670b423e3d18.png)


## Discovered features


* Has serial access
* Has services
* Has services fast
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


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_SerialDevice` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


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


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `DeviceFS`
* `MessageTrans`


