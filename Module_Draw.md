# Module: Draw

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/draw.html)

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
| :black_square_button:      | :black_square_button:       | Graphics output |

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Draw_ProcessPath` (&40700) |
| :black_square_button:      | :black_square_button:       | `Draw_ProcessPathFP` (&40701) |
| :black_square_button:      | :black_square_button:       | `Draw_Fill` (&40702) |
| :black_square_button:      | :black_square_button:       | `Draw_FillFP` (&40703) |
| :black_square_button:      | :black_square_button:       | `Draw_Stroke` (&40704) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeFP` (&40705) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokePath` (&40706) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokePathFP` (&40707) |
| :black_square_button:      | :black_square_button:       | `Draw_FlattenPath` (&40708) |
| :black_square_button:      | :black_square_button:       | `Draw_FlattenPathFP` (&40709) |
| :black_square_button:      | :black_square_button:       | `Draw_TransformPath` (&4070A) |
| :black_square_button:      | :black_square_button:       | `Draw_TransformPathFP` (&4070B) |
| :black_square_button:      | :black_square_button:       | `Draw_FillClipped` (&4070C) |
| :black_square_button:      | :black_square_button:       | `Draw_FillClippedFP` (&4070D) |
| :black_square_button:      | :black_square_button:       | `Draw_StrokeClipped` (&4070E) |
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


