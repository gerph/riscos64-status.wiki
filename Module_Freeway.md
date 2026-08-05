# Module: Freeway

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Freeway | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Freeway](https://ro64status.riscos.online/Module_Freeway-01-098b4352ceb8d293.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Freeway is the AUN remote-access transport. It registers clients, transports framed request/reply data over available network drivers and reports asynchronous transport events/status.



## Relationships

![Diagram from Module_Freeway](https://ro64status.riscos.online/Module_Freeway-02-ef5f2a404085f252.png)

![Diagram from Module_Freeway](https://ro64status.riscos.online/Module_Freeway-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis
* Is c
* Sets variables
* Uses econet
* Uses internet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Internet service |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*FwShow` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Freeway_Register` (&47A80) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Write` (&47A81) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Read` (&47A82) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Enumerate` (&47A83) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Status` (&47A84) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Serial` (&47A85) |
| :white_check_mark:      | :black_square_button:       | `Freeway_Remote` (&47A86) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `UpCall_Freeway` |


### Modules


* `Econet`
* `MessageTrans`
* `SharedCLibrary`
* `Socket`


