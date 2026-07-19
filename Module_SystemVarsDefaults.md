# Module: SystemVarsDefaults

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SystemVarsDefaults | New ROM modules | Functional | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Discovered features


* Has dynamic code
* Has kernel collusion
* Is c
* Sets variables

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$Arch`        to `aarch32` on 32bit RISC OS |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$Arch`        to `aarch64` on 64bit RISC OS |
| :white_check_mark:      | :white_check_mark:       | Sets `CLI$Prmpt`       to `*` |
| :white_check_mark:      | :white_check_mark:       | Sets `File$Path,`      to `@.` |
| :white_check_mark:      | :white_check_mark:       | Sets `Run$Path`        to `,%.` |
| :white_check_mark:      | :white_check_mark:       | Sets `Alias$.`         to `Cat ` |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$DateFormat`  to `%24:%mi:%se %dy-%m3-%ce%yr` |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$ReturnCode`  to `0` |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$RCLimit`     to `256` |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$Time` to return the current time |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$Date` to return the current date |
| :white_check_mark:      | :white_check_mark:       | Sets `Sys$Year` to return the current year |

### Commands


*None*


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


* `MessageTrans`
* `SharedCLibrary`


