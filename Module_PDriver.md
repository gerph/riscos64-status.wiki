# Module: PDriver


<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| PDriver | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_PDriver](https://ro64status.riscos.online/Module_PDriver-01-3fe427a9a9d40f9d.png)



### Completeness

| Functionality | SWIs | Services | Uses Services | TOTAL |
| --- | --- | --- | --- | --- |
|   0.00% |   0.00% |   0.00% |   0.00% |   0.00% |


## Relationships

![Diagram from Module_PDriver](https://ro64status.riscos.online/Module_PDriver-02-dec61229dd03d897.png)

![Diagram from Module_PDriver](https://ro64status.riscos.online/Module_PDriver-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Resourcefs files |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `PDriver_Info` (&80140) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetInfo` (&80141) |
| :black_square_button:      | :black_square_button:       | `PDriver_CheckFeatures` (&80142) |
| :black_square_button:      | :black_square_button:       | `PDriver_PageSize` (&80143) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetPageSize` (&80144) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectJob` (&80145) |
| :black_square_button:      | :black_square_button:       | `PDriver_CurrentJob` (&80146) |
| :black_square_button:      | :black_square_button:       | `PDriver_FontSWI` (&80147) |
| :black_square_button:      | :black_square_button:       | `PDriver_EndJob` (&80148) |
| :black_square_button:      | :black_square_button:       | `PDriver_AbortJob` (&80149) |
| :black_square_button:      | :black_square_button:       | `PDriver_Reset` (&8014A) |
| :black_square_button:      | :black_square_button:       | `PDriver_GiveRectangle` (&8014B) |
| :black_square_button:      | :black_square_button:       | `PDriver_DrawPage` (&8014C) |
| :black_square_button:      | :black_square_button:       | `PDriver_GetRectangle` (&8014D) |
| :black_square_button:      | :black_square_button:       | `PDriver_CancelJob` (&8014E) |
| :black_square_button:      | :black_square_button:       | `PDriver_ScreenDump` (&8014F) |
| :black_square_button:      | :black_square_button:       | `PDriver_EnumerateJobs` (&80150) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetPrinter` (&80151) |
| :black_square_button:      | :black_square_button:       | `PDriver_CancelJobWithError` (&80152) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectIllustration` (&80153) |
| :black_square_button:      | :black_square_button:       | `PDriver_InsertIllustration` (&80154) |
| :black_square_button:      | :black_square_button:       | `PDriver_DeclareFont` (&80155) |
| :black_square_button:      | :black_square_button:       | `PDriver_DeclareDriver` (&80156) |
| :black_square_button:      | :black_square_button:       | `PDriver_RemoveDriver` (&80157) |
| :black_square_button:      | :black_square_button:       | `PDriver_SelectDriver` (&80158) |
| :black_square_button:      | :black_square_button:       | `PDriver_EnumerateDrivers` (&80159) |
| :black_square_button:      | :black_square_button:       | `PDriver_MiscOp` (&8015A) |
| :black_square_button:      | :black_square_button:       | `PDriver_MiscOpForDriver` (&8015B) |
| :black_square_button:      | :black_square_button:       | `PDriver_SetDriver` (&8015C) |
| :black_square_button:      | :black_square_button:       | `PDriver_JPEGSWI` (&8015D) |
| :black_square_button:      | :black_square_button:       | `PDriver_Command` (&8015E) |
| :black_square_button:      | :black_square_button:       | `PDriver_CurrentRectangle` (&8015F) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetSharedMessagesFile` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarting` |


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
| :black_square_button:      | :black_square_button:       | `Service_PDriverChanged` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverGetMessages` |
| :black_square_button:      | :black_square_button:       | `Service_PDriverStarting` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`
* `ResourceFS`


