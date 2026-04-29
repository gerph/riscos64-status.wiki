# Module: WindowManager

## Development status

![Diagram from Module_WindowManager_SpriteRender](https://ro64status.riscos.online/Module_WindowManager_SpriteRender-01-334c6bf79491913f.png)



### Completeness

| Functionality | Services | TOTAL |
| --- | --- | --- |
|  14.29% |   0.00% |  11.11% |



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
| :black_square_button:      | :black_square_button:       | Render shaded |
| :black_square_button:      | :black_square_button:       | Render selected |
| :black_square_button:      | :black_square_button:       | Render selected + shaded |
| :black_square_button:      | :black_square_button:       | Size the sprites (for current mode) |
| :black_square_button:      | :black_square_button:       | Render with colourmapping for high depths |
| :black_square_button:      | :black_square_button:       | Render clipped to graphics window |


### Commands


*None*


### SWIs


*None*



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


