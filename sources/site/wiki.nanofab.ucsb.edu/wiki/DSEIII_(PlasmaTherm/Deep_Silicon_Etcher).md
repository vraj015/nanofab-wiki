# Source: https://wiki.nanofab.ucsb.edu/wiki/DSEIII_(PlasmaTherm/Deep_Silicon_Etcher)

# DSEIII (PlasmaTherm/Deep Silicon Etcher)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/DSEIII_(PlasmaTherm/Deep_Silicon_Etcher)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/DSEIII_(PlasmaTherm/Deep_Silicon_Etcher)#searchInput)

| 
| DSEIII (PlasmaTherm/Deep Silicon Etcher) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/4/47/DSEIII.jpg/300px-DSEIII.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:DSEIII.jpg)

 |
| --- |

 |
| 

| Location | Bay 2 |
| --- | --- |
| Tool Type | [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch') |
| Manufacturer | Plasmatherm |
| Model | DSE-iii |
| Description | Deep Silicon Etcher: Bosch MEMS Processes |
| 
---

 |
| Primary Supervisor | [Aidan Hopkins](https://wiki.nanofab.ucsb.edu/wiki/Aidan_Hopkins 'Aidan Hopkins') |
| (805) 893-2343 |
| [hopkins@ece.ucsb.edu](mailto:hopkins@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Tony Bosch](https://wiki.nanofab.ucsb.edu/wiki/Tony_Bosch 'Tony Bosch') |
| 

---

 |
| Recipes | **[Dry Etch Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes')** |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=63) |

 |

 |
| --- |

## About

The Si DRIE system is a Plasma-Therm DSEIII series system with a loadlock, intended for Standard [Bosch etching](https://en.wikipedia.org/wiki/Deep_reactive-ion_etching#Bosch_process) (cycling Dep/Etch sequence) for high aspect-ratio, high-selectivity deep Silicon etching. The system has an Inductively Coupled Plasma (ICP) coil and a capactively coupled substrate HF (13.56MHz) and LF (100kHz) supplies to independently control plasma density and ion energy in the system. This system is dedicated to deep silicon Bosch etching, although short O2 etches are also permitted.

[![Example SEM image](https://wiki.nanofab.ucsb.edu/w/images/thumb/2/2d/DSEiii_Bosch_Ecth_SEM_Example_01.png/300px-DSEiii_Bosch_Ecth_SEM_Example_01.png)](https://wiki.nanofab.ucsb.edu/wiki/File:DSEiii_Bosch_Ecth_SEM_Example_01.png)

Example of 100µm Deep Bosch Etched Silicon posts with hard mask. (Image Credit: Demis D. John, Jul. 2021)

The fixturing is configured for 4" diameter Si wafers and uses a clamp to hold the wafer on the RF chuck. Smaller pieces are placed on a 4-inch wafer carrier for etching.

[![SEM of 10µm deep bosch etched trenches](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/ce/DSEiii_Example_Bosch_Etch_02.jpg/300px-DSEiii_Example_Bosch_Etch_02.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:DSEiii_Example_Bosch_Etch_02.jpg)

Example of 10µm deep Bosch etch, showing horizontal striations from each etch cycle. (Image Credit: Biljana Stamenic, May 2024)

The materials allowed to be exposed in the system are limited to Silicon, SiO2, Si3N4, SiOXNY, and polymer films such as photoresist, PMMA, and polyimide. Other materials can be placed in the chamber with staff approval.

Helium back-side cooling is used to keep the sample cool during the etch. Temperature control is very important as the polymer passivation layer is chemically etched away by the fluorine gas at elevated temperatures, resulting in loss of profile control. For pieces mounted to carriers, it might be important to use an adhesive for uniform temperature - contact supervisor for options.

The etch rate is dependent on the open area of silicon (macro-loading effect) with large open area samples etching slower than small open area samples. Features with a high aspect ratio will also etch slower than more open areas. This is known as RIE lag or the micro-loading effect.

The in-situ laser monitor installed on this system allows for repeatable etches and endpoint detection via continuous optical monitoring of the wafer reflectivity in a user-determined location, through a porthole on the chamber.

## Detailed Specifications

- 3500 W ICP coil power at 2 MHz and 500 W substrate bias at 13.56 MHz plasma generators
- C4F8, SF6, CF4, O2, Ar gases available
- He-back-side cooling
- 100mm wafer held down with ceramic clamp., single-load
 - Users must ensure thick photoresists or other substances do not contact the clamp, to prevent wafer stiction and breakage.
- Windows-based Cortex software control of process and wafer handling
- Allowed materials: Silicon, SiO2, Si3N4, SiOXNY, Al, Al2O3, and polymer films such as photoresist, PMMA, and polyimide; Ask staff before using: CrystalBond wax or Santovac oil for mounting to carrier wafer. Dicing tape allowed with staff training.
 - Realized etch rates (including passivation steps) for Bosch process of >8 um / min. Selectivity to resist > 80:1 for low aspect ratio.
- Laser monitoring with camera and etch simulation software: [Intellemetrics LEP 500](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')

## Operation Procedures & Documentation

- [DSEIII Operating Instructions](https://wiki.nanofab.ucsb.edu/w/images/8/8c/PT-DSEiii_-_Running_a_process.pdf 'PT-DSEiii - Running a process.pdf')
- [Laser Etch Monitoring procedures](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')

### Preventing Wafer Breakage

It is very important that your wafer does not stick to the top-side clamp in the chamber. The clamp will get hot during long etches, causing thick photoresists to soften and adhere to the clamp, resulting if wafer loss and breakage.

**Users must remove photoresist from the wafer edge** to prevent this. We have photolithographic methods for performing this cleanly, or simple swabbing with EBR100 also works well.

See this page for Edge-Bead Removal techniques: [**Manual Edge-Bead Removal Techniques**](https://wiki.nanofab.ucsb.edu/wiki/Photolithography_-_Manual_Edge-Bead_Removal_Techniques 'Photolithography - Manual Edge-Bead Removal Techniques')

**Remove at least 7mm around ALL of the outer edge of the 4-inch wafer. Do not try to save die by removing less, or you will lose the whole wafer and require the chamber to be vented.**

Pieces of wafers can be placed onto 4" silicon wafers, or mounted as long as material does not get on the clamp. It is common for through-silicon etches to use a carrier wafer, often bonded with wax on the [Logitech bonder](https://wiki.nanofab.ucsb.edu/wiki/Wafer_Bonder_(Logitech_WBS7) 'Wafer Bonder (Logitech WBS7)'), and excess wax carefully removed to ensure not adhesion to the clamp.

## Recipes

- [**Plasma-Therm DSE-iii Recipes**](https://wiki.nanotech.ucsb.edu/w/index.php?title=ICP_Etching_Recipes#DSEIII_.28PlasmaTherm.2FDeep_Silicon_Etcher.29) - Recipes specific to this tool.
 - Plasma Dicing / Through-silicon Via etch process, using UV-release Dicing tape for full wafers, or wax for small pieces.
- All [Dry Etching Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes') - use this list to see other options for dry etching various materials.

- Online Training Video:
 - [Plasmatherm DSE-iii Training](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=55a26021-b299-41cc-a512-ae23010845aa)
 - **Important:** _This video is for reference only, and does not give you authorization to use the tool. You must be officially authorized by the supervisor before using this machine._

## Process Control Data

- Recipe: _STD\_Bosch\_Si (⭐️Production),_ on 100mm Si Wafer with ~50% open area, photoresist mask, ~40µm deep

- [Si Etching with C4F8/SF6/Ar - **Etch Data**](https://docs.google.com/spreadsheets/d/1xQcdUH560nT928miZMeP7xxQSwHz_a_EB9s_Kb1LSfg/edit?gid=0#gid=0)
- [Si Etching with C4F8/SF6/Ar - **Plots**](https://docs.google.com/spreadsheets/d/1xQcdUH560nT928miZMeP7xxQSwHz_a_EB9s_Kb1LSfg/edit?gid=1804752281#gid=1804752281)

 [![example of Process Control Charts](https://wiki.nanofab.ucsb.edu/w/images/thumb/b/b4/DSE_plot.png/300px-DSE_plot.png)](https://docs.google.com/spreadsheets/d/1xQcdUH560nT928miZMeP7xxQSwHz_a_EB9s_Kb1LSfg/edit?gid=1804752281#gid=1804752281)

 [Click for Process Control Charts](https://docs.google.com/spreadsheets/d/1xQcdUH560nT928miZMeP7xxQSwHz_a_EB9s_Kb1LSfg/edit?gid=1804752281#gid=1804752281)

| 
[![Tilted SEM of 40um deep etch](https://wiki.nanofab.ucsb.edu/w/images/thumb/4/46/Plasmatherm_DSE_-_40um_deep_Si_etch_Cal_241007_-_30D_002.jpg/350px-Plasmatherm_DSE_-_40um_deep_Si_etch_Cal_241007_-_30D_002.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Plasmatherm_DSE_-_40um_deep_Si_etch_Cal_241007_-_30D_002.jpg)

~40µm deep Silicon etch, run as Process Control "EtchCal" (_Process Development and Image: [Noah Dutra](https://wiki.nanofab.ucsb.edu/wiki/Noah_Dutra 'Noah Dutra'), 2024-10-07_)

 | 

[![Example SEM image](https://wiki.nanofab.ucsb.edu/w/images/thumb/5/5f/DSE_16um_Bosch_Etch_-_22_013.jpg/350px-DSE_16um_Bosch_Etch_-_22_013.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:DSE_16um_Bosch_Etch_-_22_013.jpg)

Example of 16.32µm Deep Etched Silicon with UV6 Photoresist mask, 2µm Pitch. (_Image Credit: [Noah Dutra](https://wiki.nanofab.ucsb.edu/wiki/Noah_Dutra 'Noah Dutra') 2024-08_)

 |
| --- | --- |

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=DSEIII\_(PlasmaTherm/Deep\_Silicon\_Etcher)&oldid=163568](https://wiki.nanofab.ucsb.edu/w/index.php?title=DSEIII_(PlasmaTherm/Deep_Silicon_Etcher)&oldid=163568)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch')