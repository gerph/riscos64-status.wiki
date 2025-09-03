# Module: DHCPClient

## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis
* Is c
* Uses internet
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Dci4 statistics |
| :white_check_mark:      | :black_square_button:       | Internet configuration |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*DHCP` |
| :white_check_mark:      | :black_square_button:       | `*DHCPStatus` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `DHCPClient_Control` (&55E00) |
| :white_check_mark:      | :black_square_button:       | `DHCPClient_State` (&55E01) |
| :white_check_mark:      | :black_square_button:       | `DHCPClient_Enumerate` (&55E02) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_StatisticEnumerate` |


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
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `RouterDiscovery`
* `SharedCLibrary`
* `Socket`
* `SysLog`
* `Territory`


