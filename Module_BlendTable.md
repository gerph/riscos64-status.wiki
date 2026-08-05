# Module: BlendTable


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| BlendTable | ROM modules | - | Built | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_BlendTable](https://ro64status.riscos.online/Module_BlendTable-01-243e2dfa041ad2ba.png)



### Completeness

| Commands | SWIs | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Relationships

_Relationship diagram not yet generated._


## Discovered features


* Has swis
* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*BlendTables` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `BlendTable_GenerateTable` (&56280) |
| :white_check_mark:      | :black_square_button:       | `BlendTable_UnlockTable` (&56281) |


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


* `ColourTrans`
* `InverseTable`
* `MessageTrans`
* `SharedCLibrary`


