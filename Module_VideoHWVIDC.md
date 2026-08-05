# Module: VideoHWVIDC


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| VideoHWVIDC | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Relationships

![Diagram from Module_VideoHWVIDC](https://ro64status.riscos.online/Module_VideoHWVIDC-01-5ac6146fb08b4a62.png)

![Diagram from Module_VideoHWVIDC](https://ro64status.riscos.online/Module_VideoHWVIDC-02-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is hardware specific
* Uses dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Display driver |
| :black_square_button:      | :black_square_button:       | Hardware driver |
| :black_square_button:      | :black_square_button:       | Video driver |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_MonitorLeadTranslation` |
| :black_square_button:      | :black_square_button:       | `Service_PreReset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `VideoV` |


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


