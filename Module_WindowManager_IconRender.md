# Module: WindowManager (Icon Rendering)

## Development status

![Diagram from Module_WindowManager_IconRender](https://ro64status.riscos.online/Module_WindowManager_IconRender-01-72ed99e49c513588.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



## Summary

The WindowManager's icon rendering is a core part of the render system used
to redraw windows. It builds upon the text rendering support of the Window Manager
and the handling of sprites within the sprite pool and the user sprites.

## Documentation

URL: [PRM](http://www.riscos.com/support/developers/prm/wimp.html)


---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | Plain borders |
| :black_square_button:      | :black_square_button:       | Filled background (desktop colours) |
| :black_square_button:      | :black_square_button:       | Text in desktop font (system font) |
| :black_square_button:      | :black_square_button:       | Text in desktop font (antialiased) |
| :black_square_button:      | :black_square_button:       | Coloured text (desktop colours) |
| :black_square_button:      | :black_square_button:       | Text in icon |
| :black_square_button:      | :black_square_button:       | Text in icon (12 chars) |
| :black_square_button:      | :black_square_button:       | Text indirected |
| :black_square_button:      | :black_square_button:       | Sprite in icon |
| :black_square_button:      | :black_square_button:       | Sprite indirected (wimp pool) |
| :black_square_button:      | :black_square_button:       | Sprite indirected (window pool) |
| :black_square_button:      | :black_square_button:       | Text+Sprite in icon |
| :black_square_button:      | :black_square_button:       | Text+Sprite indirected (no S validation) |
| :black_square_button:      | :black_square_button:       | Text+Sprite indirected (with S validation) |
| :black_square_button:      | :black_square_button:       | Text left aligned |
| :black_square_button:      | :black_square_button:       | Text right aligned |
| :black_square_button:      | :black_square_button:       | Text centre aligned |
| :black_square_button:      | :black_square_button:       | Text+Sprite left aligned |
| :black_square_button:      | :black_square_button:       | Text+Sprite right aligned |
| :black_square_button:      | :black_square_button:       | Selected icon (colouring) |
| :black_square_button:      | :black_square_button:       | Selected icon (text) |
| :black_square_button:      | :black_square_button:       | Selected icon (sprite) |
| :black_square_button:      | :black_square_button:       | Selected icon (sprite, with alternate) |
| :black_square_button:      | :black_square_button:       | Small sprites |
| :black_square_button:      | :black_square_button:       | Shaded icon without text |
| :black_square_button:      | :black_square_button:       | Shaded icon text |
| :black_square_button:      | :black_square_button:       | Shaded icon text and fill |
| :black_square_button:      | :black_square_button:       | Shaded icon sprite |
| :black_square_button:      | :black_square_button:       | Shaded icon sprite and text |
| :black_square_button:      | :black_square_button:       | Shaded icon sprite and text |
| :black_square_button:      | :black_square_button:       | Shaded icon sprite, text and fill |
| :black_square_button:      | :black_square_button:       | R1 validation |
| :black_square_button:      | :black_square_button:       | R2 validation |
| :black_square_button:      | :black_square_button:       | R3 validation |
| :black_square_button:      | :black_square_button:       | R4 validation |
| :black_square_button:      | :black_square_button:       | R5 validation |
| :black_square_button:      | :black_square_button:       | R6 validation |
| :black_square_button:      | :black_square_button:       | R7 validation |
| :black_square_button:      | :black_square_button:       | R validation with wimp colour specifiers |
| :black_square_button:      | :black_square_button:       | Text with true colour (C validation) |
| :black_square_button:      | :black_square_button:       | Filled with true colour (C validation) |
| :black_square_button:      | :black_square_button:       | Bordered with true colour (C validation) |
| :black_square_button:      | :black_square_button:       | R validation with true colour (C validation) |
| :black_square_button:      | :black_square_button:       | Password (D validation) |
| :black_square_button:      | :black_square_button:       | Font icons (F validation) |
| :black_square_button:      | :black_square_button:       | Multi-line (L validation) |
| :black_square_button:      | :black_square_button:       | Multi-line (L validation + line spacing) |
| :black_square_button:      | :black_square_button:       | Colourmap (T validation) |
| :black_square_button:      | :black_square_button:       | Overlong text does not show outside icon |
| :black_square_button:      | :black_square_button:       | Oversized sprite does not show outside icon |
| :black_square_button:      | :black_square_button:       | Border fill calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border sizing calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border outline calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border colouring calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | `Wimp_PlotIcon` plot outside of redraw loop |
| :black_square_button:      | :black_square_button:       | `Wimp_PlotIcon` plot with window supplied ('KSAT') |


For icon positioning table, consult: https://www.riscosopen.org/forum/forums/5/topics/18886

### Commands

*None*



### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `Wimp_PlotIcon` (&400E2) |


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


*None*


