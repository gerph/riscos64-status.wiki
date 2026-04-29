# Module: SerialDeviceSupport

## Development status

![Diagram from Module_SerialDeviceSupport](https://ro64status.riscos.online/Module_SerialDeviceSupport-01-fd19e775048e9985.png)



### Completeness

| Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |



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


