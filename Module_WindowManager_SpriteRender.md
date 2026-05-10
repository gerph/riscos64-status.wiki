# Module: WindowManager

## Development status

![Diagram from Module_WindowManager_SpriteRender](https://ro64status.riscos.online/Module_WindowManager_SpriteRender-01-334c6bf79491913f.png)



### Completeness

| Functionality | SWIs | Services | TOTAL |
| --- | --- | --- | --- |
|  57.14% |   0.00% |   0.00% |  33.33% |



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
| :black_square_button:      | :black_square_button:       | Size the sprites (for current mode) |
| :black_square_button:      | :black_square_button:       | Render with colourmapping for high depths |
| :black_square_button:      | :black_square_button:       | Render clipped to graphics window |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WimpSpriteRender_Size` (demo module) |
| :black_square_button:      | :black_square_button:       | `WimpSpriteRender_Render` (demo module) |
| :black_square_button:      | :black_square_button:       | `WimpSpriteRender_Tile` (demo module) |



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


