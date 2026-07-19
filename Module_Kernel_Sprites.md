# Module: Kernel (Sprites)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Kernel:Sprites | ROM modules | Internals | Internals | Gerph |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Kernel_Sprites](https://ro64status.riscos.online/Module_Kernel_Sprites-01-0209c027eb663c01.png)



### Completeness

| Functionality | Vectors | TOTAL |
| --- | --- | --- |
|  62.75% |  50.00% |  62.50% |


## Overview

The Kernel is being worked on in parts, to allow it to have delineated
implementation. This component will provide the sprite manipulation
code - it is likely that it will be entirely split off from the Kernel
into a separate SpriteOps module.

Some of the interface may end up stubbed, to be filled in when integrated,

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/)

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `SpriteV` internal dispatch |
| :black_square_button:      | :black_square_button:       | SpriteOp &2   (2)  : ScreenSave |
| :black_square_button:      | :black_square_button:       | SpriteOp &3   (3)  : ScreenLoad |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &8   (8)  : ReadAreaCB |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &9   (9)  : ClearSprites |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &a   (10) : LoadSpriteFile |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &b   (11) : MergeSpriteFile |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &c   (12) : SaveSpriteFile |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &11  (17) : CheckSpriteArea |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &18  (24) : SelectSprite |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &28  (40) : ReadSpriteSize |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &d   (13) : ReturnName |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &f   (15) : CreateSprite |
| :black_square_button:      | :black_square_button:       | SpriteOp &10  (16) : GetSpriteUserCoords |
| :black_square_button:      | :black_square_button:       | SpriteOp &e   (14) : GetSprite |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &19  (25) : DeleteSprite |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &1a  (26) : RenameSprite |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &1b  (27) : CopySprite |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &23  (35) : AppendSprite |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &1f  (31) : InsertRow |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &20  (32) : DeleteRow |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2d  (45) : InsertCol |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2e  (46) : DeleteCol |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &39  (57) : InsertDeleteRows |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &3a  (58) : InsertDeleteColumns |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &21  (33) : FlipAboutXAxis |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2f  (47) : FlipAboutYAxis |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &36  (54) : RemoveLeftHandWastage |

| :black_square_button:      | :black_square_button:       | SpriteOp &24  (36) : SetPointerShape |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &25  (37) : CreateRemovePalette |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &1d  (29) : CreateMask |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &1e  (30) : RemoveMask |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &26  (38) : CreateRemoveAlphaMask |

| :white_check_mark:      | :white_check_mark:       | SpriteOp &29  (41) : ReadPixelColour |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2a  (42) : WritePixelColour |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2b  (43) : ReadPixelMask |
| :white_check_mark:      | :white_check_mark:       | SpriteOp &2c  (44) : WritePixelMask |

| :black_square_button:      | :black_square_button:       | SpriteOp &33  (51) : PaintCharScaled |
| :black_square_button:      | :black_square_button:       | SpriteOp &1c  (28) : PutSprite |
| :black_square_button:      | :black_square_button:       | SpriteOp &22  (34) : PutSpriteUserCoords |
| :black_square_button:      | :black_square_button:       | SpriteOp &34  (52) : PutSpriteScaled |
| :black_square_button:      | :black_square_button:       | SpriteOp &35  (53) : PutSpriteGreyScaled |
| :black_square_button:      | :black_square_button:       | SpriteOp &38  (56) : PutSpriteTransformed |
| :black_square_button:      | :black_square_button:       | SpriteOp &30  (48) : PlotMask |
| :black_square_button:      | :black_square_button:       | SpriteOp &31  (49) : PlotMaskUserCoords |
| :black_square_button:      | :black_square_button:       | SpriteOp &32  (50) : PlotMaskScaled |
| :black_square_button:      | :black_square_button:       | SpriteOp &37  (55) : PlotMaskTransformed |
| :black_square_button:      | :black_square_button:       | SpriteOp &41  (65) : TileSpriteScaled |

| :black_square_button:      | :black_square_button:       | SpriteOp &3c  (60) : SwitchOutputToSprite |
| :black_square_button:      | :black_square_button:       | SpriteOp &3d  (61) : SwitchOutputToMask |
| :black_square_button:      | :black_square_button:       | SpriteOp &3e  (62) : ReadSaveAreaSize |



### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None*


### Services

*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :black_square_button:       | `SpriteV` |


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


*None*


