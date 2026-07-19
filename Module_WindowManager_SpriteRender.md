# Module: WindowManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:SpriteRender | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-spriterender) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_SpriteRender](https://ro64status.riscos.online/Module_WindowManager_SpriteRender-01-7123067cc954625a.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  85.71% | 100.00% |   0.00% |  72.73% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

## Discovered features


* Has services
* Has services fast
* Has swis
* Uses graphics output
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Render half size |
| :white_check_mark:      | :white_check_mark:       | Render shaded |
| :white_check_mark:      | :white_check_mark:       | Render selected |
| :white_check_mark:      | :white_check_mark:       | Render selected + shaded |
| :white_check_mark:      | :white_check_mark:       | Size the sprites (for current mode) |
| :black_square_button:      | :black_square_button:       | Render with colourmapping for high depths |
| :white_check_mark:      | :white_check_mark:       | Render clipped to graphics window |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `WimpSpriteRender_Size` (demo module) |
| :white_check_mark:      | :white_check_mark:       | `WimpSpriteRender_Render` (demo module) |



### Services

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |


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


* `ColourMap`
* `ColourTrans`


