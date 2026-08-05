# Module: IconBorderRound


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| IconBorderRound | ROM modules | - |  | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_IconBorderRound](https://ro64status.riscos.online/Module_IconBorderRound-01-efafa8204d7b5ce9.png)



### Completeness

| Functionality | Commands | Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |


## Relationships

![Diagram from Module_IconBorderRound](https://ro64status.riscos.online/Module_IconBorderRound-02-6bcd82e167e324ab.png)

![Diagram from Module_IconBorderRound](https://ro64status.riscos.online/Module_IconBorderRound-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has services
* Has services fast
* Is c
* Uses dynamic area
* Uses graphics output
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Desktop icon redraw |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*WimpIconBorder` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_FilterManagerInstalled` |
| :white_check_mark:      | :black_square_button:       | `Service_ModeChange` |
| :white_check_mark:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |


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
* `Filter`
* `MessageTrans`
* `SharedCLibrary`


