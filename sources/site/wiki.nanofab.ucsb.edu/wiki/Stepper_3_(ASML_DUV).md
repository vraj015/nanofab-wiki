# Source: https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)

# Stepper 3 (ASML DUV)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#searchInput)

| 
| Stepper 3 (ASML DUV) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/1/1f/ASML.jpg/300px-ASML.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML.jpg)

 |
| --- |

 |
| 

| Location | Bay 7 |
| --- | --- |
| Tool Type | [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography') |
| Manufacturer | [ASML](http://www.asml.com) |
| Model | PAS 5500/300 |
| Description | Deep-UV Stepper Photolithography |
| 
---

 |
| Primary Supervisor | [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') |
| (805) 893-5934 |
| [demis@ucsb.edu](mailto:demis@ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Bill Millerski](https://wiki.nanofab.ucsb.edu/wiki/Bill_Millerski 'Bill Millerski') |
| 

---

 |
| Recipes | **[Lithography Recipes](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes 'Lithography Recipes')** |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=51) |

 |

 |
| --- |

| 
| [Instructions + Procedures](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Operating_Procedures) |
| --- |

 |
| --- |
| 

| [Process Control Data](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Process_Control_Data) |
| --- |

---

 |
| 

| [Sign Up](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=51) |
| --- |

 |
| 

| [Get Trained](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Training_Procedure) |
| --- |

 |
| 

| [Maintenance Messages](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/view-tool-reports.cgi?tool_ID=51) |
| --- |

 |
| 

| [Report Issue](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/report-tool-issue.cgi?tool_ID=51) |
| --- |

 |

## About

### General Capabilities/Overview

The ASML 5500 stepper is a 248nm (KrF) DUV stepper for imaging dense features down to below 200nm and isolated line structures down to below 150nm (with effort). 300nm+ features are relatively "easy" to resolve. Layer-to-layer overlay accuracy is better than 30nm.

The system is configured for 4” wafers. The system is designed for high throughput, so shooting multiple 4" wafers is extremely fast, typically minutes per wafer, but any size other than 4-inch is difficult to work with (see below for more info). Additionally, exposure jobs are highly programmable, allowing for very flexible exposures of multiple aligned patterns from multiple masks/reticles in a single session, allowing for process optimization of large vs. small features in a single lithography.

The full field useable exposure area is limited to the intersection of a 31mm diameter circle and a rectangle of dimensions 22mm x 27mm. Users have stitched multiple photomasks together with success. See the [Mask Making Guidelines page](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Mask_Design_and_CAD_files) for more info on exposure field sizes and how to order your mask plates.

#### Stepper Tutorial

If you are not familiar with how Stepper Litho is different from our lithography methods, please review this short tutorial:

[**Stepper Reticle Layout vs Wafer Layout (Demis D. John)**](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf) - Explains the following:

- That a Stepper mask layout is very different than other litho systems.
- That a Stepper mask can have _many_ designs, and flexibly pattern the wafer with combos of designs.

[**Stepper Reticle Layout (Advanced) - Complex Experiments and Variations**](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Reticle_Layout_(Advanced)_-_Complex_Experiments_and_Variations 'Stepper Reticle Layout (Advanced) - Complex Experiments and Variations')

- If you need many design variations on your wafer, this is an efficient way to utilize stepper reticles.

### Photoresists Available

_See [PhotoLith. Recipes](https://wiki.nanotech.ucsb.edu/w/index.php?title=Lithography_Recipes#Photolithography_Recipes) for full process info & links to PR datasheets._

- UV210-0.3 - Positive: 300nm nominal thickness
- UV6-0.8 - Positive: 800nm nominal thickness
- UV26-2.5 - Positive: 2.5um nominal thickness
- UVN2300-0.5 - Negative: 500nm nominal thickness

- DUV42P-6/DS-K101 - Bottom Anti-Reflective Coatings “BARC”
- PMGI/LOL1000/LOL2000 - Underlayers

AZ300MIF Developer for all processes

Many of these DUV PR's are also able to be exposed with [EBL](https://wiki.nanofab.ucsb.edu/wiki/E-Beam_Lithography_System_(JEOL_JBX-6300FS) 'E-Beam Lithography System (JEOL JBX-6300FS)').

### Part Size Limits

With staff support, mounted pieces down to 14mm in size can be exposed using a 4” wafer as a carrier. Flatness will typically be worse in this situation, so small <<500nm features will usually have bad uniformity across the mounted part due to focus variations. Edge bead on irregular pieces (eg. quarter-wafers/squares) will significantly reduce yield/uniformity.

Multi-layer Alignment on mounted parts is particularly difficult, requiring either semi-permanent mounting to the carrier (eg. BCB, SU8 etc.) or significant difficulty/effort to re-align the part to the carrier wafer on each lithography (≤100µm re-mounting accuracy needed).

At this time the maximum wafer size is 4” (100mm) wafers with SEMI standard wafer flat (not Notch).

### Service Provider

- [ASML](http://www.asml.com) - ASML performs quarterly periodic maintenance and provides on-demand support.

## Process Information

- [**Process Recipes Page**](https://wiki.nanotech.ucsb.edu/w/index.php?title=Lithography_Recipes#Photolithography_Recipes) **\> "Stepper 3"** - _Established recipes and corresponding linewidths, photoresists etc._
- Sample size: 100 mm wafers with SEMI std. major flat
 - _Piece-parts process is possible but difficult - contact supervisor for info_
- Alignment Accuracy: < 50 nm
- Minimum Feature Size: ≤150 nm isolated lines, ≤200 nm dense patterns
 - _To achieve ≤200nm features with high uniformity, we recommend wafers with total thickness variation (TTV) ≤5µm, and designing your CAD with a smaller Image Size for the high-res. feature_.
- Wafer Thickness: Minimum ≈ 200µm, Maximum ≈ 1.1 mm
- Maximum Dose: ~100mJ
 - _Non-chemically amplified EBL resists are not permissible due to this limit._

### Maximum Wafer Bow

Measured over 90mm on the [Tencor Flexus](https://wiki.nanofab.ucsb.edu/wiki/Film_Stress_(Tencor_Flexus) 'Film Stress (Tencor Flexus)')

- **Do not run wafers with bow values higher than the following values**, contact supervisor for advice if needed.
- Silicon wafers (~550µm thick): 100 µm will likely fail.
- Sapphire (less pliable), ≥60µm bow will intermittently fail - DO NOT RUN
 - This applies especially for GaN-on-Sapphire, which often have high wafer bow.
- _Near these values, and you may lose the wafer inside the machine due to wafer vacuum error - DO NOT RUN if unsure._
- _Substrate material and substrate thickness affect this limit - please contact [supervisor](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') for advice._
- You can **stress-compensate** wafers to reduce the wafer bow, eg. by depositing on the back side of the wafer. If your wafer is concave down, then depositing a _compressive_ film on the back will reduce its curvature. Coat the backside of the wafer with compressive PECVD SiO2 or [IBD SiN](https://wiki.nanofab.ucsb.edu/wiki/Sputtering_Recipes#Si3N4_deposition_.28IBD.29 'Sputtering Recipes'), or other compressive films for concave-down bow.

## Operating Procedures

```
All procedures are access-restricted only to authorized users with a UCSB NetID (YourNetID@ucsb.edu), by vendor request.
Please contact supervisor for access/training.
```

### [ASML Operating Procedures](https://drive.google.com/drive/folders/1U9-03qU2htQp_5x39LNq-mn5Q3vXXLDf?usp=drive_link)

- Access-restricted google drive folder of PAS 5500/300 operating procedures.

### [Troubleshooting & Error Recovery](https://docs.google.com/document/d/1T6Bc7A6YjxFyxMR9n35CCsmtJVRQen3m371Vd_Q9dlY/edit?usp=drive_link)

- common issues and fixes (access-restricted)

### [Calibrate Your Litho Process](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Calibrating_your_Lithography_Process)

See this section for the basics on how to do this: [Stepper 3 (ASML DUV) > Recipes > Calibrating your Lithography Process](https://wiki.nanofab.ucsb.edu/wiki/Stepper_3_(ASML_DUV)#Calibrating_your_Lithography_Process)

### [Stepper #3 Training/Reference Videos](https://docs.google.com/document/d/17jPek8P_SF1qRADS09ApoDgUiB_v0NFJsIVpkL-Kdag/edit#heading=h.fmorc9eu8hfz)

- The above linked videos provide bookmarked quick-reference to various tool procedures & programming.
 - _To access, you must log in with your UCSB NetID, formatted like_ MyNetID_@ucsb.edu_ _\- this is a Google login!_
 - _Please contact the [tool supervisor](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') if you need access._
 - [_**Trouble accessing?**_ _Please click here for tips._](https://wiki.nanofab.ucsb.edu/wiki/UCSB_NetID_Login_Troubleshooting 'UCSB NetID Login Troubleshooting')
 - _**You are NOT authorized** to use this tool until a tool supervisor authorizes you!_

### Training Procedure

To get access to this tool, please do the following:

1. Email the [supervisor](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') for access to the training materials. Please provide your UCSB NetID.
2. Study the [training videos](https://docs.google.com/document/d/17jPek8P_SF1qRADS09ApoDgUiB_v0NFJsIVpkL-Kdag/edit#heading=h.fmorc9eu8hfz).
 1. If you are a technician and will never program jobs, only Part 1 is necessary.
3. "Shadow" someone in your group who uses the machine, until you are completely comfortable with (1) wafer cleaning (critical), (2) reticle load/unload and (3) running a pre-made job.
4. When you are ready, request a hands-on check-off on SignupMonkey by clicking this button:

| [Request Training](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/request-training.cgi?tool_ID=51) |
| --- |

## Design Tools

### Mask Design and CAD files

- [**Stepper Mask-Making Guidelines**](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Mask-Making_Guidelines_(Generic)) - Info needed to design and order a reticle for our Stepper systems. This is minimal unrestricted info that is viewable without additional paperwork.
- **[ASML-specific Mask Making Guidelines (Private)](https://docs.google.com/document/d/1b9YT11RPsl-UlLvN74hrQvG01OcYDL16r6I5lPOlBEo/edit?usp=sharing)** - More detailed info to design and order a reticle for this specific ASML system.
 - _Access is restricted to trained users only by ASML's requirement - please contact [tool supervisor](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') for access._
- **Tutorial: [Stepper Reticle Layout vs Wafer Layout (Demis D. John)](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf)** _\-_ explains how Stepper mask layout is very different than other litho systems.
- **Tutorial: [Stepper Reticle Layout (Advanced) - Complex Experiments and Variations](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Reticle_Layout_(Advanced)_-_Complex_Experiments_and_Variations 'Stepper Reticle Layout (Advanced) - Complex Experiments and Variations')** - If you need many design variations on your wafer.

- See the [Calculators + Utilities > **CAD Files & Templates**](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Files_.26_Templates 'Calculators + Utilities') page for other useful CAD files, such as overlay verniers, vented fonts etc.

### [UCSB Photomasks Available](https://wiki.nanofab.ucsb.edu/wiki/ASML_Stepper_3_-_UCSB_Test_Reticles 'ASML Stepper 3 - UCSB Test Reticles')

- Click the above link to view our available masks & images
- Photomasks available with various patterns such as
 - Alignment Markers (contact, EBL)
 - Resolution Testing
 - Various line/space (0.150µm → 50µm),
 - Alignment markers modifications (dicing lane marks, rotated marks)
 - Full-field exposure,
 - 1mm boxes for LaserMonitor or Filmetrics/Dektak etc.

### Optical Proximity Correction (OPC): Going below the resolution limit

- [**OPC General information and detailed investigation of lateral DBR patterns**](https://drive.google.com/file/d/1Ivjq8_jd_1msA7Ap7ellArTZZ3soSLPe/view?usp=sharing) - Detailed info and investigation of OPC, use case examples, performance comparisons, how to order etc. By [Gopikrishana G. Meena](https://wiki.nanofab.ucsb.edu/wiki/Gopikrishnan_G_M 'Gopikrishnan G M').
- UCSB Nanofab users have access to order photomask plates with [OPC](https://en.wikipedia.org/wiki/Optical_proximity_correction) corrections applied to the patterns to enable accurate lithography on high-resolution structures, with a single photomask order.
- Model-based, "feed-forward" OPC - meaning you order only one photomask, no "feed-_back_", nor 2nd mask required.
- [Photronics Inc.](https://www.photronics.com/) - OPC corrected mask plate provider for UCSB Nanofab users.
 - Contact [Demis](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') for quotes.
 - Photronics Inc. is collaborating with the Nanofab to develop + provide OPC correction to UCSB researchers.
 - Photronics' team has built a model-based OPC correction for our system, which appears to work for multiple photoresists (UV6-positive and UVN-negative tested so far).
 - Current OPC rules are for: _Conventional (circular) Illumination / NA=0.57 / sigma=0.75_

| OPC Mask Correction | Positive Resist: UV6-0.8 - Lateral Waveguide Gratings with/without OPC on same photomask. Collaboration with photomask vendor [Photronics Inc.](https://www.photronics.com/) |
| --- | --- |
| [![](https://wiki.nanofab.ucsb.edu/w/images/thumb/0/0a/ASML_OPC_CAD.png/191px-ASML_OPC_CAD.png)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML_OPC_CAD.png) | [![](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/95/ASML_SEM_DBR_without_OPC.png/162px-ASML_SEM_DBR_without_OPC.png)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML_SEM_DBR_without_OPC.png) | [![](https://wiki.nanofab.ucsb.edu/w/images/thumb/5/56/ASML_SEM_DBR_With_OPC_.png/166px-ASML_SEM_DBR_With_OPC_.png)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML_SEM_DBR_With_OPC_.png) |
| OPC applies serifs to your patterns. | The _Best_ exposure without OPC corrections; **doesn't meet device criteria**. Would require ordering a 2nd mask to correct. | With OPC applied to the patterns, the **device criteria (length and spacing) are met on 1st mask rev**, and process window is possibly wider. |

| Negative PR: UVN30. ASML DUV with and without same MB-OPC, on the same photomask, applied to a Meta-optic. Fabricated by [Skyler Palatnik](https://scholar.google.com/citations?user=9xqXl7sAAAAJ&hl=en), [Prof. Max Millar-Blanchaer's group](https://web.physics.ucsb.edu/~maxmb/) in collaboration with photomask vendor [Photronics Inc.](https://www.photronics.com/) |
| --- |
| [![SEM image of Meta-optic center](https://wiki.nanofab.ucsb.edu/w/images/thumb/a/ac/ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_15mJOPC_3.png/300px-ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_15mJOPC_3.png)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_15mJOPC_3.png) | [![SEM of No-OPC meta-optic center](https://wiki.nanofab.ucsb.edu/w/images/thumb/b/b3/ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_23mJ_NO_OPC_1.png/300px-ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_23mJ_NO_OPC_1.png)](https://wiki.nanofab.ucsb.edu/wiki/File:ASML_OPC_-_Skyler_Palatnik_060224_PR_vtxHvP_23mJ_NO_OPC_1.png) |
| _**With OPC** applied to mask pattern. Squares and circles with small gaps+small posts are resolved in one exposure._ | _**Without OPC** (standard photomask process). No combination of focus/dose can achieve desired results - "best" result shown here._ |

### [JobCreator](https://wiki.nanofab.ucsb.edu/wiki/ASML_Stepper_3_-_Job_Creator 'ASML Stepper 3 - Job Creator'): Python Scripting

- Create ASML Job files using python. Click the above [link for more info](https://wiki.nanofab.ucsb.edu/wiki/ASML_Stepper_3_-_Job_Creator 'ASML Stepper 3 - Job Creator').

## Recipes

- **[Recipes > Lithography > Stepper Recipes > Stepper #3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_.28ASML_DUV.29 'Stepper Recipes')** - starting processes for various DUV photoresists, including Dose/Focus values.

### Calibrating your Lithography Process

To calibrate your own Litho processes, you will need to:

- Find a starter litho close to what you need here: [Recipes > Lithography > Stepper Recipes > Stepper #3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_.28ASML_DUV.29 'Stepper Recipes')
- [Run your own Focus Exposure Matrix with](https://docs.google.com/document/d/1_QIsYtew1uDlbUJCniApLz9_TYG2izwTxNpmoCbSuLI/edit?usp=drive_link) [this procedure](https://docs.google.com/document/d/1_QIsYtew1uDlbUJCniApLz9_TYG2izwTxNpmoCbSuLI/edit?usp=drive_link) (private) - shows how to do an FEM on the ASML software
- [Lithography Calibration - Analyzing a Focus-Exposure Matrix](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix') - how to analyze an FEM & choose the best process

## Process Control Data

- _The Process Group regularly measures the lithography Critical Dimension ("CD") and Wafer-stage Particulate Contamination for this tool, using a sensitive lithography process that will reveal small changes in Dose repeatability and wafer flatness._
- [**Data Table for CD Uniformity and Particulate Contamination**](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=0)
- [**Plots of CD Repeatability**](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=1804752281)

| 
[![ASML CD Calibration data - Screenshot of Table](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/cc/ASML_CD_Cals_-_Example_Table.jpg/300px-ASML_CD_Cals_-_Example_Table.jpg)](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=0)

_Example of Data Table with SEM's of 320nm features. [Click for full data table.](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=0)_

 | 

[![ASML CD Calibration Data - Screenshot of SPC Plot](https://wiki.nanofab.ucsb.edu/w/images/thumb/d/d1/ASML_CD_Cals_-_Example_Plot.jpg/300px-ASML_CD_Cals_-_Example_Plot.jpg)](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=1804752281)

_Example SPC Chart - Measured Critical Dimension "CD" versus Date._ _[Click for current charts.](https://docs.google.com/spreadsheets/d/1xW1TFH_QjPMWl9T1jiKzwmYe4B2wg7KY-nqOKUoXttI/edit#gid=1804752281)_

 |
| --- | --- |

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Stepper\_3\_(ASML\_DUV)&oldid=163667](https://wiki.nanofab.ucsb.edu/w/index.php?title=Stepper_3_(ASML_DUV)&oldid=163667)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography')