# Module: Free

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Free | ROM modules | Investigate | Investigate | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Free](https://ro64status.riscos.online/Module_Free-01-d78fa058c3aa33e8.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   7.14% |   0.00% |   0.00% |   0.00% |   0.00% |   4.35% |


## Summary

Free is the desktop free-space provider registry. Filing-system-specific backends (ADFS, NFS, SCSI and PCCardFS) register with its two public SWIs so the desktop Free application can obtain a consistent free-space view.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/freenew.html)


## Relationships

![Diagram from Module_Free](https://ro64status.riscos.online/Module_Free-02-97239e2f3465bd7f.png)

![Diagram from Module_Free](https://ro64status.riscos.online/Module_Free-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has services
* Has services fast
* Has swis
* Is desktop application
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |
| :black_square_button:      | :black_square_button:       | Start as an application |
| :white_check_mark:      | :black_square_button:       | Can register filesystem |
| :white_check_mark:      | :black_square_button:       | Can deregister filesystem |
| :black_square_button:      | :black_square_button:       | Can show free for filesystem |
| :black_square_button:      | :black_square_button:       | Can show free for path |
| :black_square_button:      | :black_square_button:       | Deregister filesystem closes open windows |
| :arrow_forward:      | :black_square_button:       | Internal support for ADFS |
| :arrow_forward:      | :black_square_button:       | Internal support for RamFS |
| :arrow_forward:      | :black_square_button:       | Internal support for SCSIFS |
| :arrow_forward:      | :black_square_button:       | Internal support for NetFS |
| :arrow_forward:      | :black_square_button:       | Internal support for NFS |
| :arrow_forward:      | :black_square_button:       | Internal support for PCCardFS |
| :black_square_button:      | :black_square_button:       | Traps UpCallV to update windows |


### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_Free` |
| :black_square_button:      | :black_square_button:       | `*ShowFree` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Free_Register` (&444C0) |
| :black_square_button:      | :black_square_button:       | `Free_DeRegister` (&444C1) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_MemoryMoved` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ADFS`
* `MessageTrans`
* `NetFS`
* `NFS`
* `RamFS`
* `SCSIFS`
* `Wimp`


