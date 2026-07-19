# Module: WindowManager

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:CommandWindow | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_CommandWindow](https://ro64status.riscos.online/Module_WindowManager_CommandWindow-01-14a1636803526f1b.png)



### Completeness

| Functionality | SWIs | Services | Vectors | Events | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)

## Discovered features


* Uses console input
* Uses graphics output
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Render window on screen |
| :black_square_button:      | :black_square_button:       | Create Text Window within window |
| :black_square_button:      | :black_square_button:       | Assign title from given title |
| :black_square_button:      | :black_square_button:       | Assign title from environment |
| :black_square_button:      | :black_square_button:       | Trap output after pending open to draw window |
| :black_square_button:      | :black_square_button:       | Exit with 'Press space...' |
| :black_square_button:      | :black_square_button:       | Explicit close of window |
| :black_square_button:      | :black_square_button:       | Disable pending on mode change |
| :black_square_button:      | :black_square_button:       | Reading of state |
| :black_square_button:      | :black_square_button:       | Resize window if title too long |


### Commands

*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_CommandWindow` (&400EF) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_ModeChange` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `WrchV` |


### Events


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Event_Keyboard` |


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

* `Wimp`


