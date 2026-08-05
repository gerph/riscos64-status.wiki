# Module: Filer

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Filer | ROM modules | Internals | Stub | Martin Eastwood |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Filer](https://ro64status.riscos.online/Module_Filer-01-badd8d99ad5426c1.png)



### Completeness

| Functionality | Commands | Services | Vectors | Uses Services | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Summary

Filer is the interactive file-system browser. It opens and manages directory windows, displays objects and invokes file actions; it also participates in disc-dismount, territory/message-resource and renderer protocols so directory windows remain valid when the surrounding system changes.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/filers.html)


## Relationships

![Diagram from Module_Filer](https://ro64status.riscos.online/Module_Filer-02-2269cdc03f914a36.png)

![Diagram from Module_Filer](https://ro64status.riscos.online/Module_Filer-03-ba44670b423e3d18.png)


## Discovered features


* Has application environment
* Has argument parsing
* Has directory access
* Has file access
* Has nvram state
* Has services
* Has services fast
* Is desktop application
* Sets variables
* Uses dynamic area
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Default desktop application |

### Commands


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `*Desktop_Filer` |
| :black_square_button:      | :black_square_button:       | `*Filer_Boot` |
| :black_square_button:      | :black_square_button:       | `*Filer_CloseDir` |
| :black_square_button:      | :black_square_button:       | `*Filer_Layout` |
| :black_square_button:      | :black_square_button:       | `*Filer_OpenDir` |
| :black_square_button:      | :black_square_button:       | `*Filer_Options` |
| :black_square_button:      | :black_square_button:       | `*Filer_Run` |
| :black_square_button:      | :black_square_button:       | `*Filer_Thumbnails` |
| :black_square_button:      | :black_square_button:       | `*Filer_Truncation` |


### SWIs


*None*


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_DiscDismounted` |
| :black_square_button:      | :black_square_button:       | `Service_MessageFileClosed` |
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_StartWimp` |
| :black_square_button:      | :black_square_button:       | `Service_StartedWimp` |
| :black_square_button:      | :black_square_button:       | `Service_TerritoryStarted` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UpCallV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_FilerDying` |
| :black_square_button:      | :black_square_button:       | `Service_StartFiler` |
| :black_square_button:      | :black_square_button:       | `Service_StartedFiler` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ConvertSprite`
* `DragAnObject`
* `DragASprite`
* `FilerAction`
* `Font`
* `Hourglass`
* `ImageFileRender`
* `MessageTrans`
* `NetFS`
* `ShareFS`
* `TaskManager`
* `Territory`
* `Wimp`


