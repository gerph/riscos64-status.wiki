# Module: Portable

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Portable | ROM modules | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-portable-prototype) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Portable](https://ro64status.riscos.online/Module_Portable-01-f13d5113bfa27920.png)



### Completeness

| Functionality | Commands | SWIs | Vectors | Events | Uses Services | Uses Vectors | Uses Events | TOTAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |  50.00% |   0.00% |   0.00% |  50.00% |   0.00% |  50.00% |  28.95% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/portable.html)

## Discovered features


* Has background processing
* Has nvram state
* Has services
* Has swis
* Is hardware specific
* Uses console output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*FreezeTime` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Portable_Speed` (&42FC0) |
| :white_check_mark:      | :black_square_button:       | `Portable_Control` (&42FC1) |
| :white_check_mark:      | :black_square_button:       | `Portable_ReadBMUVariable` (&42FC2) |
| :white_check_mark:      | :black_square_button:       | `Portable_WriteBMUVariable` (&42FC3) |
| :white_check_mark:      | :black_square_button:       | `Portable_CommandBMU` (&42FC4) |
| :white_check_mark:      | :black_square_button:       | `Portable_ReadFeatures` (&42FC5) |
| :white_check_mark:      | :black_square_button:       | `Portable_Idle` (&42FC6) |
| :white_check_mark:      | :black_square_button:       | `Portable_Stop` (&42FC7) |
| :white_check_mark:      | :black_square_button:       | `Portable_Status` (&42FC8) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Keyboard` |


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_Portable` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `PaletteV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_PortableBMU` |


### UpCalls


*None*


### Modules


* `ADFS`
* `IIC`
* `MessageTrans`
* `Portable`
* `ScreenBlanker`
* `Sound`


