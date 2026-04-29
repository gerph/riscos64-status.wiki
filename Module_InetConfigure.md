# Module: InetConfigure

## Development status

![Diagram from Module_InetConfigure](https://ro64status.riscos.online/Module_InetConfigure-01-289df574dc3b79d3.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |



## Discovered features


* Has nvram state
* Has services
* Has services fast
* Is c
* Uses internet

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Internet configuration |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Configure InternetIP` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |


### Vectors


*None*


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


* `DHCP`
* `DHCPClient`
* `MessageTrans`
* `RouterDiscovery`
* `SharedCLibrary`
* `Socket`
* `ZeroConf`


