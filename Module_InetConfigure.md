# Module: InetConfigure

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| InetConfigure | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_InetConfigure](https://ro64status.riscos.online/Module_InetConfigure-01-7aa4afec306f34eb.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

InetConfigure is the configuration/UI companion for Internet networking. It watches DCI protocol and driver state and applies or presents interface configuration rather than implementing an IP stack itself.



## Relationships

![Diagram from Module_InetConfigure](https://ro64status.riscos.online/Module_InetConfigure-02-cb783387ce2c11a7.png)

![Diagram from Module_InetConfigure](https://ro64status.riscos.online/Module_InetConfigure-03-ba44670b423e3d18.png)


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


