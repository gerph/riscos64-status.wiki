# Module: OSSWIs


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| OSSWIs | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_OSSWIs](https://ro64status.riscos.online/Module_OSSWIs-01-8e117a583df65d9c.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  68.57% |  55.56% |  65.91% |


## Relationships

![Diagram from Module_OSSWIs](https://ro64status.riscos.online/Module_OSSWIs-02-4cc6b8b077e4777f.png)

![Diagram from Module_OSSWIs](https://ro64status.riscos.online/Module_OSSWIs-03-ba44670b423e3d18.png)


## Discovered features


* Has kernel collusion
* Uses console output
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Confirm` handles keyboard |
| :black_square_button:      | :black_square_button:       | `OS_Confirm` handles mouse |
| :black_square_button:      | :black_square_button:       | `OS_Confirm` uses pointer |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles cardinals |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles integers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles cardinal pointers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles integer pointers |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles strings insensitively |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` handles strings insensitively (using locale) |
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort` handles strings sensitively |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` handles arbitrary comparison functions |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort` constructs object array and sorts|
| :white_check_mark:      | :white_check_mark:       | `OS_HeapSort32` constructs object array |
| :black_square_button:      | :black_square_button:       | `OS_HeapSort32` sorts object array |
| :white_check_mark:      | :white_check_mark:       | `OS_PrettyPrint` wraps text |
| :white_check_mark:      | :white_check_mark:       | `OS_PrettyPrint` handles hard space |
| :white_check_mark:      | :white_check_mark:       | `OS_PrettyPrint` uses current window width |
| :white_check_mark:      | :white_check_mark:       | `OS_PrettyPrint` handles parameter string |
| :white_check_mark:      | :white_check_mark:       | `OS_PrettyPrint` handles user dictionaries |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` uses MOS dictionary |
| :black_square_button:      | :black_square_button:       | `OS_PrettyPrint` can read MOS dictionary |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` handles named switches |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` A flag (always supplied) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` K flag (keyword must be given) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` E flag (evaluate expression) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` S flag (boolean switch) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` G flag (GSTrans) |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` handles quoted strings |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs` handles `%<number>` |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs` handles `%*<number>` |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs` appended unused arguments |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs` handles quoted strings |
| :white_check_mark:      | :white_check_mark:       | `OS_CRC` calculates correct checksums compared to Classic |
| :black_square_button:      | :black_square_button:       | `OS_CRC` handles positive increments other than 1 |
| :black_square_button:      | :black_square_button:       | `OS_CRC` handles negative increments |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `OS_Confirm` |
| :white_check_mark:      | :white_check_mark:       | `OS_CRC` |
| :arrow_forward:      | :arrow_forward:       | `OS_HeapSort` |
| :arrow_forward:      | :arrow_forward:       | `OS_HeapSort32` |
| :arrow_forward:      | :arrow_forward:       | `OS_PrettyPrint` |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadArgs` |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs` |
| :white_check_mark:      | :white_check_mark:       | `OS_SubstituteArgs32` |
| :white_check_mark:      | :white_check_mark:       | `OS_ReadRAMFSLimits` |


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
* `Wimp`


