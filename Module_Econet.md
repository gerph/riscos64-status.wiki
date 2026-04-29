# Module: Econet

## Development status

![Diagram from Module_Econet](https://ro64status.riscos.online/Module_Econet-01-6e544b5c1459c8dd.png)



### Completeness

| Commands | SWIs | Vectors | Events | Uses Services | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/medeco.html)

## Discovered features


* Has background processing
* Has nvram state
* Has services
* Has swis
* Is hardware specific
* Uses console output
* Uses econet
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
| :black_square_button:      | :black_square_button:       | `*Station` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Econet_CreateReceive` (&40000) |
| :black_square_button:      | :black_square_button:       | `Econet_ExamineReceive` (&40001) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadReceive` (&40002) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonReceive` (&40003) |
| :black_square_button:      | :black_square_button:       | `Econet_WaitForReception` (&40004) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateReceive` (&40005) |
| :black_square_button:      | :black_square_button:       | `Econet_StartTransmit` (&40006) |
| :black_square_button:      | :black_square_button:       | `Econet_PollTransmit` (&40007) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonTransmit` (&40008) |
| :black_square_button:      | :black_square_button:       | `Econet_DoTransmit` (&40009) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadLocalStationAndNet` (&4000A) |
| :black_square_button:      | :black_square_button:       | `Econet_ConvertStatusToString` (&4000B) |
| :black_square_button:      | :black_square_button:       | `Econet_ConvertStatusToError` (&4000C) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadProtection` (&4000D) |
| :black_square_button:      | :black_square_button:       | `Econet_SetProtection` (&4000E) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadStationNumber` (&4000F) |
| :black_square_button:      | :black_square_button:       | `Econet_PrintBanner` (&40010) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadTransportType` (&40011) |
| :black_square_button:      | :black_square_button:       | `Econet_ReleasePort` (&40012) |
| :black_square_button:      | :black_square_button:       | `Econet_AllocatePort` (&40013) |
| :black_square_button:      | :black_square_button:       | `Econet_DeAllocatePort` (&40014) |
| :black_square_button:      | :black_square_button:       | `Econet_ClaimPort` (&40015) |
| :black_square_button:      | :black_square_button:       | `Econet_StartImmediate` (&40016) |
| :black_square_button:      | :black_square_button:       | `Econet_DoImmediate` (&40017) |
| :black_square_button:      | :black_square_button:       | `Econet_AbandonAndReadReceive` (&40018) |
| :black_square_button:      | :black_square_button:       | `Econet_Version` (&40019) |
| :black_square_button:      | :black_square_button:       | `Econet_NetworkState` (&4001A) |
| :black_square_button:      | :black_square_button:       | `Econet_PacketSize` (&4001B) |
| :black_square_button:      | :black_square_button:       | `Econet_ReadTransportName` (&4001C) |
| :black_square_button:      | :black_square_button:       | `Econet_InetRxDirect` (&4001D) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateMap` (&4001E) |
| :black_square_button:      | :black_square_button:       | `Econet_EnumerateTransmit` (&4001F) |
| :black_square_button:      | :black_square_button:       | `Econet_HardwareAddresses` (&40020) |
| :black_square_button:      | :black_square_button:       | `Econet_NetworkParameters` (&40021) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `IrqV` |
| :black_square_button:      | :black_square_button:       | `TickerV` |
| :black_square_button:      | :black_square_button:       | `UKSWIV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Econet_OSProc` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ClaimFIQ` |
| :black_square_button:      | :black_square_button:       | `Service_EconetDying` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_ReAllocatePorts` |
| :black_square_button:      | :black_square_button:       | `Service_ReleaseFIQ` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EconetV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |


### UpCalls


*None*


### Modules


* `Econet`
* `MessageTrans`
* `Podule`
* `Portable`


