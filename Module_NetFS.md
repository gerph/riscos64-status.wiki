# Module: NetFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| NetFS | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_NetFS](https://ro64status.riscos.online/Module_NetFS-01-bae1c965c50aaf58.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | Events | Uses Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

NetFS is the classic Econet/AUN network filing system. It maps RISC OS file operations onto remote file servers, manages network login/catalogue/cache state and supplies a FileSwitch filing-system entry.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/netfs.html)


## Relationships

![Diagram from Module_NetFS](https://ro64status.riscos.online/Module_NetFS-02-36274732f7df1750.png)

![Diagram from Module_NetFS](https://ro64status.riscos.online/Module_NetFS-03-ba44670b423e3d18.png)


## Discovered features


* Has nvram state
* Has services
* Has services fast
* Has swis
* Uses console input
* Uses console output
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Cli extension |
| :black_square_button:      | :black_square_button:       | Econet service |
| :black_square_button:      | :black_square_button:       | Filesystem |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*AddFS` |
| :black_square_button:      | :black_square_button:       | `*Bye` |
| :black_square_button:      | :black_square_button:       | `*Configure FS` |
| :black_square_button:      | :black_square_button:       | `*Configure Lib` |
| :black_square_button:      | :black_square_button:       | `*FS` |
| :black_square_button:      | :black_square_button:       | `*Free` |
| :black_square_button:      | :black_square_button:       | `*ListFS` |
| :black_square_button:      | :black_square_button:       | `*Logon` |
| :black_square_button:      | :black_square_button:       | `*Mount` |
| :black_square_button:      | :black_square_button:       | `*Net` |
| :black_square_button:      | :black_square_button:       | `*Pass` |
| :black_square_button:      | :black_square_button:       | `*SDisc` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSNumber` (&40040) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSNumber` (&40041) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSName` (&40042) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSName` (&40043) |
| :black_square_button:      | :black_square_button:       | `NetFS_4` (&40044) |
| :black_square_button:      | :black_square_button:       | `NetFS_5` (&40045) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadFSTimeouts` (&40046) |
| :black_square_button:      | :black_square_button:       | `NetFS_SetFSTimeouts` (&40047) |
| :black_square_button:      | :black_square_button:       | `NetFS_DoFSOp` (&40048) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFSList` (&40049) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFS` (&4004A) |
| :black_square_button:      | :black_square_button:       | `NetFS_ConvertDate` (&4004B) |
| :black_square_button:      | :black_square_button:       | `NetFS_DoFSOpToGivenFS` (&4004C) |
| :black_square_button:      | :black_square_button:       | `NetFS_UpdateFSList` (&4004D) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnumerateFSContexts` (&4004E) |
| :black_square_button:      | :black_square_button:       | `NetFS_ReadUserId` (&4004F) |
| :black_square_button:      | :black_square_button:       | `NetFS_GetObjectUID` (&40050) |
| :black_square_button:      | :black_square_button:       | `NetFS_EnableCache` (&40051) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_EconetDying` |
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |
| :black_square_button:      | :black_square_button:       | `Service_UKCommand` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Econet_Rx` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |
| :black_square_button:      | :black_square_button:       | `Service_NetFS` |
| :black_square_button:      | :black_square_button:       | `Service_NetFSDying` |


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
* `MessageTrans`
* `NetFS`
* `Territory`


