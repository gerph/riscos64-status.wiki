# Module: Resolver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Owner | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Resolver | ROM modules | - |  |  |  | not built in repo, not tested in repo |
| Resolver | Libraries | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Resolver](https://ro64status.riscos.online/Module_Resolver-01-65a582aa4041c4ce.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis
* Is c
* Sets variables
* Uses dynamic area
* Uses heap dynamic area
* Uses internet
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Dci4 statistics |
| :white_check_mark:      | :black_square_button:       | Internet service |
| :white_check_mark:      | :black_square_button:       | Mdns service |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*ResolverConfig` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Resolver_GetHostByName` (&46000) |
| :white_check_mark:      | :black_square_button:       | `Resolver_GetHost` (&46001) |
| :white_check_mark:      | :black_square_button:       | `Resolver_GetCache` (&46002) |
| :white_check_mark:      | :black_square_button:       | `Resolver_CacheControl` (&46003) |
| :white_check_mark:      | :black_square_button:       | `Resolver_DCI4Statistics` (&46004) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetVars` |
| :white_check_mark:      | :black_square_button:       | `Service_StatisticEnumerate` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_InternetVars` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_Internet` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `UpCall_Sleep` |


### Modules


* `Freeway`
* `InetServices`
* `LanMan`
* `MessageTrans`
* `ResolverMDNS`
* `SharedCLibrary`
* `Socket`
* `SysLog`


