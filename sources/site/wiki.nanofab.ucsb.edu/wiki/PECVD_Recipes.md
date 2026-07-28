# Source: https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes

# PECVD Recipes

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#searchInput)

Back to [Vacuum Deposition Recipes](https://wiki.nanofab.ucsb.edu/wiki/Vacuum_Deposition_Recipes 'Vacuum Deposition Recipes').

# [PECVD 1 (PlasmaTherm 790)](https://wiki.nanofab.ucsb.edu/wiki/PECVD_1_(PlasmaTherm_790) 'PECVD 1 (PlasmaTherm 790)')

### [PECVD 1 Process Control Plots](https://docs.google.com/spreadsheets/d/1fTDNXxpf4tgNYLIEs_jvehG1KvtXqqTRDBI7sHNAVvo/edit#gid=1270764394) - Plots of all process control data

## SiO2 deposition (PECVD #1)

- [SiO2 \[PECVD 1\] Standard Recipe](https://docs.google.com/spreadsheets/d/1wloq6HJw5RQIvmeKcBn3xvE_917R6jF_K-btCHjsiIM/edit#gid=)

- [SiO2 \[PECVD 1\] Current Process Control Data](https://docs.google.com/spreadsheets/d/1fTDNXxpf4tgNYLIEs_jvehG1KvtXqqTRDBI7sHNAVvo/edit#gid=0)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [SiO2 \[PECVD 1\] Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiO2_deposition_.28PECVD_.231.29) - Oct. 2021 and earlier

## SiN deposition (PECVD #1)

- [Si3N4 \[PECVD 1\] Standard Recipe](https://docs.google.com/spreadsheets/d/1DGU745SeunYz4sLs1LpGKbtOYX-tQyBHEvVYcMxHRKE/edit#gid=)
- [Si3N4 \[PECVD 1\] Current Process Control Data](https://docs.google.com/spreadsheets/d/1fTDNXxpf4tgNYLIEs_jvehG1KvtXqqTRDBI7sHNAVvo/edit#gid=98787450)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [Si3N4 \[PECVD 1\] Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiN_deposition_.28PECVD_.231.29) - Oct. 2021 and earlier

## Low Stress Si3N4 (PECVD#1)

- [Low Stress Si3N4 \[PECVD 1\] Standard Recipe](https://wiki.nanotech.ucsb.edu/wiki/images/4/4a/New_PECVD1-LS_SIN-Turner05recipe_2014_LS_SIN_recipe.pdf)
- [Low Stress Si3N4 \[PECVD 1\] Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#Low-Stress_SiN_-_LS-SiN_.28PECVD.231.29) - 2021-10 and earlier

[![plot of SiN stress and Refractive Index vs. N2 flow.](https://wiki.nanofab.ucsb.edu/w/images/thumb/6/63/PECVD1_SiN_Stress_vs._N2_plot.jpg/414px-PECVD1_SiN_Stress_vs._N2_plot.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:PECVD1_SiN_Stress_vs._N2_plot.jpg)

Example of Si3N4 modified stress via. varying N2 flow.  Refractive index is relatively constant (one outlier), and stress varies continuously from tensile to compressive.  ([Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') 2011, [Blumenthal Group](https://engineering.ucsb.edu/people/daniel-blumenthal))

## SiOxNy deposition (PECVD #1)

- [SiOxNy Standard Recipe](https://wiki.nanotech.ucsb.edu/wiki/images/2/24/New_PECVD1-LS_SION-recipe_2014_LS_SION_recipe.pdf)
- [SiOxNy Data 2014](https://docs.google.com/spreadsheets/d/1rixyzAAq6q08M5OwvZiDVoh3K8B566XKM-UZAQIAnsg/edit#gid=sharing) - _Lists film data, such as dep rate, stress, particle count, refractive index etc._
- [SiOxNy1000A Thickness uniformity 2014](https://docs.google.com/spreadsheet/ccc?key=0AnwBU1s4JQo2dEttR2JSTkRoamR0SUZ4bE5QUW9uS2c&usp=sharing)

## Standard Cleaning Procedure (PECVD #1)

The cleaning procedure is very important in order to have consistent result on this tool and also to keep particulate count low. After each deposition you should clean the tool following instructions carefully.

The clean is done in two steps:

1. **Wet cleaning** (start cleaning by using a cleanroom wipe sprayed with DI. Wipe chamber sidewalls with it. Finish cleaning by using the cleanroom wipe sprayed with IPA. )
2. Load the recipe for plasma cleaning "_**CF4/O2 Clean**_" (run the recipe and it will pop-up asking for the cleaning time). Follow instructions regarding a required time for cleaning.

Film Dep'd | Cleaning Time
SiO2 | 1 min clean for every 1 min dep
Si3N4 | 1 min clean for every 7 min dep
SiOxNy | Same as SiO2
a-Si | Same time as Si3N4

### [Standard Cleaning Recipe (PECVD#1): "CF4/O2 Clean"](https://wiki.nanotech.ucsb.edu/w/images/7/72/PECVD1-cleaning.png)

Click the above link for a screenshot of the standard cleaning recipe, for which you will enter a custom time. The recipe is set up so that **it will pop up a window for the cleaning time** upon running the recipe - you do not need to edit the recipe before running it.

# [PECVD 2 (Advanced Vacuum)](https://wiki.nanofab.ucsb.edu/wiki/PECVD_2_(Advanced_Vacuum) 'PECVD 2 (Advanced Vacuum)')

### [PECVD 2 Process Control Plots](https://docs.google.com/spreadsheets/d/1iSW1eAAg824y9PYYLG9aiaw53PEJ-f9ofylpVlCDq9Y/edit#gid=272916741) - Plots of all process control data

## SiO2 deposition (PECVD #2)

- [SiO2 \[PECVD 2\] New Standard Recipe](https://docs.google.com/spreadsheets/d/1cYK-k669vf8YO2q2YCGa3gTdaDI3I3M-a9KR5RDlZWY/edit#gid=) - "_STD SiO2 v2_"
 - [SiO2 \[PECVD 2\] Old Standard Recipe](https://docs.google.com/spreadsheets/d/1wCEcFj6ZMHR4QifngLXwz6dqbyf8hsVKu7bQbMS6EoA/edit#gid=) - "_STD SiO2_"
- [SiO2 \[PECVD 2\] Current Process Control Data](https://docs.google.com/spreadsheets/d/1iSW1eAAg824y9PYYLG9aiaw53PEJ-f9ofylpVlCDq9Y/edit#gid=1313651154)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.
- [SiO2 \[PECVD 2\] Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiO2_deposition_.28PECVD_.232.29) - Before Oct. 2021

- SiO2 deposition rate at 150C is 35nm/min

## SiN deposition (PECVD #2)

- [Si3N4 \[PECVD 2\] New Standard Recipe](https://docs.google.com/spreadsheets/d/1JBXEfRGemFJK81RkHfxS0cTucb3viUL7hMGzmKRD5uU/edit#gid=) - "_STD Si3N4 v3_"
 - [Si3N4 \[PECVD 2\] Old Standard Recipe](https://docs.google.com/spreadsheets/d/1KS4HfhUJyYVep4H6CRAKpMRP5TA31F0qD-obQkKRnEI/edit#gid=) - "_Nitride2_"
- [Si3N4 \[PECVD 2\] Current Process Control Data](https://docs.google.com/spreadsheets/d/1iSW1eAAg824y9PYYLG9aiaw53PEJ-f9ofylpVlCDq9Y/edit#gid=773875841)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.
- [Si3N4 \[PECVD 2\] Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiN_deposition_.28PECVD_.232.29) - Before Oct. 2021

## Low-Stress SiN deposition (PECVD #2)

_Low-Stress Silicon Nitride, Si3N4 (< ±100 MPa)_

- [Low Stress Si3N4 \[PECVD 2\] New Standard Recipe](https://docs.google.com/spreadsheets/d/19VQ6ytYbZ5SsAiXzgWqwlyJUqgjWb8x_eyv7L8DvtwM/edit#gid=) - "_STD LS-Si3N4 v4_"

- - [Low Stress Si3N4 \[PECVD 2\] Old Standard Recipe](https://docs.google.com/spreadsheets/d/1DzzI7aE61R7c6gyk6cGBdm9FtGrApiNJ4AL90ll2C8k/edit#gid=) - " _Old LSNitride2 recipe_ "

- [Low Stress Si3N4 \[PECVD 2\] Current Process Control Data](https://docs.google.com/spreadsheets/d/1iSW1eAAg824y9PYYLG9aiaw53PEJ-f9ofylpVlCDq9Y/edit#gid=584923738)
- [Plots of Low-Stress Si3N4 Process Control Data](https://docs.google.com/spreadsheets/d/1iSW1eAAg824y9PYYLG9aiaw53PEJ-f9ofylpVlCDq9Y/edit#gid=203400760)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.
- [Low Stress Si3N4 \[PECVD 2\] Historical Data - Before Oct. 2021](https://wiki.nanofab.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#Low-Stress_SiN_deposition_.28PECVD_.232.29 'Old Deposition Data - 2021-12-15')

 _Old Versions of the recipe:_

 _[LS Nitride2 Standard Recipe 2014-5/9/2018](https://wiki.nanotech.ucsb.edu/wiki/images/a/a5/New_AdvPECVD-LS_Nitride2_300C_standard_recipe_LS_Nitride2_standard_recipe.pdf)_

 _[STD LSNitride2 5/9/2018](https://wiki.nanotech.ucsb.edu/wiki/images/0/01/STD_LSNitride2_5-9-18.pdf)_

### Low-Stress SiN 3xTime (PECVD #2)

_This Low-Stress SiN recipe is more stable over time (months), because each step is 3x longer (so each compressive/tensile layer is thicker), making it less susceptible to RF ignition delays as the grounding strap is etched over time. – 2024-09 [Demis](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') & [Biljana](https://wiki.nanofab.ucsb.edu/wiki/Biljana_Stamenic 'Biljana Stamenic')_

- Recipe: "_[STD LS-Si3N4 3xTime v1](https://docs.google.com/spreadsheets/d/1OQp_sux5YEgpcyH3sf0JCwTOhvoi_LSYKOUMRR4Umh4?usp=drive_fs)"_
- [Process Control Data](https://docs.google.com/spreadsheets/d/15aKkk-fIojIDgQfsVlB3lhex-U3Q0edVdNCkzoGBo1Q/edit?usp=sharing): Lists film data, such as dep rate, stress, particle count, refractive index etc.
- [Process Control Charts/Plots](https://docs.google.com/spreadsheets/d/15aKkk-fIojIDgQfsVlB3lhex-U3Q0edVdNCkzoGBo1Q/edit?gid=974005628#gid=974005628): Calibration control limits versus date

## Amorphous-Si deposition (PECVD #2)

- [a-Si Recipe and Dep process](https://wiki.nanofab.ucsb.edu/wiki/PECVD-2_-_a-Si_Recipe_and_Dep_process_(2025) 'PECVD-2 - a-Si Recipe and Dep process (2025)') 2025-11
 - _Developed by Ryan Hersey & Skyler Palatnik, Group of Prof. Max Millar-Blanchaer_
- [Amorphous Si Deposition Recipe](https://wiki.nanotech.ucsb.edu/wiki/images/9/9d/03-Amorphous-Si-PECVD-2.pdf) (2013-09, Ning Cao)
- [Amorphous Si Film - Characterization and Stress](https://wiki.nanotech.ucsb.edu/wiki/images/0/09/ASi_deposition_and_film_stress_using_AV_dep_tool.pdf) - DOE/recipe variations

## Standard Cleaning Procedure (PECVD #2)

The cleaning procedure is very important in order to have consistent result on this tool and also to keep particulate count low. After each deposition you should clean the tool following instructions carefully. The clean is done in two steps:

1. If > 29min (season+dep. time) Wet cleaning: Start cleaning by using a cleanroom wipe sprayed with DI. Wipe upper chamber sidewalls with it. Finish cleaning by using the cleanroom wipe sprayed with IPA & wiping again. Do not clean shower-head!
2. Load the recipe for cleaning "STD CF4/O2 Clean" (edit the recipe and change ONLY time of cleaning). Follow instructions regarding required time for cleaning.

### [Standard Clean Recipe (PECVD#2): "STD CF4/O2 Clean"](https://wiki.nanofab.ucsb.edu/wiki/File:STD_CF4-O2_Clean_PECVD2.jpg)

Click the above link for a screenshot of the standard cleaning recipe, for which you will enter a custom time. The recipe is set up so that it will pop up a window for the cleaning time upon running the recipe - you do not need to edit the recipe before running it.

**Clean Times (PECVD#2**)

| Film Deposited | Cleaning Time (Dry) |
| --- | --- |
| SiO2 | 1min. clean for every 1min. deposition |
| Si3N4 | 1min. clean for every 7min. of deposition |
| a-Si | 2 min clean for every 1min of deposition |
| a-Si (max 60min dep before breaking it up and cleaning the chamber) | Wet Clean the Upper Lid/Chamber DI water then Isopropyl Alcohol on chamber wall & portholes |
| Other films:(max 60min long dep. in one single run) | If > 29min total dep time (Season + Dep)<br>Wet Clean the Upper Lid/Chamber<br>DI water then Isopropyl Alcohol on chamber wall & portholes |

# [ICP-PECVD (Unaxis VLR)](https://wiki.nanofab.ucsb.edu/wiki/ICP-PECVD_(Unaxis_VLR) 'ICP-PECVD (Unaxis VLR)')

```
2020-02: New recipes have been characterized for low particulate count and repeatability.  Only staff-supplied recipes are allowed in the tool. Please follow the new procedures to ensure low particle counts in the chamber.
```

```
The system currently has Deuterated Silane (SiD4) installed - identical to the regular Silicon precursor SiH4, except that it significantly lowers optical absorption in the near-infrared due to shifted molecular vibrations/molecular weights. This gas is more expensive and thus more applicable to optical application than to general-purpose SiN films.
```

## Process Control Data (Unaxis ICP-PECVD)

_Regularly-run depositions and measurements of film properties over time - executed by [NanoFab Interns](https://nanofab.ucsb.edu/workforce)._

- [ICP-PECVD Process Control Plots](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=417334948https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=417334948) - _Plots of all Process Control data_
- [Low Deposition Rate SiO2](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=0)
- [High Deposition Rate SiO2](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1459210138)
- [Si3N4](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1670372499)
- [Low Stress Si3N4](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1517031044)

## Low Deposition Rate SiO2 \[ICP-PECVD\]

- [Low Deposition Rate SiO2 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/1mobnAIH70a9eFbCkMnza2WfpI2uRUWtLlz0cLK1Ljuo/edit?gid=1554182668#gid=1554182668) - "_SiO2 LDR250C-new May 2024_

- [Low Deposition Rate SiO2 \[ICP-PECVD\] - Process Control Data](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=0)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [Low Deposition Rate SiO2 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/17ft9jrHcCFCp2830RsLwQq5lHuupWATXT91SreG8WYY/edit#gid=143856038) - "_SiO2 LDR250C - replaced on May 2024_"
- [Old Recipe](https://docs.google.com/spreadsheets/d/1wocoCPOOEDQcZbXJJNaZs1sr9dXBZpn1wUyglL8IQrI/edit#gid=1199123007) - 2019

- [Low Deposition Rate SiO2 \[ICP-PECVD\] - Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiO2_LDR_250C_Deposition_.28Unaxis_VLR.29) - before Oct. 2021

## High Deposition Rate SiO2 \[ICP-PECVD\]

- [High Deposition Rate SiO2 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/1x0mB4ySSUfEAfRehAx7k_k3BJuTMczaRxQgxsTAFfo4/edit?gid=744785272#gid=744785272) - "_SiO2 HDR250C-new May 2024_"
- [High Deposition Rate SiO2 \[ICP-PECVD\] - Current Process Control Data](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1459210138)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [High Deposition Rate SiO2 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/13KUlUujEWSLOH54Ibd52YNJPZcAc7ELShI2RAqM6H-Y/edit#gid=117484667) - "_SiO2 HDR250C-replace on May 2024_"
- [Old Recipe](https://docs.google.com/spreadsheets/d/1OxHi5r9ifNvF8ODpIk6aoRevb4RdbbykwPVMm1g-yi4/edit#gid=1199123007) - 2019
- [High Deposition Rate SiO2 \[ICP-PECVD\] - Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiO2_HDR_250C_Deposition_.28Unaxis_VLR.29)

## Gap-Fill SiO2 \[ICP-PECVD\]

_Recipe designed by [Warren Jin](https://scholar.google.com/citations?user=kur3-cEAAAAJ&hl=en&oi=ao), please consider our [publication policy](https://wiki.nanotech.ucsb.edu/wiki/Frequently_Asked_Questions#Publications_acknowledging_the_Nanofab) if you publish using this recipe._

```
NOTE: Please contact tool supervisor before running this recipe - this recipe must often be scheduled to prevent excessive chamber maintenance.
```

Able to effectively fill ~1:1 and ~1:2 aspect ratio gaps in Silicon and Glass structures (eg. waveguides/optical gratings) with void-free filling.

The recipe uses a high 400W RF Bias to reduce buildup on corners that causes voids during growth.

- Category = `SiO2 GapFill - Std.`
- FLOW: `SiO2 GapFill 250C`
 - Will run the sequence `SiO2 GapFill 250C 450W`. Do not change this!
- STEP (edit TIME only): `SiO2 GapFill 250C`
- Deposition rate = 99.968nm/min \[9/20/23\]

## Si3N4 \[ICP-PECVD\]

- [Si3N4 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/18nE-iTLLH4QIq3wadHVgjVuZ215o9xUz_aCX2WDdges/edit?gid=638997025#gid=638997025) - "_SiN 250C-new May 2024_"

- [Si3N4 \[ICP-PECVD\] - Current Process Control Data](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1670372499)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [Si3N4 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/1Np5uJ1bw81MxHlDD0qs5Jh_hj7nCSznQTsSEELlT414/edit?usp=sharing) - "_SiN 250C- replaced on May 2024_"

- [Old Recipe](https://docs.google.com/spreadsheets/d/1VrgS0cB2OcdZVTCnDAesgQCLRaAgEB_Iajc_OrhXOo0/edit#gid=1199123007) - 2019
- [Si3N4 \[ICP-PECVD\] - Historical Data](https://wiki.nanotech.ucsb.edu/wiki/Old_Deposition_Data_-_2021-12-15#SiN_250C_deposition_.28Unaxis_VLR.29) - before Oct. 2021

## Low Stress Si3N4 \[ICP-PECVD\]

- [Low Stress Si3N4 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/1xchMuXlPABSKcW-rMau8B-cw_jnJnwI9qpXqDLUQ8sU/edit?gid=1239658204#gid=1239658204) - "_SiN Low Stress 250C-new May 2024_"
- [Low Stress Si3N4 \[ICP-PECVD\] - Current Process Control Data](https://docs.google.com/spreadsheets/d/1CuDMKFTTzGLL6CP-FEI_9cOnUaIw-432ppDFssB59wY/edit#gid=1517031044)
 - Lists film data, such as dep rate, stress, particle count, refractive index etc.

### Old Data

- [Low Stress Si3N4 \[ICP-PECVD\] - Standard Recipe](https://docs.google.com/spreadsheets/d/1JuQlCU-mozIUJx9z9aQdisIJyFhv1r9AWI8EWeOnsPo/edit#gid=82816489) - "_SiN Low Stress 250C - replaced on May 2024_"
- [Old Recipe](https://docs.google.com/spreadsheets/d/1i2mE2K12EEulnCbO9KuU9PCcvHAmcGxTIXUF8x4IOWk/edit#gid=1199123007) - 2019

## Standard Seasoning Procedure \[ICP-PECVD\]

You must edit the seasoning recipes (SiO2 Seasoning - Std, SiN seasoning - Std). You are allowed to change only seasoning time \[time needed to coat chamber walls with ~200nm of film\]. Seasoning recipes:

- [SiO2 seasoning - Std](https://docs.google.com/spreadsheets/d/1S01xgtxFEJ4q7GLHfo-96yYKxer8nGlB/edit?gid=1944526099#gid=1944526099)
- [SiN seasoning - Std](https://docs.google.com/spreadsheets/d/1S3BFJIn9oAq2bxg6PDe9RY_6Fvkc36ki/edit?gid=1218243940#gid=1218243940)

## Standard Cleaning Procedure \[ICP-PECVD\]

You must edit the Post-Dep Clean recipe to correspond to your deposited thickness and material. See the [Operating Procedure on the Unaxis Tool Page](https://wiki.nanofab.ucsb.edu/wiki/ICP-PECVD_(Unaxis_VLR)#Documentation 'ICP-PECVD (Unaxis VLR)') for details.

- SiNx etches at 20nm/min
- SiO2 etches at 40nm/min

### Standard Clean Recipe

- [Post Deposition Clean 250C](https://docs.google.com/spreadsheets/d/1S3DzvJJahNTwGXsn0GDyg2FiourGffiy/edit?gid=2021404224#gid=2021404224)

## General Recipe Notes (Unaxis VLR ICP-PECVD)

- RF1 = Bias
- RF2 = ICP Power
- All recipes start with an Argon pre-clean with 0W bias (gentle), to improve adhesion/nucleation.
- Maximum SiO2 Dep. thickness allowed: 800nm
 - Above this thickness, you must run a chamber clean/season before depositing more onto your product wafer.

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=PECVD\_Recipes&oldid=163564](https://wiki.nanofab.ucsb.edu/w/index.php?title=PECVD_Recipes&oldid=163564)"

[Category](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Recipes](https://wiki.nanofab.ucsb.edu/wiki/Category:Recipes 'Category:Recipes')