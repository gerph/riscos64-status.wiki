# Module: RemotePrinterSupport

## Development status

![Diagram from Module_RemotePrinterSupport](https://ro64status.riscos.online/Module_RemotePrinterSupport-01-2f7e60759c8c649c.png)



### Completeness

| SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has background processing
* Has serial access
* Has services
* Has services fast
* Has swis
* Is c
* Sets variables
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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_ReadPollwordLocation` (&47980) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_GetNextEvent` (&47981) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_ReadUniqueAddress` (&47982) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_Enable` (&47983) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_Disable` (&47984) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_EnableUpcalls` (&47985) |
| :white_check_mark:      | :black_square_button:       | `RemotePrinterSupport_DisableUpcalls` (&47986) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_FreewayStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_FreewayTerminating` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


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


*None*


### Modules


* `MessageTrans`
* `PDriver`
* `SharedCLibrary`


