# Module: NetPrint

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| NetPrint | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_NetPrint](https://ro64status.riscos.online/Module_NetPrint-01-aad0b53ad69085da.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|   0.00% |  37.50% | 100.00% |   0.00% |   0.00% |   0.00% |  55.26% |


## Summary

NetPrint supplies a network printer filing-system/device interface over Econet. It claims Econet ports, registers a FileSwitch filesystem endpoint and implements unbuffered printer-byte output to remote printers.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/netprint.html)


## Relationships

![Diagram from Module_NetPrint](https://ro64status.riscos.online/Module_NetPrint-02-7323d3b6c032265b.png)

![Diagram from Module_NetPrint](https://ro64status.riscos.online/Module_NetPrint-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console output
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Econet service |
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Configure PS` |
| :white_check_mark:      | :black_square_button:       | `*ListPS` |
| :white_check_mark:      | :black_square_button:       | `*PS` |
| :white_check_mark:      | :black_square_button:       | `*SetPS` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `NetPrint_ReadPSNumber` (&40200) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_SetPSNumber` (&40201) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_ReadPSName` (&40202) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_SetPSName` (&40203) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_ReadPSTimeouts` (&40204) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_SetPSTimeouts` (&40205) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_BindPSName` (&40206) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_ListServers` (&40207) |
| :white_check_mark:      | :white_check_mark:       | `NetPrint_ConvertStatusToString` (&40208) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_ReAllocatePorts` |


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
| :black_square_button:      | :black_square_button:       | `Service_NetPrintCheckD1` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EconetV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `Econet`
* `Hourglass`
* `MessageTrans`
* `NetPrint`
* `Territory`


