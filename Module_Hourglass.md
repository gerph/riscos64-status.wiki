# Module: Hourglass

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Hourglass | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-hourglass-maker) | 32-bit built, 64-bit built, tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Hourglass](https://ro64status.riscos.online/Module_Hourglass-01-be91c2464423781d.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  76.92% | 100.00% |  71.43% |   0.00% |  73.91% |


## Summary

Hourglass is the standard busy/progress pointer module. It maintains nested busy and percentage state, changes pointer/palette data and exposes the Hourglass SWI chunk for On, Off, Smash, Start and progress operations.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/hourglass.html)


## Relationships

![Diagram from Module_Hourglass](https://ro64status.riscos.online/Module_Hourglass-02-51f37c51863a5b1b.png)

![Diagram from Module_Hourglass](https://ro64status.riscos.online/Module_Hourglass-03-ba44670b423e3d18.png)


## Discovered features


* Has background processing
* Has pointer control
* Has services
* Has services fast
* Has swis

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | Can be turned on (default delay) |
| :white_check_mark:      | :white_check_mark:       | Can be turned on (user delay) |
| :white_check_mark:      | :white_check_mark:       | Can be turned off |
| :white_check_mark:      | :white_check_mark:       | Can be smashed to destroy |
| :white_check_mark:      | :white_check_mark:       | Can show percentage values |
| :white_check_mark:      | :white_check_mark:       | Animates |
| :white_check_mark:      | :white_check_mark:       | Restores prior colours |
| :white_check_mark:      | :white_check_mark:       | Restores prior pointer state |
| :white_check_mark:      | :white_check_mark:       | Restores prior colours and state on finalisation |
| :white_check_mark:      | :white_check_mark:       | Uses own colours |
| :black_square_button:      | :black_square_button:       | Can shows 2 LEDs |
| :black_square_button:      | :black_square_button:       | Can shows 4 LEDs |
| :black_square_button:      | :black_square_button:       | Can change its colours |

*None found*

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `*HOff` |
| :white_check_mark:      | :white_check_mark:       | `*HOn` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Hourglass_On` (&406C0) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Off` (&406C1) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Smash` (&406C2) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Start` (&406C3) |
| :white_check_mark:      | :white_check_mark:       | `Hourglass_Percentage` (&406C4) |
| :black_square_button:      | :black_square_button:       | `Hourglass_LEDs` (&406C5) |
| :black_square_button:      | :black_square_button:       | `Hourglass_Colours` (&406C6) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Error` |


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


* `Hourglass`
* `MessageTrans`


