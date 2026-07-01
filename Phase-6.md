# Phase 6: Applications / advancing functionality

[![Progress of phase 6](https://gist.githubusercontent.com/gerph/c26e8457269506554ec1f7533d2f9aed/raw/Progress-6.svg)](https://github.com/gerph/riscos64-status/wiki/Phase-6)

## Summary

Phase 6 focuses on the application support, bringing in the
desktop and graphics components that allow some of the applications
to work better. Additionally, the Toolbox stack can be updated to
work within the new environment. This should be largely mechanical,
as most of the Toolbox comprises C components.

## Target functionality

| Name                      | Stack          | Functionality |
|---------------------------|----------------|---------------|
| [ZLib](Module_ZLib)                      | Core           | Functional |
| [Zipper](Module_Zipper)                    | Core           | Functional |
| [PNG](Module_PNG)                       | Graphics       | Functional |
| [ImageFileConvert](Module_ImageFileConvert)          | Graphics       | Functional |
| [CompressJPEG](Module_CompressJPEG)              | Graphics       | Functional |
| [ConvertPNG](Module_ConvertPNG)                | Graphics       | Functional |
| [ConvertBMP](Module_ConvertBMP)                | Graphics       | Functional |
| [ConvertGIF](Module_ConvertGIF)                | Graphics       | Functional |
| [ConvertICO](Module_ConvertICO)                | Graphics       | Functional |
| [ConvertPNM](Module_ConvertPNM)                | Graphics       | Functional |
| [ConvertSprite](Module_ConvertSprite)             | Graphics       | Functional |
| [ConvertSun](Module_ConvertSun)                | Graphics       | Functional |
| [ConvertXBM](Module_ConvertXBM)                | Graphics       | Functional |
| [ConvertPCX](Module_ConvertPCX)                | Graphics       | Functional |
| [ConvertClear](Module_ConvertClear)              | Graphics       | Functional |
| [ImageFileRender](Module_ImageFileRender)           | Graphics       | Functional |
| SpriteExtend:JPEG         | Graphics       | Functional |
| [DragASprite](Module_DragASprite)               | Desktop        | Functional |
| [DragAnObject](Module_DragAnObject)              | Desktop        | Functional |
| [ScrSaver](Module_ScrSaver)                  | Desktop        | Functional |
| [RedrawManager](Module_RedrawManager)             | Desktop        | Functional |
| [IconBorderPlain](Module_IconBorderPlain)           | Desktop        | Functional |
| [IconBorderRound](Module_IconBorderRound)           | Desktop        | Functional |
| [Toolbox](Module_Toolbox)                   | Toolbox        | Functional |
| [Window](Module_Window)                    | Toolbox        | Functional |
| [Menu](Module_Menu)                      | Toolbox        | Functional |
| [Iconbar](Module_Iconbar)                   | Toolbox        | Functional |
| [ColourDbox](Module_ColourDbox)                | Toolbox        | Functional |
| [ColourMenu](Module_ColourMenu)                | Toolbox        | Functional |
| [DCS](Module_DCS)                       | Toolbox        | Functional |
| [FileInfo](Module_FileInfo)                  | Toolbox        | Functional |
| [FontDbox](Module_FontDbox)                  | Toolbox        | Functional |
| [FontMenu](Module_FontMenu)                  | Toolbox        | Functional |
| [PrintDbox](Module_PrintDbox)                 | Toolbox        | Functional |
| [ProgInfo](Module_ProgInfo)                  | Toolbox        | Functional |
| [SaveAs](Module_SaveAs)                    | Toolbox        | Functional |
| [Scale](Module_Scale)                     | Toolbox        | Functional |
| GDivider                  | Toolbox        | Functional |
| [ToolAction](Module_ToolAction)                | Toolbox        | Functional |
| TextGadgets               | Toolbox        | Functional |
| ImageFileGadget           | Toolbox        | Functional |

<!-- Charts go here -->

## Progress chart

The faded sections indicate the intended scope of the phase.

The marked sections indicate completed functionality of components.

![Diagram from Phase-6](https://ro64status.riscos.online/Phase-6-01-86e5120c4b16db4b.png)

