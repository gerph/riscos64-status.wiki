# Module: SuperSample

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SuperSample | ROM modules | Functional | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Summary

Super is the supersampling image utility module. Its stated purpose is to convert 1-bpp images to 4-bpp by 4x4 reduction, with Sample90 and Sample45 operations/matrices for the supported sampling transforms.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/supersample.html)


## Relationships

![Diagram from Module_SuperSample](https://ro64status.riscos.online/Module_SuperSample-01-ce0a5e45af7a33de.png)

![Diagram from Module_SuperSample](https://ro64status.riscos.online/Module_SuperSample-02-ba44670b423e3d18.png)


## Discovered features


* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Super_Sample90` (&40D80) |
| :white_check_mark:      | :black_square_button:       | `Super_Sample45` (&40D81) |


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


