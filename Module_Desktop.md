# Module: Desktop

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Desktop | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |
| Desktop | Boot utilities |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Desktop](https://ro64status.riscos.online/Module_Desktop-01-3c150e1f51eca146.png)



### Completeness

| Functionality | Commands | Uses Services | TOTAL |
| --- | --- | --- | --- |
|  50.00% |  50.00% |   0.00% |  28.57% |


## Summary

The Desktop module is the session-level desktop coordinator. Its service handler is deliberately small: it mediates the Service_Serviced protocol used while the desktop is being assembled, rather than implementing the Wimp itself. It belongs above Wimp, Filer and Pinboard in the boot-time desktop stack.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/desktop.html)


## Relationships

![Diagram from Module_Desktop](https://ro64status.riscos.online/Module_Desktop-02-ddd663d8c9fad86d.png)

![Diagram from Module_Desktop](https://ro64status.riscos.online/Module_Desktop-03-ba44670b423e3d18.png)


## Discovered features


* Has argument parsing
* Has directory access
* Has file access
* Has nvram state
* Is desktop application
* Sets variables
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Draws banner on entry to desktop |
| :white_check_mark:      | :black_square_button:       | Supports compressed sprite area |
| :white_check_mark:      | :black_square_button:       | Launches standard apps by configuration |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Desktop` |


### SWIs


*None*


### Services


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DesktopWelcome` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ADFS`
* `Font`
* `MessageTrans`
* `Squash`
* `Wimp`


