# Source: https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(AutoStep_200)

# Stepper 2 (AutoStep 200)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(AutoStep_200)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(AutoStep_200)#searchInput)

| 
| Stepper 2 (AutoStep 200) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/7/72/Stepper2.jpg/300px-Stepper2.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Stepper2.jpg)

 |
| --- |

 |
| 

| Location | Bay 6 |
| --- | --- |
| Tool Type | [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography') |
| Manufacturer | GCA |
| Description | GCA 200 I-Line Wafer Stepper |
| 
---

 |
| Primary Supervisor | [Biljana Stamenic](https://wiki.nanofab.ucsb.edu/wiki/Biljana_Stamenic 'Biljana Stamenic') |
| (805) 893-4002 |
| [biljana@ece.ucsb.edu](mailto:biljana@ece.ucsb.edu) |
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
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=38) |

 |

 |
| --- |

| 
| [Instructions + Procedures](https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(AutoStep_200)#Operating_Procedures) |
| --- |

---

 |
| --- |
| 

| [Sign Up](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=38) |
| --- |

 |
| 

| [Get Trained](https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(AutoStep_200)#Video_Training) |
| --- |

 |
| 

| [Maintenance Messages](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/view-tool-reports.cgi?tool_ID=38) |
| --- |

 |
| 

| [Report Issue](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/report-tool-issue.cgi?tool_ID=38) |
| --- |

 |

## About

Our GCA wafer stepper is an i-line (365 nm) step and repeat exposure tool for doing lithography that requires high resolution (≥500nm) and/or critical alignment (≥150nm).

The system has been modified to accept piece parts (down to smaller than 10mm x 10mm) up to 6” diameter wafers using manual wafer loading. The maximum square die size is 14.8 mm x 14.8 mm.

The system has an Olympus 2145 (N.A. = 0.45) lens that reduces the mask image by 5x and gives an ultimate resolution of better than 0.5 um in the center of the lens field. The system can easily produce 0.7 um isolated lines across the entire field. The Autostep200 system has 3-point wafer leveling to improve focus uniformity across the field. Autofocus is used to determine the sample surface relative to the lens, making the focus stable and repeatable for different thickness of wafer. The stages are controlled by stepper motors and laser interferometers.

Using the "global", manual alignment, better than 0.25 um alignment error is achievable. Using the DFAS "local" alignment system, alignment error better than 0.15 um is achieved. With the 1000 W Hg arc lamp, we get about 420 mW/cm² of i-line intensity at the wafer.

The system is computer controlled with the capability to program and save a wide variety of exposure jobs. We also have unlimited phone support for system problems through a service contract.

**Tutorial:** If you are not familiar with the differences between Contact Litho and Stepper Litho, please review this short tutorial: [Demis D. John - Stepper\_Reticle\_Layout\_vs\_Wafer\_Layout.pdf](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf)

- Explains how a Stepper mask can have _many_ designs, and flexibly pattern the wafer with combos of designs.

## Detailed Specifications

- Lens: Olympus 2145: NA = 0.45; Depth of field = 1.2 um for 0.6 um process
- Maximum die size: ~ 15 mm x 15 mm
- Maximum substrate thickness: we have various chucks with shims to allow different thicknesses - contact staff for info.
- Resolution: 400-450 nm for R&D; 700 nm over entire 15 mm x 15 mm field
- Registration tolerance: 0.25 µm global alignment; Max 0.15 µm local alignment (with care, you can achieve < 0.10 µm registration)
- Substrate size: ~ 10 x 10 mm up to 100 mm (150 mm possible, we don't provide the vacuum chuck for it).
- Computer programmable, recipes saved on hard disk
- Reticle alignment fiducials and global/local fiducials available - contact us for CAD files.
- Mask Plates: 5x5x0.090 inches, 5x reduction, typically Soda Lime Glass (Quartz is also acceptable), no pellicle.

## Process Information

### Photomask Info

- [Autostep 200 Mask Making Guidance](https://wiki.nanofab.ucsb.edu/wiki/Autostep_200_Mask_Making_Guidance 'Autostep 200 Mask Making Guidance') - _information on designing and ordering your photomasks for this system._

### Recipes

- [Photolitography Recipes](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_.28AutoStep_200.29)\*

### Photoresists

- The laboratory contains a variety of i-line compatible photoresists. See the [Photolith. Recipes Page](https://signupmonkey.ece.ucsb.edu/w/index.php?title=Lithography_Recipes#Photolithography_Recipes) for detailed processing info (bakes/spins/exposure does etc.). Basic photoresists include:
 - 955CM-0.9 for 0.7-1.0 um thick positive processes.
 - AZ5214E for 1.0 um thick image reversal (negative) process.
 - SPR955CM-1.8 for 1.5-2.0 um thick positive processes.
 - SPR220-3 for 2.5-5 um thick positive process.
 - SPR220-7 for >5 um thick positive processes.
 - AZnLOF5510 for <1.0um and AZnLOF 2020 for 1.5-3 um negative resist process.
 - Shipley LOL-2000 is also used as an underlayer for high resolution lift-off processes.

### CAD Files

- [Photomask Template: Dark-field (polygons/objects are clear) at 5x Magnification (GDS)](https://wiki.nanofab.ucsb.edu/w/images/c/c4/GCA_Stepper_MaskPlate_Master-DarkField_5x.gds 'GCA Stepper MaskPlate Master-DarkField 5x.gds')
 - _This template is designed to be submitted to the photomask vendor to print as-is, no scaling applied._
 - _Insert your designs into the template as Instances scaled UP by 5x._
- [Global Alignment Mark CAD File (GDS)](https://wiki.nanofab.ucsb.edu/w/images/9/92/GCA_Global_Mark.gds 'GCA Global Mark.gds')
- [Local Alignment Mark CAD File (GDS)](https://wiki.nanofab.ucsb.edu/w/images/6/66/GCA_Local_Alignment_Mark.gds 'GCA Local Alignment Mark.gds')
- [Local Alignment Mark CAD File: Dotted (GDS)](https://wiki.nanofab.ucsb.edu/w/images/c/c7/GCA_Local_Alignment_Mark_Dotted.gds 'GCA Local Alignment Mark Dotted.gds')
 - _This dotted version works for low-contrast layers (eg. mark etched into very thin ≤100nm layer)._
- See the [Calculators + Utilities > CAD Files & Templates](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Files_.26_Templates 'Calculators + Utilities') page for other useful CAD files, such as overlay verniers, vented fonts etc.

## Service Provider

- [3C Technical](http://3ctechnical.com/index.html) - The company that services the stepper.

## Operating Procedures

### Tool Operation

- [Running the JOB - One Page Instructions](https://wiki.nanofab.ucsb.edu/w/images/0/05/Running_the_JOB-_One_Page_Instructions.pdf)
- [Standard Operating Procedure](https://wiki.nanofab.ucsb.edu/w/images/f/f3/Autostep_200_-_Standard_Operating_Procedure-2023.pdf)
- [Optimizing the Process](https://wiki.nanofab.ucsb.edu/w/images/3/39/Focus_and_exposure_optimization-_Autostep200-II.pdf) - Focus-Exposure Matrix (FEM) instructions
- [Troubleshooting and Recovery](https://wiki.nanofab.ucsb.edu/wiki/Autostep_200_Troubleshooting_and_Recovery 'Autostep 200 Troubleshooting and Recovery')

### Job Programming

- [Programming a Job](https://wiki.nanofab.ucsb.edu/w/images/2/27/Autostep_200_-_Setting_up_the_Job.pdf) - Detailed instructions
- [Programming Differences between Piece-parts and Full Wafers](https://wiki.nanofab.ucsb.edu/wiki/Stepper_2_(Autostep_200)_-_Job_Programming 'Stepper 2 (Autostep 200) - Job Programming')

- [Quarter-First Layer Instructions](https://wiki.nanofab.ucsb.edu/w/images/9/90/5th_draft_Autostep200_Quarter_FIRST_LAYER.pdf)

- [Quarter-Second Layer Instructions](https://wiki.nanofab.ucsb.edu/w/images/f/f6/Autostep200_Quarter_SECOND_LAYER_.pdf)

### Video Training

These video trainings have bookmarks to skip to specific sections - use them as reference.

Remember, you are NOT authorized to use the system until a [supervisor](https://wiki.nanofab.ucsb.edu/wiki/Biljana_Stamenic 'Biljana Stamenic') grants you access.

- **[Video Training for the GCA AutoStep 200](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a2628454-e507-448a-b363-b29300881115)** on Canvas.

[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/a/ac/GCA_Autostep_200_training_vid_title_screen.png/300px-GCA_Autostep_200_training_vid_title_screen.png)](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=fa7462ce-6f71-49b4-89c4-b20201393f94)

After studying this video, [request training on SignupMonkey here:](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/request-training.cgi?tool_ID=38)

| [Request Training](https://signupmonkey.ece.ucsb.edu/cgi-bin/users/request-training.cgi?tool_ID=38) |
| --- |

### Reference/Other Info

- [**Mask Making Guidelines**](https://wiki.nanofab.ucsb.edu/wiki/Autostep_200_Mask_Making_Guidance 'Autostep 200 Mask Making Guidance') - _for designing and ordering photomasks_
- [Focus Mechanism & Manual Focus](https://wiki.nanofab.ucsb.edu/w/images/2/2e/Autostep_200_Stepper_manual_focus.pdf) - Info on how the focus system works and how to use Manual Focus effectively. Written by Molly Piels.
- [User Accessible Commands](https://wiki.nanofab.ucsb.edu/w/images/e/e1/AUTOSTEP_200_User_Accessible_Commands_010524.pdf)
- [Training Manual (old version)](https://wiki.nanofab.ucsb.edu/w/images/5/54/Autostep200_Training_Old_Training_Manual.pdf)

## Recipes

- **[Recipes > Lithography > Stepper Recipes > Stepper #2](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_(AutoStep_200) 'Stepper Recipes')** - starting processes for various I-Line photoresists, including Dose/Focus values.To calibrate your own Litho processes, you will need to:

- Run your own [Focus Exposure Matrix](https://wiki.nanofab.ucsb.edu/w/images/3/39/Focus_and_exposure_optimization-_Autostep200-II.pdf) - instructions for doing this on the AutoStep 200.
- [Lithography Calibration - Analyzing a Focus-Exposure Matrix](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix') - how to analyze an FEM

Litho. recipes for all our photolith. tools can be found on the [Photolithography Recipes](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes#Photolithography_Recipes 'Lithography Recipes') page.

## Maintenance Procedures

_These procedures are for Staff / Special use only - contact staff if you think you need to run these!_

- [Shutdown + Startup Procedure](https://wiki.nanotech.ucsb.edu/w/images/5/5e/Autostep_200_Restart_SOP_June_2021.pdf)

## Related Tools

- [Stepper 1 (GCA 6300)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_1_(GCA_6300) 'Stepper 1 (GCA 6300)') - similar tool, compatible photomasks, but with manual photomask alignment and no DFAS. Can't shoot multiple mask plates in single session.

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Stepper\_2\_(AutoStep\_200)&oldid=163512](https://wiki.nanofab.ucsb.edu/w/index.php?title=Stepper_2_(AutoStep_200)&oldid=163512)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography')