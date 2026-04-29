# Module: BootCommands

## Development status

![Diagram from Module_BootCommands](https://ro64status.riscos.online/Module_BootCommands-01-3f2274ac3b6956ab.png)



### Completeness

| Functionality | Commands | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |



## Discovered features


* Has application environment
* Has argument parsing
* Has directory access
* Has file access
* Is c
* Sets variables
* Uses econet
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Resourcefs files |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*AddApp` |
| :white_check_mark:      | :black_square_button:       | `*AppSize` |
| :white_check_mark:      | :black_square_button:       | `*Do` |
| :white_check_mark:      | :black_square_button:       | `*FreePool` |
| :white_check_mark:      | :black_square_button:       | `*IfThere` |
| :white_check_mark:      | :black_square_button:       | `*LoadCMOS` |
| :white_check_mark:      | :black_square_button:       | `*Repeat` |
| :white_check_mark:      | :black_square_button:       | `*SafeLogon` |
| :white_check_mark:      | :black_square_button:       | `*X` |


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


* `Econet`
* `MessageTrans`
* `NetFS`
* `ResourceFS`
* `SharedCLibrary`
* `Territory`
* `Wimp`


