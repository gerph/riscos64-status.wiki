# Module: Joystick

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Joystick | ROM modules | Prototype | Prototype | Gerph | [GitHub](https://github.com/gerph/riscos-joystick-ai) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Joystick](https://ro64status.riscos.online/Module_Joystick-01-a94ceaa47c58bd21.png)



### Completeness

| SWIs | Vectors | Events | TOTAL |
| --- | --- | --- | --- |
|  33.33% |   0.00% |   0.00% |  20.00% |


## Summary

Joystick exposes the machine joystick hardware through a small Joystick SWI interface, converting physical joystick state into the standard RISC OS joystick representation.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/16bitjoystick.html)


## Relationships

![Diagram from Module_Joystick](https://ro64status.riscos.online/Module_Joystick-02-3c2124d17535ae02.png)

![Diagram from Module_Joystick](https://ro64status.riscos.online/Module_Joystick-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has swis
* Uses messagetrans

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
| :white_check_mark:      | :white_check_mark:       | `Joystick_Read` (&43F40) |
| :black_square_button:      | :black_square_button:       | `Joystick_CalibrateTopRight` (&43F41) |
| :black_square_button:      | :black_square_button:       | `Joystick_CalibrateBottomLeft` (&43F42) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `EventV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_VSync` |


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


* `MessageTrans`


