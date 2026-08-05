# Module: Display

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DisplayManager | ROM modules | Built | Built | Martin Eastwood | [GitHub](https://github.com/macpato82/DisplayManager) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DisplayManager](https://ro64status.riscos.online/Module_DisplayManager-01-67edd18f9991e784.png)



### Completeness

| Functionality | Commands | Services | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Display is the desktop display-configuration/front-end component. It responds to mode, calibration and palette changes and to the Wimp/Filer start sequence, presenting and maintaining the user's display settings.



## Relationships

![Diagram from Module_DisplayManager](https://ro64status.riscos.online/Module_DisplayManager-02-b1904e794f5cfdfd.png)

![Diagram from Module_DisplayManager](https://ro64status.riscos.online/Module_DisplayManager-03-ba44670b423e3d18.png)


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


