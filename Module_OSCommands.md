# Module: OSCommands

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| OSCommands | ROM modules | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-gos) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_OSCommands](https://ro64status.riscos.online/Module_OSCommands-01-3aff57623cef8ca1.png)



### Completeness

| Functionality | Commands | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |  53.57% |   0.00% |  44.12% |


## Summary

OSCommands supplies general built-in star commands that are separated from the Kernel image but use its OS services.



## Relationships

![Diagram from Module_OSCommands](https://ro64status.riscos.online/Module_OSCommands-02-fda6bdaee379b001.png)

![Diagram from Module_OSCommands](https://ro64status.riscos.online/Module_OSCommands-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has kernel collusion
* Has nvram state
* Sets variables
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Help` code commands |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Help Break` |
| :black_square_button:      | :black_square_button:       | `*ChangeDynamicArea` |
| :black_square_button:      | :black_square_button:       | `*Help Commands` |
| :black_square_button:      | :black_square_button:       | `*Configure` |
| :white_check_mark:      | :white_check_mark:       | `*Echo` |
| :white_check_mark:      | :white_check_mark:       | `*Error` |
| :white_check_mark:      | :white_check_mark:       | `*FX` |
| :black_square_button:      | :black_square_button:       | `*Help FileCommands` |
| :black_square_button:      | :black_square_button:       | `*GO` |
| :black_square_button:      | :black_square_button:       | `*GOS` |
| :white_check_mark:      | :white_check_mark:       | `*Help` |
| :white_check_mark:      | :white_check_mark:       | `*IF` |
| :black_square_button:      | :black_square_button:       | `*Ignore` |
| :white_check_mark:      | :white_check_mark:       | `*Key` |
| :black_square_button:      | :black_square_button:       | `*Help PowerOn` |
| :white_check_mark:      | :white_check_mark:       | `*Quit` |
| :black_square_button:      | :black_square_button:       | `*Help Reset` |
| :white_check_mark:      | :white_check_mark:       | `*Set` |
| :white_check_mark:      | :white_check_mark:       | `*SetEval` |
| :white_check_mark:      | :white_check_mark:       | `*SetMacro` |
| :white_check_mark:      | :white_check_mark:       | `*SetEvalMacro` (optionally) |
| :black_square_button:      | :black_square_button:       | `*Shadow` |
| :white_check_mark:      | :white_check_mark:       | `*Show` |
| :black_square_button:      | :black_square_button:       | `*Status` |
| :black_square_button:      | :black_square_button:       | `*Help Syntax` |
| :white_check_mark:      | :white_check_mark:       | `*TV` |
| :white_check_mark:      | :white_check_mark:       | `*Time` |
| :white_check_mark:      | :white_check_mark:       | `*Unset` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `?` |
| :black_square_button:      | :black_square_button:       | `Service_Help` |
| :black_square_button:      | :black_square_button:       | `Service_HelpQuery` |
| :black_square_button:      | :black_square_button:       | `Service_UKConfig` |
| :black_square_button:      | :black_square_button:       | `Service_UKStatus` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


