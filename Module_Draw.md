# Module: Draw

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Draw | ROM modules | Stub | Stub | Gerph | [GitHub](https://github.com/gerph/riscos-draw-c) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_Draw](https://ro64status.riscos.online/Module_Draw-01-a77261de729e075d.png)



### Completeness

| Functionality | SWIs | Services | Vectors | Uses Vectors | TOTAL |
| --- | --- | --- | --- | --- | --- |
|   0.00% |  50.00% |   0.00% |   0.00% |   0.00% |  14.55% |


## Summary

DrawMod is the Draw graphics module implementation: it interprets and renders RISC OS Draw vector graphics, with the separate DrawFile module exposing its public rendering SWIs.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/draw.html)


## Relationships

![Diagram from Module_Draw](https://ro64status.riscos.online/Module_Draw-02-f802f2ea306b4121.png)

![Diagram from Module_Draw](https://ro64status.riscos.online/Module_Draw-03-ba44670b423e3d18.png)


## Discovered features


* Has services
* Has services fast
* Has swis
* Uses graphics output
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Claims vector with R8 return |
| :black_square_button:      | :black_square_button:       | Graphics output |
| :black_square_button:      | :black_square_button:       | Can thicken paths |
| :black_square_button:      | :black_square_button:       | Can flatten paths |
| :black_square_button:      | :black_square_button:       | Can create strokes paths |
| :black_square_button:      | :black_square_button:       | Honours origin |
| :black_square_button:      | :black_square_button:       | Honours graphics window |
| :black_square_button:      | :black_square_button:       | Path: End (0) |
| :black_square_button:      | :black_square_button:       | Path: Close with line (5) |
| :black_square_button:      | :black_square_button:       | Path: Close with gap (4) |
| :black_square_button:      | :black_square_button:       | Path: Move (2) |
| :black_square_button:      | :black_square_button:       | Path: Move (no winding effects) (3) |
| :black_square_button:      | :black_square_button:       | Path: Gap (7) |
| :black_square_button:      | :black_square_button:       | Path: Line (8) |
| :black_square_button:      | :black_square_button:       | Path: Bezier (6) |
| :black_square_button:      | :black_square_button:       | Path: Continuation at new pointer (1) |
| :black_square_button:      | :black_square_button:       | Dotted paths |
| :black_square_button:      | :black_square_button:       | Line cap at start |
| :black_square_button:      | :black_square_button:       | Line cap at end |
| :black_square_button:      | :black_square_button:       | Line cap: Butt |
| :black_square_button:      | :black_square_button:       | Line cap: Round |
| :black_square_button:      | :black_square_button:       | Line cap: Square |
| :black_square_button:      | :black_square_button:       | Line cap: Triangle |
| :black_square_button:      | :black_square_button:       | Join: Mitre |
| :black_square_button:      | :black_square_button:       | Join: Round |
| :black_square_button:      | :black_square_button:       | Join: Bevelled |
| :black_square_button:      | :black_square_button:       | Mitre limit honoured |
| :black_square_button:      | :black_square_button:       | Winding: Even-odd |
| :black_square_button:      | :black_square_button:       | Winding: Non-zero |
| :black_square_button:      | :black_square_button:       | Winding: Positive |
| :black_square_button:      | :black_square_button:       | Winding: Negative |
| :black_square_button:      | :black_square_button:       | Fill non-boundary exterior |
| :black_square_button:      | :black_square_button:       | Fill boundary exterior |
| :black_square_button:      | :black_square_button:       | Fill non-boundary interior |
| :black_square_button:      | :black_square_button:       | Fill boundary interior |
| :black_square_button:      | :black_square_button:       | Matrix transform |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `Draw_ProcessPath` (&40700) |
| :black_square_button:      | :black_square_button:       | `Draw_ProcessPathFP` (&40701) |
| :white_check_mark:      | :white_check_mark:       | `Draw_Fill` (&40702) |
| :black_square_button:      | :black_square_button:       | `Draw_FillFP` (&40703) |
| :white_check_mark:      | :white_check_mark:       | `Draw_Stroke` (&40704) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeFP` (&40705) |
| :white_check_mark:      | :white_check_mark:       | `Draw_StrokePath` (&40706) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokePathFP` (&40707) |
| :white_check_mark:      | :white_check_mark:       | `Draw_FlattenPath` (&40708) |
| :black_square_button:      | :black_square_button:       | `Draw_FlattenPathFP` (&40709) |
| :white_check_mark:      | :white_check_mark:       | `Draw_TransformPath` (&4070A) |
| :black_square_button:      | :black_square_button:       | `Draw_TransformPathFP` (&4070B) |
| :white_check_mark:      | :white_check_mark:       | `Draw_FillClipped` (&4070C) |
| :black_square_button:      | :black_square_button:       | `Draw_FillClippedFP` (&4070D) |
| :white_check_mark:      | :white_check_mark:       | `Draw_StrokeClipped` (&4070E) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeClippedFP` (&4070F) |


### Services


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Service_Reset` |


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DrawV` |


### Events


*None*


### UpCalls


*None*


---

## Issues calls to

### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DrawV` |


### Events


*None*


### UpCalls


*None*


### Modules


* `MessageTrans`


