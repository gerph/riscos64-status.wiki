# Module: SpriteExtend

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| SpriteExtend | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->
## Discovered features


* Has dynamic code
* Has pointer control
* Has services
* Has services fast
* Has swis
* Uses dynamic area
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Graphics extension |
| :black_square_button:      | :black_square_button:       | Graphics output |
| :black_square_button:      | :black_square_button:       | License info |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `JPEG_Info` (&49980) |
| :black_square_button:      | :black_square_button:       | `JPEG_FileInfo` (&49981) |
| :black_square_button:      | :black_square_button:       | `JPEG_PlotScaled` (&49982) |
| :black_square_button:      | :black_square_button:       | `JPEG_PlotFileScaled` (&49983) |
| :black_square_button:      | :black_square_button:       | `JPEG_PlotTransformed` (&49984) |
| :black_square_button:      | :black_square_button:       | `JPEG_PlotFileTransformed` (&49985) |
| :black_square_button:      | :black_square_button:       | `JPEG_PDriverIntercept` (&49986) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |
| :black_square_button:      | :black_square_button:       | `Service_ResourceFSStarted` |
| :black_square_button:      | :black_square_button:       | `Service_SwitchingOutputToSprite` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `SpriteV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_SpriteReregister` |
| :black_square_button:      | :black_square_button:       | `Service_TaskManagerAcknowledgements` |


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `BlendTable`
* `ColourTrans`
* `Draw`
* `InverseTable`
* `MessageTrans`
* `PDriver`


