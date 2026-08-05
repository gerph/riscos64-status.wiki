# Module: LibraryHelp


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| LibraryHelp | ROM modules | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |
| LibraryHelp | Boot utilities | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_LibraryHelp](https://ro64status.riscos.online/Module_LibraryHelp-01-605f89ea80a79998.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Relationships

![Diagram from Module_LibraryHelp](https://ro64status.riscos.online/Module_LibraryHelp-02-7e225925675ad301.png)

![Diagram from Module_LibraryHelp](https://ro64status.riscos.online/Module_LibraryHelp-03-ba44670b423e3d18.png)


## Discovered features


* Has directory access
* Has services
* Has services fast
* Is c
* Uses console output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Help extension |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_HelpQuery` |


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
* `PathUtils`
* `SharedCLibrary`
* `TaskWindow`
* `Territory`


