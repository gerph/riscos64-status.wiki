# Module: ITable

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| InverseTable | ROM modules | Functional | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_InverseTable](https://ro64status.riscos.online/Module_InverseTable-01-6940c396b8176404.png)



### Completeness

| SWIs | Services | Vectors | TOTAL |
| --- | --- | --- | --- |
|  50.00% |   8.33% |   0.00% |  16.67% |


## Discovered features


* Has services
* Has services fast
* Has swis
* Uses dynamic area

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
| :white_check_mark:      | :black_square_button:       | `InverseTable_Calculate` (&4BF40) |
| :white_check_mark:      | :black_square_button:       | `InverseTable_SpriteTable` (&4BF41) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_PostInit` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSDying` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :white_check_mark:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PaletteV` |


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
* `Hourglass`


