# Module: InetServices

## Development status

![Diagram from Module_InetServices](https://ro64status.riscos.online/Module_InetServices-01-ef22dec938dc9a6a.png)



### Completeness

| Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses dynamic area
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Inet_DecodeError` |
| :white_check_mark:      | :black_square_button:       | `*Inet_ServiceByName` |
| :white_check_mark:      | :black_square_button:       | `*Inet_ServiceByPort` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `InetServices_GetServiceByPort` (&55640) |
| :white_check_mark:      | :black_square_button:       | `InetServices_GetServiceByName` (&55641) |
| :white_check_mark:      | :black_square_button:       | `InetServices_DecodeError` (&55642) |
| :white_check_mark:      | :black_square_button:       | `InetServices_GetServicesMenu` (&55643) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_InternetVars` |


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
| :white_check_mark:      | :black_square_button:       | `Service_InetServices` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`


