# Module: ShareFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ShareFS | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ShareFS](https://ro64status.riscos.online/Module_ShareFS-01-e086ebb262ff4a77.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Events | Uses Services | Uses Vectors | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ShareFS exports selected local filesystem shares over the Freeway remote-filesystem transport and receives remote filesystem messages to create/manage accessible shares.



## Relationships

![Diagram from Module_ShareFS](https://ro64status.riscos.online/Module_ShareFS-02-da528ff048d1a3bc.png)

![Diagram from Module_ShareFS](https://ro64status.riscos.online/Module_ShareFS-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has directory access
* Has file access
* Has nvram state
* Has services
* Has services fast
* Has swis
* Is c
* Is desktop application
* Sets variables
* Uses internet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop filer icon |
| :white_check_mark:      | :black_square_button:       | Filesystem |
| :white_check_mark:      | :black_square_button:       | Freeway resources |
| :white_check_mark:      | :black_square_button:       | Internet service |
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Configure ShareBoot` |
| :white_check_mark:      | :black_square_button:       | `*Desktop_ShareFSFiler` |
| :white_check_mark:      | :black_square_button:       | `*Dismount` |
| :white_check_mark:      | :black_square_button:       | `*Free` |
| :white_check_mark:      | :black_square_button:       | `*Share` |
| :white_check_mark:      | :black_square_button:       | `*ShareFS` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSCache` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSCacheType` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSIcon` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSLogoff` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSLogon` |
| :white_check_mark:      | :black_square_button:       | `*ShareFSWindow` |
| :white_check_mark:      | :black_square_button:       | `*Shares` |
| :white_check_mark:      | :black_square_button:       | `*UnShare` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ShareFS_CreateShare` (&47AC0) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_StopShare` (&47AC1) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_EnumerateShares` (&47AC2) |
| :white_check_mark:      | :black_square_button:       | `ShareFS_IdentifyShare` (&47AC3) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_DCIProtocolStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_DiscDismounted` |
| :white_check_mark:      | :black_square_button:       | `Service_FSRedeclare` |
| :white_check_mark:      | :black_square_button:       | `Service_FilerDying` |
| :white_check_mark:      | :black_square_button:       | `Service_FreewayStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_FreewayTerminating` |
| :white_check_mark:      | :black_square_button:       | `Service_InternetStatus` |
| :white_check_mark:      | :black_square_button:       | `Service_PostInit` |
| :white_check_mark:      | :black_square_button:       | `Service_ShutDownComplete` |
| :white_check_mark:      | :black_square_button:       | `Service_StartFiler` |
| :white_check_mark:      | :black_square_button:       | `Service_StartedFiler` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `EventV` |
| :white_check_mark:      | :black_square_button:       | `UpCallV` |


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
| :white_check_mark:      | :black_square_button:       | `Service_RemoteFSExport` |
| :white_check_mark:      | :black_square_button:       | `Service_RemoteFSVolume` |
| :white_check_mark:      | :black_square_button:       | `Service_ShareDStarting` |
| :white_check_mark:      | :black_square_button:       | `Service_ShareDTerminating` |
| :white_check_mark:      | :black_square_button:       | `Service_Sharing` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `?` |
| :white_check_mark:      | :black_square_button:       | `EconetV` |


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `UpCall_MediaNotKnown` |
| :white_check_mark:      | :black_square_button:       | `UpCall_MediaSearchEnd` |
| :white_check_mark:      | :black_square_button:       | `UpCall_ModifyingFile` |


### Modules


* `Free`
* `Freeway`
* `Hourglass`
* `MessageTrans`
* `ResourceFS`
* `SharedCLibrary`
* `Socket`
* `Wimp`


