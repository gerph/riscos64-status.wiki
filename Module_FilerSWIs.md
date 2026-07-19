# Module: FilerSWIs

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FilerSWIs | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FilerSWIs](https://ro64status.riscos.online/Module_FilerSWIs-01-3fcabd6c4bc59875.png)



### Completeness

| SWIs | Services | TOTAL |
| --- | --- | --- |
| 100.00% | 100.00% | 100.00% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/fileraction.html)

## Discovered features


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
| :white_check_mark:      | :white_check_mark:       | `FilerAction_SendSelectedDirectory` (&40F80) |
| :white_check_mark:      | :white_check_mark:       | `FilerAction_SendSelectedFile` (&40F81) |
| :white_check_mark:      | :white_check_mark:       | `FilerAction_SendStartOperation` (&40F82) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_WimpCloseDown` |


### Vectors


*None*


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


* `MessageTrans`
* `Wimp`


