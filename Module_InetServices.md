# Module: InetServices

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| InetServices | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_InetServices](https://ro64status.riscos.online/Module_InetServices-01-1c7c618127d5db6e.png)



### Completeness

| Commands | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

InetServices is the system network service-name database/utility. It resolves service names to ports and protocols, decodes socket errors and can construct a services menu.



## Relationships

![Diagram from Module_InetServices](https://ro64status.riscos.online/Module_InetServices-02-378c6950eeb04d70.png)

![Diagram from Module_InetServices](https://ro64status.riscos.online/Module_InetServices-03-ba44670b423e3d18.png)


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


