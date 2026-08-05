# Module: ResourceFS

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ResourceFS | ROM modules | Internals | Internals | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ResourceFS](https://ro64status.riscos.online/Module_ResourceFS-01-467a78f350ac99ec.png)



### Completeness

| Functionality | Commands | SWIs | Services | Uses Services | Uses UpCalls | TOTAL |
| --- | --- | --- | --- | --- | --- | --- |
|  15.38% |   0.00% |  50.00% |   0.00% |  50.00% |   0.00% |  20.45% |


## Summary

ResourceFS is the ROM/RMA resource filing system. Modules register embedded, named resource files (messages, sprites, templates, etc.); ResourceFS links them into Resources: and notifies consumers after the combined resource namespace changes.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/resourcefs.html)


## Relationships

![Diagram from Module_ResourceFS](https://ro64status.riscos.online/Module_ResourceFS-02-a3dd683d6263a71a.png)

![Diagram from Module_ResourceFS](https://ro64status.riscos.online/Module_ResourceFS-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Filesystem |
| :white_check_mark:      | :black_square_button:       | Can register file lists |
| :white_check_mark:      | :black_square_button:       | Can deregister file lists |
| :white_check_mark:      | :black_square_button:       | Can list files |
| :white_check_mark:      | :black_square_button:       | Can export files |
| :black_square_button:      | :black_square_button:       | FS: Can enumerate registered files |
| :black_square_button:      | :black_square_button:       | FS: Can generate implicit directories |
| :black_square_button:      | :black_square_button:       | FS: Can open files |
| :black_square_button:      | :black_square_button:       | FS: Can close files |
| :black_square_button:      | :black_square_button:       | FS: Can load files |
| :black_square_button:      | :black_square_button:       | FS: Can read bytes from open files |
| :black_square_button:      | :black_square_button:       | FS: Can read blocks from open files |
| :black_square_button:      | :black_square_button:       | FS: Can directory entry |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ResourceFS` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ResourceFS_RegisterFiles` (&41B40) |
| :white_check_mark:      | :black_square_button:       | `ResourceFS_DeregisterFiles` (&41B41) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FSRedeclare` |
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
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSDying` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :white_check_mark:      | :black_square_button:       | `Service_ResourceFSStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCall_ModifyingFile` |


### Modules


* `MessageTrans`
* `Territory`


