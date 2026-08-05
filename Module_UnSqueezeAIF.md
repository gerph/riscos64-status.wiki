# Module: UnSqueezeAIF

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| UnSqueezeAIF | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

UnSqueezeAIF is the loader-side decompressor for squashed AIF executables. It expands compressed application images so that RISC OS can execute them, rather than providing a general filesystem compression service.



## Relationships

![Diagram from Module_UnSqueezeAIF](https://ro64status.riscos.online/Module_UnSqueezeAIF-01-cff457159ef82412.png)

![Diagram from Module_UnSqueezeAIF](https://ro64status.riscos.online/Module_UnSqueezeAIF-02-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has dynamic code
* Has services
* Has services fast

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Executable handling |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_UKCompression` |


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


