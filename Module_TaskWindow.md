# Module: TaskWindow

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Owner | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| TaskWindow | ROM modules |  |  |  |  | not built in repo, not tested in repo |
| TaskWindow | Libraries | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/taskwindow.html)

## Discovered features


* Has application environment
* Has argument parsing
* Has dynamic code
* Has file access
* Has kernel collusion
* Has services
* Has services fast
* Has swis
* Is desktop application
* Sets variables
* Uses console input
* Uses console output
* Uses dynamic area
* Uses graphics output
* Uses heap dynamic area
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Desktop filter |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*ShellCLI_Task` |
| :black_square_button:      | :black_square_button:       | `*ShellCLI_TaskQuit` |
| :black_square_button:      | :black_square_button:       | `*TaskWindow` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `TaskWindow_TaskInfo` (&43380) |
| :black_square_button:      | :black_square_button:       | `TaskWindow_TaskRegisters` (&43381) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Memory` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |
| :black_square_button:      | :black_square_button:       | `Service_TaskPageOut` |
| :black_square_button:      | :black_square_button:       | `Service_WimpCloseDown` |
| :black_square_button:      | :black_square_button:       | `Service_WimpReportError` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `ByteV` |
| :black_square_button:      | :black_square_button:       | `CNPV` |
| :black_square_button:      | :black_square_button:       | `EventV` |
| :black_square_button:      | :black_square_button:       | `RdchV` |
| :black_square_button:      | :black_square_button:       | `UpCallV` |
| :black_square_button:      | :black_square_button:       | `WordV` |
| :black_square_button:      | :black_square_button:       | `WrchV` |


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


* `Filter`
* `FPEmulator`
* `MessageTrans`
* `Wimp`


