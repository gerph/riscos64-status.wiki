# Module: Mouse

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Mouse | ROM modules | Internals | Internals | Gerph | [GitHub](https://github.com/gerph/riscos-mouse) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Mouse](https://ro64status.riscos.online/Module_Mouse-01-aa785928ab4b4077.png)



### Completeness

| Services | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Mouse is the platform mouse driver. It samples/decodes the physical mouse and feeds movement/button changes into the RISC OS pointer/input path, with device-specific configuration and ResourceFS messages.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/kbdmouse.html)


## Relationships

![Diagram from Module_Mouse](https://ro64status.riscos.online/Module_Mouse-02-14e44975a19cedf8.png)

![Diagram from Module_Mouse](https://ro64status.riscos.online/Module_Mouse-03-ba44670b423e3d18.png)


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

*None found*

### Commands


*None*


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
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


