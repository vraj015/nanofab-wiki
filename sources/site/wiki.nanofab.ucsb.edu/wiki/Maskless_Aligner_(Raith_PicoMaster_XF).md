# Source: https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_(Raith_PicoMaster_XF)

# Maskless Aligner (Raith PicoMaster XF)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_(Raith_PicoMaster_XF)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_(Raith_PicoMaster_XF)#searchInput)

| 
| Maskless Aligner (Raith PicoMaster XF) |
| --- |
| 
| 
[File:XYZ.jpg](https://wiki.nanofab.ucsb.edu/w/index.php?title=Special:Upload&wpDestFile=XYZ.jpg 'File:XYZ.jpg')

 |
| --- |

 |
| 

| Location | Bay 6 |
| --- | --- |
| Tool Type | [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography') |
| Manufacturer | ? |
| Model | ? |
| Description | Direct-Write (Maskless) I-Line Photolithography |
| 
---

 |
| Primary Supervisor | [Biljana Stamenic](https://wiki.nanofab.ucsb.edu/wiki/Biljana_Stamenic 'Biljana Stamenic') |
| (805) 893-4002 |
| [biljana@ece.ucsb.edu](mailto:biljana@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Lee Sawyer](https://wiki.nanofab.ucsb.edu/wiki/Lee_Sawyer 'Lee Sawyer') |
| 

---

 |
| Materials | I-Line Photoresists |
| Recipes | |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=?) |

 |

 |
| --- |

| 
| [Instructions + Procedures](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_(Raith_PicoMaster_XF)#Operating_Procedures) |
| --- |

---

 |
| --- |
| 

| [Sign Up](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=?) |
| --- |

 |
| 

| [Get Trained](https://wiki.nanofab.ucsb.edu/w/index.php?title=%3F&action=edit&redlink=1 '? (page does not exist)') |
| --- |

 |
| 

| [Maintenance Messages](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/view-tool-reports.cgi?tool_ID=?) |
| --- |

 |
| 

| [Report Issue](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/report-tool-issue.cgi?tool_ID=?) |
| --- |

 |

| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c8/UnderConstruction.jpg/150px-UnderConstruction.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:UnderConstruction.jpg)

<br>**Work In Progress** 
_This article is still under construction. It may contain factual errors. Content is subject to change._ |
| --- |

## About

The MLA150 allows for arbitrary direct-write patterning of I-Line photoresists from an uploaded CAD drawing/file (GDS, DXF, CIF etc.). The system uses a [digital micromirror device](https://en.wikipedia.org/wiki/Digital_micromirror_device) ("DMD", an array of MEMS mirrors) for patterning the exposure light-field, to programmatically expose digitized patterns directly onto the sample - no glass photomasks/reticles are required.

Depending on the exposure options and write area, the MLA is able to expose a 100mm wafer in about 30min, and achieves minimum features sizes around 0.5µm, with overlay/alignment accuracy better than 200nm.

The system has a continuous, automatic autofocus, using optical and pneumatic detection of the substrate surface.

The software allows for custom drawings and alignment marks to be exposed onto any feature located on the microscope.

Greyscale lithography allows for photoresist profiles with repeatable slanted or tapered structures, via an 8-bit greyscale bitmap or layer-structured DXF file. See the [Greyscale Limitations page](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Troubleshooting#Greyscale_Lithography_Limitations 'MLA150 - Troubleshooting') for more info.

The high-aspect ratio (variable/long focal length) option enables vertical sidewalls on very thick (~100µm) photoresists.

[![Schematic of spatial light modulator exposure technique.](https://wiki.nanofab.ucsb.edu/w/images/thumb/a/a4/MLA150_Spatial_Light_Modulator_Description.png/550px-MLA150_Spatial_Light_Modulator_Description.png)](https://wiki.nanofab.ucsb.edu/wiki/File:MLA150_Spatial_Light_Modulator_Description.png)

Exposure method using a spatial light modulator, continuously moving stage and continuous autofocus. See [HIMT](https://heidelberg-instruments.com/key-features/maskless-laser-lithography/) for more info.

## Detailed Specifications

| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c8/UnderConstruction.jpg/150px-UnderConstruction.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:UnderConstruction.jpg)

<br>**Work In Progress** 
_This article is still under construction. It may contain factual errors. Content is subject to change._ |
| --- |

- Maximum Writeable Area: 150 x 150mm
- Substrate size: 9-inch square or 200mm round down to 5-mm pieces
 - _Contact staff for pieces < 5 mm._
- Wafer / substrate thickness: Max. 9mm / Min. 0.1mm
- Exposure optics:
 - [Digital micromirror device (DMD)](https://en.wikipedia.org/wiki/Digital_micromirror_device)
 - Laser #1: 375nm
 - Laser #2: 405nm
 - Lens NA = 0.95
- Alignment Accuracy: Global ≤ 500nm; Local ("Field") ≤ 250nm
- Linewidth variation: ≤100nm (relevant to stitched exposure fields)
- Minimum Features: ~0.40µm line/space demonstrated with 0.5µm-thick PR. Requires additional effort. ≥1µm is relatively straightforward.
- Write Grid (Address Unit):
 - High Quality Mode (std.): 40nm
 - Fast Mode: 100nm

- Additional manufacturer options:
 - High-resolution option (Write Mode 1)
 - Extended Focus Range
 - Variable Focal Depth
 - Optical (laser) Autofocus in addition to std. Pneumatic Autofocus
 - Greyscale Mode
 - (No backside alignment)

## Operating Procedures

| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c8/UnderConstruction.jpg/150px-UnderConstruction.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:UnderConstruction.jpg)

<br>**Work In Progress** 
_This article is still under construction. It may contain factual errors. Content is subject to change._ |
| --- |

### Standard Operating Procedures

- [MLA150 - Standard Operating Procedure](https://wiki.nanofab.ucsb.edu/w/images/7/7b/MLA150_SOP_Rev_N_%28LS%29.pdf) - updated Nov 15th 2024
 - _Includes File-upload procedure, CAD Conversion, Exposure and Alignment._
 - User manuals _are available at the tool and on the tool's computer._
- [MLA150 Quick Start Guide \*\*Experienced Users Only\*\*](https://wiki.nanofab.ucsb.edu/w/images/9/95/MLA150_Quick_Start_Rev_B.pdf)
- [Substrate Templates](https://wiki.nanotech.ucsb.edu/w/images/4/48/MLA150_Substrate_Template_Rules.pdf) have been updated, reflecting allowed sample sizes for each focus mode.

### Video Training

- [**Video Training for MLA150**](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5813cf18-37cb-48f1-aee6-acd50055c65e)
 - _Bookmarks in the video can point you to specific solutions/procedures._
 - **UPDATES to the Video Training**: _please review the addendums below:_
 - New software has been installed, the **[SOP](https://wiki.nanotech.ucsb.edu/w/images/e/ec/MLA150_SOP_Rev_L_%28LS%29.docx.pdf)** shows the newer menu options.
 - CRITICAL: There are now TWO locations on which you must choose "Optical Autofocus". Failure to do so can result in system damage.
 - [Substrate Templates](https://wiki.nanotech.ucsb.edu/w/images/4/48/MLA150_Substrate_Template_Rules.pdf) have been updated, which are currently not reflected in the video.
 - Numerous solved issues have been added to the [**Troubleshooting page**](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Troubleshooting 'MLA150 - Troubleshooting').

### Special Procedures

- [Calibrating your Process with a Focus-Exposure Matrix (FEM)](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix') - called _"Series"_ mode on the MLA
- [Large Image Patterning](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Large_Image_GDS_Generation 'MLA150 - Large Image GDS Generation') - one way to generate a GDS file out of an arbitrary image (eg. JPG, BMP, PNG etc.)

### [Troubleshooting & Known Bugs](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Troubleshooting 'MLA150 - Troubleshooting')

- _See the above page for troubleshooting/recovery info and workarounds to known bugs._
- Double-side polished transparent substrates can sometimes produce difficulties, due to the exposure light reflecting from the wafer underside. Many users have found ways to make them work properly - contact [staff](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') if you need help with this.

### Training Procedure

To get authorized on this tool:

1. please study the training videos here: **[Heidelberg MLA150 Training Video](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5813cf18-37cb-48f1-aee6-acd50055c65e)**
2. "shadow" experienced users in your group, if you have any, and
3. when you are ready, click this button to request training:

| [Request Training](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/request-training.cgi?tool_ID=32) |
| --- |

## Design Info - CAD layout

- [Design Guidelines + Tips](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Design_Guidelines 'MLA150 - Design Guidelines') - _Important info for designing your CAD files, alignment marks etc._
- [CAD Files and Templates](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_CAD_Files_and_Templates 'MLA150 - CAD Files and Templates') - _example CAD designs and useful CAD structures._

## Recipes

| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c8/UnderConstruction.jpg/150px-UnderConstruction.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:UnderConstruction.jpg)

<br>**Work In Progress** 
_This article is still under construction. It may contain factual errors. Content is subject to change._ |
| --- |

- **Recipes > Lithography >** **[Maskless Aligner MLA150](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_Recipes#Maskless_Aligner_.28Heidelberg_MLA150.29 'Maskless Aligner Recipes')**
 - _Starting recipes for various I-Line photoresists_

### Calibrate your own Litho process

- Use **Series** mode exposure for doing an FEM ("Focus-Exposure Matrix") on the MLA150.
- [Lithography Calibration - Analyzing a Focus-Exposure Matrix](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix') - how to analyze an FEM for repeatable processes

Litho. recipes for all our photolith. tools can be found on the [Photolithography Recipes](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes#Photolithography_Recipes 'Lithography Recipes') page.

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Maskless\_Aligner\_(Raith\_PicoMaster\_XF)&oldid=163874](https://wiki.nanofab.ucsb.edu/w/index.php?title=Maskless_Aligner_(Raith_PicoMaster_XF)&oldid=163874)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Pages with broken file links](https://wiki.nanofab.ucsb.edu/w/index.php?title=Category:Pages_with_broken_file_links&action=edit&redlink=1 'Category:Pages with broken file links (page does not exist)')
- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography')
- [WIP](https://wiki.nanofab.ucsb.edu/wiki/Category:WIP 'Category:WIP')