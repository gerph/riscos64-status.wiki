# Module: AIF

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| AIF | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_AIF](https://ro64status.riscos.online/Module_AIF-01-f8bc66eb33062d8d.png)



### Completeness

| Commands | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

AIF is the executable-image handler for Acorn Image Format programs. It processes AIF files, invokes applications, provides debug/environment/file-I/O support and participates in FileSwitch redeclaration and UKCompression service protocols.



## Relationships

![Diagram from Module_AIF](https://ro64status.riscos.online/Module_AIF-02-4c354a5bfdb03ffb.png)

![Diagram from Module_AIF](https://ro64status.riscos.online/Module_AIF-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has dynamic code
* Has file access
* Has kernel collusion
* Has services
* Has services fast
* Is c
* Uses logging

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*AIF` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_UKCompression` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `SharedCLibrary`
* `SysLog`


