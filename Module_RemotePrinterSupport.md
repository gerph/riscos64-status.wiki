# Module: RemotePrinterSupport

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| RemotePrinterSupport | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tests disabled in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_RemotePrinterSupport](https://ro64status.riscos.online/Module_RemotePrinterSupport-01-e591e4979a015d96.png)



### Completeness

| SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

library-initialisation-code: _rps_initialisemodule



## Relationships

_Relationship diagram not yet generated._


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


