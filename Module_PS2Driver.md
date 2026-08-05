# Module: PS2Driver

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PS2Driver | ROM modules | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-ps2driver) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PS2Driver](https://ro64status.riscos.online/Module_PS2Driver-01-f389442de2f315ab.png)



### Completeness

| Functionality | Services | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

PS2Driver is the hardware driver for PS/2 keyboard/mouse devices. It decodes PS/2 protocol traffic, supplies the system input path and carries configuration/message support for the device.



## Relationships

![Diagram from Module_PS2Driver](https://ro64status.riscos.online/Module_PS2Driver-02-76aa5b1903282f94.png)

![Diagram from Module_PS2Driver](https://ro64status.riscos.online/Module_PS2Driver-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Is hardware specific
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Hardware driver |

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Portable` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `KEYV` |
| :black_square_button:      | :black_square_button:       | `PointerV` |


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
| :black_square_button:      | :black_square_button:       | `KEYV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `Portable`


