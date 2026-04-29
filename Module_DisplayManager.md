# Module: Display

## Development status

![Diagram from Module_DisplayManager](https://ro64status.riscos.online/Module_DisplayManager-01-c2bad6efa40c100c.png)



### Completeness

| Functionality | Commands | Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |



## Discovered features


* Has services
* Has services fast
* Is desktop application
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |
| :black_square_button:      | :black_square_button:       | Can select modes by string |
| :black_square_button:      | :black_square_button:       | Menu of resolutions |
| :black_square_button:      | :black_square_button:       | Divider between DARs |
| :black_square_button:      | :black_square_button:       | Menu of depths |
| :black_square_button:      | :black_square_button:       | Menu of refresh rates |
| :black_square_button:      | :black_square_button:       | Greys impossible depths |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_DisplayManager` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_CalibrationChanged` |
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_ModeFileChanged` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |
| :black_square_button:      | :black_square_button:       | `Service_WimpPalette` |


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


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `MessageTrans`
* `ScreenModes`
* `Wimp`


