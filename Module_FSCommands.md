# Module: FSCommands

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| FSCommands | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_FSCommands](https://ro64status.riscos.online/Module_FSCommands-01-5ba1a06707cded34.png)



### Completeness

| Commands | TOTAL |
| --- | --- |
|  95.24% |  95.24% |


## Summary

FSCommands supplies the kernel-level *command implementations that operate through FileSwitch/filing systems (catalogue, directory, copy/rename-style filesystem commands).



## Relationships

![Diagram from Module_FSCommands](https://ro64status.riscos.online/Module_FSCommands-02-295295b15597bc16.png)

![Diagram from Module_FSCommands](https://ro64status.riscos.online/Module_FSCommands-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has file access
* Has kernel collusion
* Has nvram state
* Uses console input
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Append` |
| :white_check_mark:      | :white_check_mark:       | `*Build` |
| :white_check_mark:      | :white_check_mark:       | `*Close` |
| :white_check_mark:      | :white_check_mark:       | `*Create` |
| :white_check_mark:      | :white_check_mark:       | `*Delete` |
| :white_check_mark:      | :white_check_mark:       | `*Dump` |
| :white_check_mark:      | :white_check_mark:       | `*Exec` |
| :white_check_mark:      | :white_check_mark:       | `*List` |
| :white_check_mark:      | :white_check_mark:       | `*Load` |
| :black_square_button:      | :black_square_button:       | `*Opt` |
| :white_check_mark:      | :white_check_mark:       | `*Print` |
| :white_check_mark:      | :white_check_mark:       | `*Remove` |
| :white_check_mark:      | :white_check_mark:       | `*Save` |
| :white_check_mark:      | :white_check_mark:       | `*Spool` |
| :white_check_mark:      | :white_check_mark:       | `*SpoolOn` |
| :white_check_mark:      | :white_check_mark:       | `*Type` |
| :black_square_button:      | :black_square_button:       | `*Help OpenFiles` |

Additional commands, which were in FileSwitch:

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*Cat` |
| :white_check_mark:      | :white_check_mark:       | `*LCat` |
| :white_check_mark:      | :white_check_mark:       | `*Ex` |
| :white_check_mark:      | :white_check_mark:       | `*LEx` |
| :white_check_mark:      | :white_check_mark:       | `*Info` |
| :white_check_mark:      | :white_check_mark:       | `*FileInfo` |
| :white_check_mark:      | :white_check_mark:       | `*Dir` |
| :white_check_mark:      | :white_check_mark:       | `*Back` |
| :white_check_mark:      | :white_check_mark:       | `*Up` |
| :white_check_mark:      | :white_check_mark:       | `*CDir` |
| :white_check_mark:      | :white_check_mark:       | `*URD` |
| :white_check_mark:      | :white_check_mark:       | `*Lib` |
| :white_check_mark:      | :white_check_mark:       | `*SetType` |
| :white_check_mark:      | :white_check_mark:       | `*Run` |
| :white_check_mark:      | :white_check_mark:       | `*Rename` |
| :white_check_mark:      | :white_check_mark:       | `*NoDir` |
| :white_check_mark:      | :white_check_mark:       | `*NoURD` |
| :white_check_mark:      | :white_check_mark:       | `*NoLib` |
| :white_check_mark:      | :white_check_mark:       | `*Access` |
| :white_check_mark:      | :white_check_mark:       | `*Stamp` |
| :white_check_mark:      | :white_check_mark:       | `*Copy` |
| :white_check_mark:      | :white_check_mark:       | `*Count` |
| :white_check_mark:      | :white_check_mark:       | `*Wipe` |
| :white_check_mark:      | :white_check_mark:       | `*EnumDir` |
| :white_check_mark:      | :white_check_mark:       | `*Free` |


### SWIs


*None*


### Services


*None*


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


