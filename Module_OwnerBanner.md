# Module: OwnerBanner

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| OwnerBanner | ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_OwnerBanner](https://ro64status.riscos.online/Module_OwnerBanner-01-393da7afad5139c7.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
| 100.00% | 100.00% | 100.00% |


## Summary

OwnerBanner contributes a configurable ownership/welcome banner during OS and desktop startup. It reads system/mode information and responds to the banner services rather than supplying a public SWI interface.



## Relationships

![Diagram from Module_OwnerBanner](https://ro64status.riscos.online/Module_OwnerBanner-02-9772e20e9ae3004f.png)

![Diagram from Module_OwnerBanner](https://ro64status.riscos.online/Module_OwnerBanner-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Uses console output
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | System banner text on startup |
| :white_check_mark:      | :white_check_mark:       | System banner user name/address text on startup |
| :white_check_mark:      | :white_check_mark:       | System banner graphics on startup |
| :white_check_mark:      | :white_check_mark:       | System banner graphics on start desktop |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Service_DesktopWelcome` |
| :white_check_mark:      | :white_check_mark:       | `Service_OSInitBanner` |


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
* `Wimp`


