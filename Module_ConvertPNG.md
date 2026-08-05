# Module: ConvertPNG


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ConvertPNG | ROM modules | - |  |  |  | 32-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ConvertPNG](https://ro64status.riscos.online/Module_ConvertPNG-01-d56106b58000159f.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  50.00% |  50.00% |  50.00% |


## Relationships

![Diagram from Module_ConvertPNG](https://ro64status.riscos.online/Module_ConvertPNG-02-9d8141dbf562248c.png)

![Diagram from Module_ConvertPNG](https://ro64status.riscos.online/Module_ConvertPNG-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Image conversion |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ConvertPNG_Info` (&564C0) |
| :white_check_mark:      | :black_square_button:       | `ConvertPNG_CreateSprite` (&564C1) |
| :white_check_mark:      | :black_square_button:       | `ConvertPNG_CreatePNG` (&564C2) |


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


* `ColourTrans`
* `ImageFileConvert`
* `MessageTrans`
* `PNG`
* `SharedCLibrary`


