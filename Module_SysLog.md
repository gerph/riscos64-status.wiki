# Module: SysLog

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SysLog | ROM modules | - |  | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_SysLog](https://ro64status.riscos.online/Module_SysLog-01-d0fd244b3f324c43.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Events | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

SysLog supplies system logging facilities, including configuration, host-name lookup, ticker/callback scheduling and a server. It follows Internet interface-status changes so logging transport state is correctly updated during network bring-up/shutdown.



## Relationships

![Diagram from Module_SysLog](https://ro64status.riscos.online/Module_SysLog-02-6e3420c114c8f06f.png)

![Diagram from Module_SysLog](https://ro64status.riscos.online/Module_SysLog-03-ba44670b423e3d18.png)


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

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Internet service |
| :white_check_mark:      | :black_square_button:       | License info |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*SysLog` |
| :white_check_mark:      | :black_square_button:       | `*SysLog_Flush` |
| :white_check_mark:      | :black_square_button:       | `*SysLog_PollPeriod` |
| :white_check_mark:      | :black_square_button:       | `*SysLog_Status` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `SysLog_LogMessage` (&4C880) |
| :white_check_mark:      | :black_square_button:       | `SysLog_GetLogLevel` (&4C881) |
| :white_check_mark:      | :black_square_button:       | `SysLog_FlushLog` (&4C882) |
| :white_check_mark:      | :black_square_button:       | `SysLog_SetLogLevel` (&4C883) |
| :white_check_mark:      | :black_square_button:       | `SysLog_LogUnstamped` (&4C884) |
| :white_check_mark:      | :black_square_button:       | `SysLog_Indent` (&4C885) |
| :white_check_mark:      | :black_square_button:       | `SysLog_UnIndent` (&4C886) |
| :white_check_mark:      | :black_square_button:       | `SysLog_NoIndent` (&4C887) |
| :white_check_mark:      | :black_square_button:       | `SysLog_OpenSessionLog` (&4C888) |
| :white_check_mark:      | :black_square_button:       | `SysLog_CloseSessionLog` (&4C889) |
| :white_check_mark:      | :black_square_button:       | `SysLog_LogData` (&4C88A) |
| :white_check_mark:      | :black_square_button:       | `SysLog_LogFormatted` (&4C88B) |
| :white_check_mark:      | :black_square_button:       | `SysLog_ReadErrorMessage` (&4C88C) |
| :white_check_mark:      | :black_square_button:       | `SysLog_LogComplete` (&4C88D) |
| :white_check_mark:      | :black_square_button:       | `SysLog_IRQMode` (&4C88E) |
| :white_check_mark:      | :black_square_button:       | `SysLog_LogCharacter` (&4C88F) |
| :white_check_mark:      | :black_square_button:       | `SysLog_Control` (&4C890) |
| :white_check_mark:      | :black_square_button:       | `SysLog_Enumerate` (&4C891) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetVars` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDown` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownDismounting` |
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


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
| :white_check_mark:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `InetServices`
* `MessageTrans`
* `Resolver`
* `SharedCLibrary`
* `Socket`


