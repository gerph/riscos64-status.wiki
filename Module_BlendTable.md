# Module: BlendTable

## Development status

![Diagram from Module_BlendTable](https://ro64status.riscos.online/Module_BlendTable-01-301418e1414cf158.png)



### Completeness

| Commands | SWIs | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |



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


