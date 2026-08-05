# Module: ClipboardHolder

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| ClipboardHolder | ROM modules | - |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_ClipboardHolder](https://ro64status.riscos.online/Module_ClipboardHolder-01-cd7b711f465bd55c.png)



### Completeness

| Functionality | Commands | SWIs | Services | TOTAL |
| --- | --- | --- | --- | --- |
|  50.00% |  50.00% |  50.00% |  50.00% |  50.00% |


## Summary

ClipboardHolder is the desktop clipboard holder. It owns copy/paste data, can save/restore it as files, processes Wimp messages, and can publish clipboard changes through the Freeway distributed-clipboard protocol.



## Relationships

![Diagram from Module_ClipboardHolder](https://ro64status.riscos.online/Module_ClipboardHolder-02-4858303dab94e88f.png)

![Diagram from Module_ClipboardHolder](https://ro64status.riscos.online/Module_ClipboardHolder-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Is c
* Is desktop application
* Uses dynamic area
* Uses heap dynamic area

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | Default desktop application |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `*Desktop_ClipboardHolder` |


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `ClipboardHolder_Copy` (&54040) |
| :white_check_mark:      | :black_square_button:       | `ClipboardHolder_Paste` (&54041) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `Service_StartWimp` |
| :white_check_mark:      | :black_square_button:       | `Service_StartedWimp` |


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


* `MessageTrans`
* `SharedCLibrary`
* `Wimp`


