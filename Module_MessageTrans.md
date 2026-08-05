# Module: MessageTrans

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| MessageTrans | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-messagetrans) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_MessageTrans](https://ro64status.riscos.online/Module_MessageTrans-01-ef8f8e6aa37e2d4f.png)



### Completeness

| SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- |
|  45.00% |   0.00% |  50.00% |  35.71% |


## Summary

MessageTrans is the system message-catalogue service. It opens message files, looks up tokens with parameter substitution, constructs translated Wimp menus and manages file descriptors/caching for localised application messages.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/messagetrans.html)


## Relationships

![Diagram from Module_MessageTrans](https://ro64status.riscos.online/Module_MessageTrans-02-1b77f2f965e9724c.png)

![Diagram from Module_MessageTrans](https://ro64status.riscos.online/Module_MessageTrans-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `MessageTrans_FileInfo` (&41500) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_OpenFile` (&41501) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_Lookup` (&41502) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_MakeMenus` (&41503) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_CloseFile` (&41504) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_EnumerateTokens` (&41505) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_ErrorLookup` (&41506) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_GSLookup` (&41507) |
| :white_check_mark:      | :black_square_button:       | `MessageTrans_CopyError` (&41508) |
| :black_square_button:      | :black_square_button:       | `MessageTrans_Dictionary` (&41509) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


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
| :white_check_mark:      | :black_square_button:       | `Service_MessageFileClosed` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Squash`


