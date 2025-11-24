# Module: CDFSdriver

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
    title CDFSdriver development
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

```



### Completeness

| SWIs | Vectors | TOTAL |
| --- | --- | --- |
|   0.00% |   0.00% |   0.00% |



## Discovered features


* Has cd access
* Has swis
* Uses messagetrans

---

## Provides

### Functionality

| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|

*None found*

### Commands


*None*


### SWIs


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `CD_ReadData` (&41241) |
| :black_square_button:      | :black_square_button:       | `CD_SeekTo` (&41242) |
| :black_square_button:      | :black_square_button:       | `CD_DriveStatus` (&41243) |
| :black_square_button:      | :black_square_button:       | `CD_DriveReady` (&41244) |
| :black_square_button:      | :black_square_button:       | `CD_GetParameters` (&41245) |
| :black_square_button:      | :black_square_button:       | `CD_SetParameters` (&41246) |
| :black_square_button:      | :black_square_button:       | `CD_OpenDrawer` (&41247) |
| :black_square_button:      | :black_square_button:       | `CD_EjectButton` (&41248) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireAddress` (&41249) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireDataMode` (&4124A) |
| :black_square_button:      | :black_square_button:       | `CD_PlayAudio` (&4124B) |
| :black_square_button:      | :black_square_button:       | `CD_PlayTrack` (&4124C) |
| :black_square_button:      | :black_square_button:       | `CD_AudioPause` (&4124D) |
| :black_square_button:      | :black_square_button:       | `CD_EnquireTrack` (&4124E) |
| :black_square_button:      | :black_square_button:       | `CD_ReadSubChannel` (&4124F) |
| :black_square_button:      | :black_square_button:       | `CD_CheckDrive` (&41250) |
| :black_square_button:      | :black_square_button:       | `CD_DiscChanged` (&41251) |
| :black_square_button:      | :black_square_button:       | `CD_StopDisc` (&41252) |
| :black_square_button:      | :black_square_button:       | `CD_DiscUsed` (&41253) |
| :black_square_button:      | :black_square_button:       | `CD_AudioStatus` (&41254) |
| :black_square_button:      | :black_square_button:       | `CD_Inquiry` (&41255) |
| :black_square_button:      | :black_square_button:       | `CD_DiscHasChanged` (&41256) |
| :black_square_button:      | :black_square_button:       | `CD_Control` (&41257) |
| :black_square_button:      | :black_square_button:       | `CD_Supported` (&41258) |
| :black_square_button:      | :black_square_button:       | `CD_Prefetch` (&41259) |
| :black_square_button:      | :black_square_button:       | `CD_Reset` (&4125A) |
| :black_square_button:      | :black_square_button:       | `CD_CloseDrawer` (&4125B) |
| :black_square_button:      | :black_square_button:       | `CD_IsDrawerLocked` (&4125C) |
| :black_square_button:      | :black_square_button:       | `CD_AudioControl` (&4125D) |
| :black_square_button:      | :black_square_button:       | `CD_LastError` (&4125E) |
| :black_square_button:      | :black_square_button:       | `CD_AudioLevel` (&4125F) |
| :black_square_button:      | :black_square_button:       | `CD_Register` (&41260) |
| :black_square_button:      | :black_square_button:       | `CD_Unregister` (&41261) |
| :black_square_button:      | :black_square_button:       | `CD_ByteCopy` (&41262) |
| :black_square_button:      | :black_square_button:       | `CD_Identify` (&41263) |
| :black_square_button:      | :black_square_button:       | `CD_ConvertToLBA` (&41264) |
| :black_square_button:      | :black_square_button:       | `CD_ConvertToMSF` (&41265) |
| :black_square_button:      | :black_square_button:       | `CD_ReadAudio` (&41266) |
| :black_square_button:      | :black_square_button:       | `CD_ReadUserData` (&41267) |
| :black_square_button:      | :black_square_button:       | `CD_SeekUserData` (&41268) |
| :black_square_button:      | :black_square_button:       | `CD_GetAudioParms` (&41269) |
| :black_square_button:      | :black_square_button:       | `CD_SetAudioParms` (&4126A) |


### Services


*None*


### Vectors


| In 32bit | In 64 bit | Interface |
|----------|-----------|-----------|
| :black_square_button:      | :black_square_button:       | `UKSWIV` |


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


* `CD`
* `MessageTrans`
* `SCSI`


