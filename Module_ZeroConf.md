# Module: ZeroConf

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ZeroConf | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ZeroConf](https://ro64status.riscos.online/Module_ZeroConf-01-b0809e26b4c76954.png)



### Completeness

| Functionality | SWIs | Services | Vectors | Events | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ZeroConf configures IPv4 link-local addressing and associated zero-configuration state for an interface. It monitors driver/protocol/Internet state, provides control/status/statistics SWIs, and uses Internet events plus deferred callbacks while probing/defending addresses.



## Relationships

![Diagram from Module_ZeroConf](https://ro64status.riscos.online/Module_ZeroConf-02-99c362b9bcbae896.png)

![Diagram from Module_ZeroConf](https://ro64status.riscos.online/Module_ZeroConf-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
* Uses internet
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Dci4 statistics |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ZeroConf_Control` (&56A00) |
| :white_check_mark:      | :black_square_button:       | `ZeroConf_Status` (&56A01) |
| :white_check_mark:      | :black_square_button:       | `ZeroConf_DCI4Statistics` (&56A02) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_StatisticEnumerate` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `EventV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_Internet` |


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
* `SharedCLibrary`
* `Socket`
* `SysLog`


