# Module: TransientUtility


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| TransientUtility | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_TransientUtility](https://ro64status.riscos.online/Module_TransientUtility-01-b4c15835cfcbeffb.png)



### Completeness

| Functionality | Commands | Services | Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |  50.00% |  50.00% |  50.00% |  16.67% |


## Relationships

![Diagram from Module_TransientUtility](https://ro64status.riscos.online/Module_TransientUtility-02-55c7fa6cb895f7bf.png)

![Diagram from Module_TransientUtility](https://ro64status.riscos.online/Module_TransientUtility-03-ba44670b423e3d18.png)


## Discovered features


* Has dynamic code
* Has file access
* Has services
* Has services fast
* Is c
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Recognises utility header |
| :black_square_button:      | :black_square_button:       | Rejects unheadered files (64-bit only) |
| :black_square_button:      | :black_square_button:       | Rejects files for incorrect bitness |
| :black_square_button:      | :black_square_button:       | Allocates space to run code |
| :black_square_button:      | :black_square_button:       | Deallocates on code completion |
| :black_square_button:      | :black_square_button:       | Ensures sufficient stack space |



### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*TransientUtility` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_FSRedeclare` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `FSCV` |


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


* `FPEmulator`
* `MessageTrans`
* `SharedCLibrary`
* `SysLog`


