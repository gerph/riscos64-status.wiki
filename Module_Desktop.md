# Module: Desktop

## Development status

![Diagram from Module_Desktop](https://ro64status.riscos.online/Module_Desktop-01-d799dd001edf6dd4.png)



### Completeness

| Functionality | Commands | Uses Services | TOTAL |
| --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |



## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/desktop.html)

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
| :black_square_button:      | :black_square_button:       | Draws banner on entry to desktop |
| :black_square_button:      | :black_square_button:       | Supports compressed sprite area |
| :black_square_button:      | :black_square_button:       | Launches standard apps by configuration |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop` |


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


