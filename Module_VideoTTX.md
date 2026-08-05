# Module: VideoTTX


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| VideoTTX | ROM modules | - | Functional | Gerph |  | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_VideoTTX](https://ro64status.riscos.online/Module_VideoTTX-01-cf434a7e26c07766.png)



### Completeness

| Functionality | Vectors | TOTAL |
| --- | --- | --- |
|  93.94% | 100.00% |  94.12% |


## Relationships

_Relationship diagram not yet generated._


## Discovered features


* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Video driver |
| :white_check_mark:      | :white_check_mark:       | Supports code &80 (Alphanumeric black) |
| :white_check_mark:      | :white_check_mark:       | Supports code &81 (Alphanumeric red) |
| :white_check_mark:      | :white_check_mark:       | Supports code &82 (Alphanumeric green) |
| :white_check_mark:      | :white_check_mark:       | Supports code &83 (Alphanumeric yellow) |
| :white_check_mark:      | :white_check_mark:       | Supports code &84 (Alphanumeric blue) |
| :white_check_mark:      | :white_check_mark:       | Supports code &85 (Alphanumeric magenta) |
| :white_check_mark:      | :white_check_mark:       | Supports code &86 (Alphanumeric cyan) |
| :white_check_mark:      | :white_check_mark:       | Supports code &87 (Alphanumeric white) |
| :white_check_mark:      | :white_check_mark:       | Supports code &88 (Flashing content) |
| :white_check_mark:      | :white_check_mark:       | Supports code &89 (Steady content) |
| :black_square_button:      | :black_square_button:       | Supports code &8A (End preserve box) |
| :black_square_button:      | :black_square_button:       | Supports code &8B (Start preserve box) |
| :white_check_mark:      | :white_check_mark:       | Supports code &8C (Normal height) |
| :white_check_mark:      | :white_check_mark:       | Supports code &8D (Double height) |
| :white_check_mark:      | :white_check_mark:       | Supports code &90 (Graphics black) |
| :white_check_mark:      | :white_check_mark:       | Supports code &91 (Graphics red) |
| :white_check_mark:      | :white_check_mark:       | Supports code &92 (Graphics green) |
| :white_check_mark:      | :white_check_mark:       | Supports code &93 (Graphics yellow) |
| :white_check_mark:      | :white_check_mark:       | Supports code &94 (Graphics blue) |
| :white_check_mark:      | :white_check_mark:       | Supports code &95 (Graphics magenta) |
| :white_check_mark:      | :white_check_mark:       | Supports code &96 (Graphics cyan) |
| :white_check_mark:      | :white_check_mark:       | Supports code &97 (Graphics white) |
| :white_check_mark:      | :white_check_mark:       | Supports code &98 (Conceal content) |
| :white_check_mark:      | :white_check_mark:       | Supports code &99 (Contiguous graphics) |
| :white_check_mark:      | :white_check_mark:       | Supports code &9A (Separated graphics) |
| :white_check_mark:      | :white_check_mark:       | Supports code &9C (Black background) |
| :white_check_mark:      | :white_check_mark:       | Supports code &9D (Set background colour) |
| :white_check_mark:      | :white_check_mark:       | Supports code &9E (Hold graphics character) |
| :white_check_mark:      | :white_check_mark:       | Supports code &9F (Release graphics character) |
| :white_check_mark:      | :white_check_mark:       | Supports conceal/reveal |
| :white_check_mark:      | :white_check_mark:       | High resolution text |
| :white_check_mark:      | :white_check_mark:       | Supports reading character from screen |

### Commands


*None*


### SWIs


*None*


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `VideoV` |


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
* `Font`
* `MessageTrans`
* `SharedCLibrary`


