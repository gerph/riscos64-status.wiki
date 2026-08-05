# Module: DDEUtils

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DDEUtils | ROM modules | Internals | Internals | Gerph | Private | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DDEUtils](https://ro64status.riscos.online/Module_DDEUtils-01-3aaf5c6da8328a0d.png)



### Completeness

| Functionality | Commands | SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |  81.82% |   0.00% |   0.00% |  47.37% |


## Summary

DDEUtils is the desktop development-environment utility module. Its source is organised around variable, vector, callback and Throwback support, making common development/debugger protocols available to clients.



## Relationships

![Diagram from Module_DDEUtils](https://ro64status.riscos.online/Module_DDEUtils-02-05348669ba8f2c68.png)

![Diagram from Module_DDEUtils](https://ro64status.riscos.online/Module_DDEUtils-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Code variables |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Prefix` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DDEUtils_Prefix` (&42580) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_SetCLSize` (&42581) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_SetCL` (&42582) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_GetCLSize` (&42583) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_GetCl` (&42584) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_ThrowbackRegister` (&42585) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_ThrowbackUnRegister` (&42586) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_ThrowbackStart` (&42587) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_ThrowbackSend` (&42588) |
| :white_check_mark:      | :white_check_mark:       | `DDEUtils_ThrowbackEnd` (&42589) |
| :black_square_button:      | :black_square_button:       | `DDEUtils_ReadPrefix` (&4258A) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_WimpCloseDown` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `FSCV` |
| :black_square_button:      | :black_square_button:       | `FileV` |
| :black_square_button:      | :black_square_button:       | `FindV` |
| :black_square_button:      | :black_square_button:       | `GBPBV` |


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


* `DDEUtils`
* `MessageTrans`
* `Wimp`


