# Module: Internet

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Internet | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Internet](https://ro64status.riscos.online/Module_Internet-01-98a1f33b57e0a221.png)



### Completeness

| Commands | SWIs | Services | Vectors | Uses Services | Uses Events | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

Internet is the RISC OS TCP/IP stack and Berkeley-socket API module. It supplies Socket_* calls for TCP/UDP/IP sockets, select/ioctl and vector I/O; it attaches to DCI-4 network drivers and can invoke packet filters/InetServices.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/internet.html)


## Relationships

![Diagram from Module_Internet](https://ro64status.riscos.online/Module_Internet-02-c88976e7a76aa8c9.png)

![Diagram from Module_Internet](https://ro64status.riscos.online/Module_Internet-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses econet
* Uses logging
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
| :white_check_mark:      | :black_square_button:       | `*InetGateway` |
| :white_check_mark:      | :black_square_button:       | `*InetInfo` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Socket_Creat` (&41200) |
| :white_check_mark:      | :black_square_button:       | `Socket_Bind` (&41201) |
| :white_check_mark:      | :black_square_button:       | `Socket_Listen` (&41202) |
| :white_check_mark:      | :black_square_button:       | `Socket_Accept` (&41203) |
| :white_check_mark:      | :black_square_button:       | `Socket_Connect` (&41204) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recv` (&41205) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvfrom` (&41206) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvmsg` (&41207) |
| :white_check_mark:      | :black_square_button:       | `Socket_Send` (&41208) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendto` (&41209) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendmsg` (&4120A) |
| :white_check_mark:      | :black_square_button:       | `Socket_Shutdown` (&4120B) |
| :white_check_mark:      | :black_square_button:       | `Socket_Setsockopt` (&4120C) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockopt` (&4120D) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getpeername` (&4120E) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockname` (&4120F) |
| :white_check_mark:      | :black_square_button:       | `Socket_Close` (&41210) |
| :white_check_mark:      | :black_square_button:       | `Socket_Select` (&41211) |
| :white_check_mark:      | :black_square_button:       | `Socket_Ioctl` (&41212) |
| :white_check_mark:      | :black_square_button:       | `Socket_Read` (&41213) |
| :white_check_mark:      | :black_square_button:       | `Socket_Write` (&41214) |
| :white_check_mark:      | :black_square_button:       | `Socket_Stat` (&41215) |
| :white_check_mark:      | :black_square_button:       | `Socket_Readv` (&41216) |
| :white_check_mark:      | :black_square_button:       | `Socket_Writev` (&41217) |
| :white_check_mark:      | :black_square_button:       | `Socket_Gettsize` (&41218) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendtosm` (&41219) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sysctl` (&4121A) |
| :white_check_mark:      | :black_square_button:       | `Socket_Accept_1` (&4121B) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvfrom_1` (&4121C) |
| :white_check_mark:      | :black_square_button:       | `Socket_Recvmsg_1` (&4121D) |
| :white_check_mark:      | :black_square_button:       | `Socket_Sendmsg_1` (&4121E) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getpeername_1` (&4121F) |
| :white_check_mark:      | :black_square_button:       | `Socket_Getsockname_1` (&41220) |
| :white_check_mark:      | :black_square_button:       | `Socket_InternalLookup` (&41221) |
| :white_check_mark:      | :black_square_button:       | `Socket_Version` (&41222) |
| :white_check_mark:      | :black_square_button:       | `Socket_Filter` (&41223) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIDriverStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_InetServices` |
| :white_check_mark:      | :black_square_button:       | `Service_MbufManagerStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |
| :white_check_mark:      | :black_square_button:       | `Service_PreReset` |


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
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_EnumerateNetworkDrivers` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |


### Vectors


*None*


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `Event_Internet` |


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |


### Modules


* `Econet`
* `InetServices`
* `Mbuf`
* `MessageTrans`
* `Resolver`
* `SharedCLibrary`
* `SysLog`
* `TaskWindow`


