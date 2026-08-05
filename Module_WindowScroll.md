# Module: WindowScroll

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| WindowScroll | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowScroll](https://ro64status.riscos.online/Module_WindowScroll-01-a50ff7ae9bcd5978.png)



### Completeness

| Functionality | Commands | Services | Vectors | Events | TOTAL |
| --- | --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

WindowScroll is an EventV-based desktop helper that converts configured scrollable gadgets/windows into Wimp scroll requests. It remembers pending scroll state and understands parent/front/behind Wimp window relationships rather than providing a new window system.



## Relationships

![Diagram from Module_WindowScroll](https://ro64status.riscos.online/Module_WindowScroll-02-9a277176c42df439.png)

![Diagram from Module_WindowScroll](https://ro64status.riscos.online/Module_WindowScroll-03-ba44670b423e3d18.png)


## Discovered features


* Accesses task memory
* Has argument parsing
* Has services
* Has services fast
* Is c
* Is desktop application

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Desktop_WindowScroll` |
| :white_check_mark:      | :black_square_button:       | `*WimpScroll` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |
| :white_check_mark:      | :black_square_button:       | `Service_StartedWimp` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `EventV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Event_Expansion` |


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
* `SharedCLibrary`
* `Wimp`


