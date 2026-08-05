# Module: NetI

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| NetI | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_NetI](https://ro64status.riscos.online/Module_NetI-01-e122c354c9aa7430.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Uses Services | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

cmhg header file for NetI module



## Relationships

![Diagram from Module_NetI](https://ro64status.riscos.online/Module_NetI-02-f07dcb470da73854.png)

![Diagram from Module_NetI](https://ro64status.riscos.online/Module_NetI-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Is hardware specific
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
| :white_check_mark:      | :black_square_button:       | `*AddMap` |
| :white_check_mark:      | :black_square_button:       | `*Configure NetIAutoMap` |
| :white_check_mark:      | :black_square_button:       | `*DelMap` |
| :white_check_mark:      | :black_square_button:       | `*NetMap` |
| :white_check_mark:      | :black_square_button:       | `*NetProbe` |
| :white_check_mark:      | :black_square_button:       | `*NetStat` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Econet_CreateReceive` (&40000) |
| :white_check_mark:      | :black_square_button:       | `Econet_ExamineReceive` (&40001) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadReceive` (&40002) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonReceive` (&40003) |
| :white_check_mark:      | :black_square_button:       | `Econet_WaitForReception` (&40004) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateReceive` (&40005) |
| :white_check_mark:      | :black_square_button:       | `Econet_StartTransmit` (&40006) |
| :white_check_mark:      | :black_square_button:       | `Econet_PollTransmit` (&40007) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonTransmit` (&40008) |
| :white_check_mark:      | :black_square_button:       | `Econet_DoTransmit` (&40009) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadLocalStationAndNet` (&4000A) |
| :white_check_mark:      | :black_square_button:       | `Econet_ConvertStatusToString` (&4000B) |
| :white_check_mark:      | :black_square_button:       | `Econet_ConvertStatusToError` (&4000C) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadProtection` (&4000D) |
| :white_check_mark:      | :black_square_button:       | `Econet_SetProtection` (&4000E) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadStationNumber` (&4000F) |
| :white_check_mark:      | :black_square_button:       | `Econet_PrintBanner` (&40010) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadTransportType` (&40011) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReleasePort` (&40012) |
| :white_check_mark:      | :black_square_button:       | `Econet_AllocatePort` (&40013) |
| :white_check_mark:      | :black_square_button:       | `Econet_DeAllocatePort` (&40014) |
| :white_check_mark:      | :black_square_button:       | `Econet_ClaimPort` (&40015) |
| :white_check_mark:      | :black_square_button:       | `Econet_StartImmediate` (&40016) |
| :white_check_mark:      | :black_square_button:       | `Econet_DoImmediate` (&40017) |
| :white_check_mark:      | :black_square_button:       | `Econet_AbandonAndReadReceive` (&40018) |
| :white_check_mark:      | :black_square_button:       | `Econet_Version` (&40019) |
| :white_check_mark:      | :black_square_button:       | `Econet_NetworkState` (&4001A) |
| :white_check_mark:      | :black_square_button:       | `Econet_PacketSize` (&4001B) |
| :white_check_mark:      | :black_square_button:       | `Econet_ReadTransportName` (&4001C) |
| :white_check_mark:      | :black_square_button:       | `Econet_InetRxDirect` (&4001D) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateMap` (&4001E) |
| :white_check_mark:      | :black_square_button:       | `Econet_EnumerateTransmit` (&4001F) |
| :white_check_mark:      | :black_square_button:       | `Econet_HardwareAddresses` (&40020) |
| :white_check_mark:      | :black_square_button:       | `Econet_NetworkParameters` (&40021) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_EconetDying` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |
| :white_check_mark:      | :black_square_button:       | `Service_Reset` |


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
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `Socket`


