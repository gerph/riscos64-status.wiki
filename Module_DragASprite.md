# Module: DragASprite

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| DragASprite | ROM modules |  |  |  |  | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_DragASprite](https://ro64status.riscos.online/Module_DragASprite-01-10d19d6b93e4bd47.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |


## Summary

DragASprit supplies sprite-based drag feedback, the companion primitive for clients that need to drag an image/sprite rather than an abstract object.


## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/dragasprite.html)


## Relationships

![Diagram from Module_DragASprite](https://ro64status.riscos.online/Module_DragASprite-02-22ca9510d4510831.png)

![Diagram from Module_DragASprite](https://ro64status.riscos.online/Module_DragASprite-03-ba44670b423e3d18.png)


## Discovered features


* Has swis
* Uses graphics output

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Capture screen area |
| :black_square_button:      | :black_square_button:       | Restore on redraw |
| :black_square_button:      | :black_square_button:       | Draws new sprite over the captured area |
| :black_square_button:      | :black_square_button:       | Sprite horizontal position honoured |
| :black_square_button:      | :black_square_button:       | Sprite vertical position honoured |
| :black_square_button:      | :black_square_button:       | Bounding box region honoured |
| :black_square_button:      | :black_square_button:       | Bounding box to drag box |
| :black_square_button:      | :black_square_button:       | Bounding box to pointer |
| :black_square_button:      | :black_square_button:       | Drop shadow drawn |
| :black_square_button:      | :black_square_button:       | Translucency |


### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `DragASprite_Start` (&42400) |
| :black_square_button:      | :black_square_button:       | `DragASprite_Stop` (&42401) |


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


*None*


### Vectors


*None*


### Events


*None*


### UpCalls


*None*


### Modules


* `ColourTrans`
* `MessageTrans`
* `Wimp`


