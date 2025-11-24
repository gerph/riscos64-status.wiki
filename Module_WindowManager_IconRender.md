# Module: WindowManager (Icon Rendering)

## Development status

```mermaid
---
    # Frontmatter config, YAML comments
    displayMode: compact
    config:
        theme: forest
        themeCSS: |
            #automated { fill: #903498; }
            #automated_started { fill: #903498; opacity: 72%; }
            #automated_expected { fill: #903498; opacity: 72%; }
            #automated_none { fill: #903498; opacity: 33%; }
            #automated_expected-text { fill: none; }
            #built { fill: #90BC1A; }
            #built_started { fill: #90BC1A; opacity: 72%; }
            #built_expected { fill: #90BC1A; opacity: 72%; }
            #built_none { fill: #90BC1A; opacity: 33%; }
            #built_expected-text { fill: none; }
            #complete { fill: #21B534; }
            #complete_started { fill: #21B534; opacity: 72%; }
            #complete_expected { fill: #21B534; opacity: 72%; }
            #complete_none { fill: #21B534; opacity: 33%; }
            #complete_expected-text { fill: none; }
            #functional { fill: #0095AC; }
            #functional_started { fill: #0095AC; opacity: 72%; }
            #functional_expected { fill: #0095AC; opacity: 72%; }
            #functional_none { fill: #0095AC; opacity: 33%; }
            #functional_expected-text { fill: none; }
            #internals { fill: #1F64AD; }
            #internals_started { fill: #1F64AD; opacity: 72%; }
            #internals_expected { fill: #1F64AD; opacity: 72%; }
            #internals_none { fill: #1F64AD; opacity: 33%; }
            #internals_expected-text { fill: none; }
            #investigate { fill: #E03524; }
            #investigate_started { fill: #E03524; opacity: 72%; }
            #investigate_expected { fill: #E03524; opacity: 72%; }
            #investigate_none { fill: #E03524; opacity: 33%; }
            #investigate_expected-text { fill: none; }
            #prototype { fill: #FFC200; }
            #prototype_started { fill: #FFC200; opacity: 72%; }
            #prototype_expected { fill: #FFC200; opacity: 72%; }
            #prototype_none { fill: #FFC200; opacity: 33%; }
            #prototype_expected-text { fill: none; }
            #stub { fill: #F07C12; }
            #stub_started { fill: #F07C12; opacity: 72%; }
            #stub_expected { fill: #F07C12; opacity: 72%; }
            #stub_none { fill: #F07C12; opacity: 33%; }
            #stub_expected-text { fill: none; }
            #tested { fill: #4040A0; }
            #tested_started { fill: #4040A0; opacity: 72%; }
            #tested_expected { fill: #4040A0; opacity: 72%; }
            #tested_none { fill: #4040A0; opacity: 33%; }
            #tested_expected-text { fill: none; }

            .grid text { text-anchor: start !important;}
            g text.sectionTitle:first-child { font-style: italic; }
            #heading { rx: 0px; stroke: #487e3a; stroke-width: 1px; }

            .section0 { fill: #ffffff }
        gantt:
            useWidth: 800
            rightPadding: 0
            leftPadding: 150
            topAxis: true  #false
            numberSectionStyles: 2
---
gantt
    title Wimp:IconRender development
    dateFormat YYYY
    axisFormat  
    tickInterval 12month

    section Phase / Status
    Investigate         : investigate,      1901, 1y
    Stub                : stub,             1902, 1y
    Prototype           : prototype,        1903, 1y
    Built               : built,            1904, 1y
    Internals           : internals,        1905, 1y
    Functional          : functional,       1906, 1y
    Complete            : complete,         1907, 1y
    Tested              : tested,           1908, 1y
    Automated           : automated,        1909, 1y


    section Current status

    section Phase #3
    ...    : investigate_expected  , 1901, 1y
    ...    : stub_expected         , 1902, 1y
    ...    : prototype_expected    , 1903, 1y
    ...    : built_expected        , 1904, 1y
    ...    : internals_expected    , 1905, 1y

    section Phase #4
    ...    : functional_expected   , 1906, 1y

```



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


