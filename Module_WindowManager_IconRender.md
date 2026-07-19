# Module: WindowManager (Icon Rendering)

<!-- GENERATED STATUS HEADER BEGIN -->

## Status summary

| Component | Section | 32-bit | 64-bit | Claimant | Source | Repo summary |
|-----------|---------|--------|--------|-------|--------|--------------|
| Wimp:IconRender | ROM modules | Functional | Functional | Gerph | [GitHub](https://github.com/gerph/riscos-wimp-iconrender) | not built in repo, not tested in repo |

<!-- GENERATED STATUS HEADER END -->

## Development status

![Diagram from Module_WindowManager_IconRender](https://ro64status.riscos.online/Module_WindowManager_IconRender-01-6cfcc9e89e525193.png)



### Completeness

| Functionality | SWIs | TOTAL |
| --- | --- | --- |
|  76.67% |  50.00% |  75.81% |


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
| :white_check_mark:      | :white_check_mark:       | Plain borders |
| :white_check_mark:      | :white_check_mark:       | Filled background (desktop colours) |
| :white_check_mark:      | :black_square_button:       | Text in desktop font (system font) |
| :white_check_mark:      | :white_check_mark:       | Text in desktop font (antialiased) |
| :white_check_mark:      | :white_check_mark:       | Coloured text (desktop colours) |
| :white_check_mark:      | :white_check_mark:       | Text in icon |
| :black_square_button:      | :black_square_button:       | Text in icon (12 chars) |
| :white_check_mark:      | :white_check_mark:       | Text indirected |
| :white_check_mark:      | :black_square_button:       | Sprite in icon |
| :white_check_mark:      | :black_square_button:       | Sprite indirected (wimp pool) |
| :black_square_button:      | :black_square_button:       | Sprite indirected (window pool) |
| :white_check_mark:      | :white_check_mark:       | Text+Sprite in icon |
| :white_check_mark:      | :black_square_button:       | Text+Sprite indirected (no S validation) |
| :white_check_mark:      | :white_check_mark:       | Text+Sprite indirected (with S validation) |
| :white_check_mark:      | :white_check_mark:       | Text left aligned |
| :white_check_mark:      | :white_check_mark:       | Text right aligned |
| :white_check_mark:      | :white_check_mark:       | Text centre aligned |
| :white_check_mark:      | :white_check_mark:       | Text+Sprite left aligned |
| :white_check_mark:      | :white_check_mark:       | Text+Sprite right aligned |
| :white_check_mark:      | :white_check_mark:       | Selected icon (colouring) |
| :white_check_mark:      | :white_check_mark:       | Selected icon (text) |
| :white_check_mark:      | :white_check_mark:       | Selected icon (sprite) |
| :white_check_mark:      | :white_check_mark:       | Selected icon (sprite, with alternate) |
| :white_check_mark:      | :white_check_mark:       | Small sprites |
| :white_check_mark:      | :white_check_mark:       | Shaded icon without text |
| :white_check_mark:      | :white_check_mark:       | Shaded icon text |
| :white_check_mark:      | :white_check_mark:       | Shaded icon text and fill |
| :white_check_mark:      | :white_check_mark:       | Shaded icon sprite |
| :black_square_button:      | :black_square_button:       | Shaded icon sprite and text, no fill |
| :white_check_mark:      | :white_check_mark:       | Shaded icon sprite, text and fill |
| :white_check_mark:      | :white_check_mark:       | R1 validation |
| :white_check_mark:      | :white_check_mark:       | R2 validation |
| :white_check_mark:      | :white_check_mark:       | R3 validation |
| :white_check_mark:      | :white_check_mark:       | R4 validation |
| :white_check_mark:      | :white_check_mark:       | R5 validation |
| :white_check_mark:      | :white_check_mark:       | R6 validation |
| :white_check_mark:      | :white_check_mark:       | R7 validation |
| :white_check_mark:      | :white_check_mark:       | R validation with wimp colour specifiers |
| :white_check_mark:      | :white_check_mark:       | Text with true colour (C validation) |
| :white_check_mark:      | :white_check_mark:       | Filled with true colour (C validation) |
| :white_check_mark:      | :white_check_mark:       | Bordered with true colour (C validation) |
| :black_square_button:      | :black_square_button:       | R validation with true colour (C validation) |
| :white_check_mark:      | :white_check_mark:       | Password (D validation) |
| :black_square_button:      | :black_square_button:       | Font icons (F validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line (L validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line+Sprite (L validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line, left aligned (L validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line, right aligned (L validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line, centre aligned (L validation) |
| :white_check_mark:      | :white_check_mark:       | Multi-line, bottom aligned (L validation) |
| :black_square_button:      | :black_square_button:       | Multi-line (L validation + line spacing) |
| :black_square_button:      | :black_square_button:       | Colourmap (T validation) |
| :white_check_mark:      | :white_check_mark:       | Overlong text does not show outside icon |
| :black_square_button:      | :black_square_button:       | Oversized sprite does not show outside icon |
| :black_square_button:      | :black_square_button:       | Border fill calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border sizing calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border outline calls IconBorder filter |
| :black_square_button:      | :black_square_button:       | Border colouring calls IconBorder filter |
| :white_check_mark:      | :white_check_mark:       | `Wimp_PlotIcon` plot outside of redraw loop |
| :white_check_mark:      | :white_check_mark:       | `Wimp_PlotIcon` plot with window supplied ('KSAT') |


For icon positioning table, consult: https://www.riscosopen.org/forum/forums/5/topics/18886

### Commands

*None*



### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :white_check_mark:      | :white_check_mark:       | `WimpPlotIcon_PlotIcon` (&400E2) (Dummy module) |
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


