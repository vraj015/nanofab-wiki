# Source: https://wiki.nanofab.ucsb.edu/wiki/Oxford_ICP_Etcher_(PlasmaPro_100_Cobra)

# Oxford ICP Etcher (PlasmaPro 100 Cobra)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Oxford_ICP_Etcher_(PlasmaPro_100_Cobra)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Oxford_ICP_Etcher_(PlasmaPro_100_Cobra)#searchInput)

| 
| Oxford ICP Etcher (PlasmaPro 100 Cobra) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/2/21/OxfordPlasmaPro.jpg/282px-OxfordPlasmaPro.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:OxfordPlasmaPro.jpg)

 |
| --- |

 |
| 

| Location | Bay 2 |
| --- | --- |
| Tool Type | [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch') |
| Manufacturer | [Oxford Instruments](https://www.oxinst.com) |
| Model | PlasmaPro 100 Cobra 300 |
| Description | ICP Etches for III-V/ALE |
| 
---

 |
| Primary Supervisor | [Tony Bosch](https://wiki.nanofab.ucsb.edu/wiki/Tony_Bosch 'Tony Bosch') |
| (805) 893-3486 |
| [bosch@ece.ucsb.edu](mailto:bosch@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Bill Millerski](https://wiki.nanofab.ucsb.edu/wiki/Bill_Millerski 'Bill Millerski') |
| 

---

 |
| Materials | InP, GaAs, GaN, Silicon ALE |
| Recipes | **[Dry Etch Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes')** |

 |

 |
| --- |

## About

The Oxford PlasmaPro 100 Cobra 300 is intended for etching InP-based, GaAs-baased and GaN-based epitaxies, in addition to Atomic Layer Etching (ALE) processes. The system has a load lock, wide temperature range with rapid heating/cooling, Inductively Coupled Plasma (ICP) coil and a capactively coupled substrate HF (13.56MHz) The fixturing is configured for 4" diameter Si wafers and uses a clamp to hold the sample on the RF chuck. Small pieces may be placed on Silicon carrier wafers, with or without mounting adhesive. Helium back-side cooling is used to keep the sample cool during the etch, but pieces do heat up when placed on carriers.

The in-situ laser monitor installed on this system allows for repeatable etches and endpoint detection via continuous optical monitoring of the wafer reflectivity in a user-determined location, through a porthole on the chamber. The system also has an _in situ_ optical emission monitor for plasma spectroscopy, utilized for chamber clean endpoint detection.

## Detailed Specifications

- Temperature Range: –150°C to +400°C
- Gases Available: CH4, H2, Ar, Cl2, BCl3, SF6, SiCl4, O2, N2
- ICP Power (max): 3000 W
- RF Power (max): 600 W
- He-back-side cooling
- 100mm wafer held down with ceramic clamp., single-load
 - Users may place pieces onto carrier wafer with or without adhesive. Standard recipes use no adhesive.
 - Pieces must be >7mm from edge of carrier to avoid wafer-clamping mechanism.
- Windows-based Cortex software control of process and wafer handling
- Allowed Materials:
 - InP-based epitaxies - _qualified and ready_
 - GaAs-baased epitaxies - _starter recipe is available_
 - GaN-based epitaxies - _starter recipe is available_
 - GaSb-based epitaxies - _starter recipe is available_
 - Atomic Layer Etching on select materials - _starter recipe is available_
- Standard masking materials include:
 - SiO2
 - Si3N4
 - photoresist (at << 100°C).

Other materials can be exposed to the chamber only with staff approval.

- Laser monitoring with camera and etch simulation software: [Intellemetrics LEP 500](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')
- Optical Emission Spectroscopy (Ocean Optics) for endpoint detection of chamber cleans & etches - integrated into Oxford software

## Documentation

- [Oxford PlasmaPro Operating Instructions](https://wiki.nanofab.ucsb.edu/w/images/d/d9/Oxford_Cobra_300_SOP_v2021-12-14.pdf 'Oxford Cobra 300 SOP v2021-12-14.pdf')
 - _Includes "Travelers" and post-cleaning for each type of standard etch (InP, GaAs, GaN)_
- [Laser Etch Monitoring procedures](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')

#### Online Training Video:

- [Oxford Cobra 300 Training](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=de1bb5fd-628f-4e70-b820-ae13010ee80b)
- **Important:** _This video is for reference only, and does not give you authorization to use the tool. You must be officially authorized by the supervisor before using this machine._

## Recipes

### **[Oxford PlasmaPro Recipes](https://wiki.nanofab.ucsb.edu/wiki/ICP_Etching_Recipes#Oxford_ICP_Etcher_.28PlasmaPro_100_Cobra.29 'ICP Etching Recipes')** ← Recipes specific to this tool.

- All [Dry Etching Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes') - use this list to see other options for dry etching various materials.

### [Process Control Data](https://wiki.nanofab.ucsb.edu/wiki/ICP_Etching_Recipes#Process_Control_Data_.28Oxford_ICP_Etcher.29 'ICP Etching Recipes')

_Click above for calibration etch data for verifying tool performance over time._

### High-Temp (200°C) InP Etch Process

- InP Ridge Etch 200°C - _Noah Dutra & Fatt Foong, 2025-08-12_
 - Etch rates ~2 um/min, Selectivity to SiO2 ~ 30:1, Sidewalls ~90°
 - Very dependent on open area, more area => lower E.R.s
 - Cal Sample: ~1cm sample etched with 1 quarter of blank 50mm InP seasoning wafer placed **without** mounting adhesive on blank Silicon carriers (rough side up).
 - Recipe: Cl2/H2/Ar - 200°C

#### Process Control: High-Temp (200°C) InP Etch

_Calibration / Process testing data taken using the "InP Ridge Etch" process: Cl2/H2/Ar @ 200°C, 1cm piece with ~50% SiO2 hardmask._

- ["Std InP Ridge Etch" Cl2/H2/Ar 200°C - **Etch Data Tables**](https://docs.google.com/spreadsheets/d/1LE5Cug9uJFYEwu0ZsNsp0W1dTRzcO2EKFhC0wu3w0n4/edit?gid=0#gid=0)
- ["Std InP Ridge Etch" Cl2/H2/Ar 200°C - **Plots**](https://docs.google.com/spreadsheets/d/1LE5Cug9uJFYEwu0ZsNsp0W1dTRzcO2EKFhC0wu3w0n4/edit?gid=1804752281#gid=1804752281)

#### [Std InP Ridge Etch: Cl2/CH4/H2/60°C](https://docs.google.com/spreadsheets/d/1cEUB7K5BAg9N4vp3rPZw7g0orFkxeQmRkX34Fb4eZco/edit#gid=1804752281)

_Calibration / Process testing data taken using the "InP Ridge Etch" process: Cl2/CH4/H2 @ 60°C, 1cm piece with ~50% SiO2 hardmask._

_No longer calibrating 60°C process as of 05-2025._

- ["Std InP Ridge Etch" Cl2/CH4/H2/60°C - **Etch Data Tables**](https://docs.google.com/spreadsheets/d/1cEUB7K5BAg9N4vp3rPZw7g0orFkxeQmRkX34Fb4eZco/edit?usp=sharing)
- ["Std InP Ridge Etch" Cl2/CH4/H2/60°C - **Plots**](https://docs.google.com/spreadsheets/d/1cEUB7K5BAg9N4vp3rPZw7g0orFkxeQmRkX34Fb4eZco/edit#gid=1804752281)

 [![example SPC chart for Oxford ICP Etcher](https://wiki.nanofab.ucsb.edu/w/images/thumb/3/36/Oxford-ICP-Etch_Process_Control_Data_Example.jpg/225px-Oxford-ICP-Etch_Process_Control_Data_Example.jpg)](https://docs.google.com/spreadsheets/d/1cEUB7K5BAg9N4vp3rPZw7g0orFkxeQmRkX34Fb4eZco/edit#gid=1804752281)

 [Click for Process Control Charts](https://docs.google.com/spreadsheets/d/1cEUB7K5BAg9N4vp3rPZw7g0orFkxeQmRkX34Fb4eZco/edit#gid=1804752281)

#### GaN Etch (Cl2/BCl3/Ar/200°C)

CURRENT Recipe: _6" STD GaN Etch - BCl3/Cl2/Ar - 200C (Public)_, on 1cm x 1cm with 6" configuration, _~850nm deep GaN Etch with Cl2/BCl3/Ar at 200°C. GaN-on-Sapphire substrate with SiN mask._

- This recipe is the same as the 4" (old) Std recipe but with 140% flows. Current recipe is 200c, 4.5mT, 700W/50W, Cl2/Ar/BCl3 = 49.1/16.4/12.2sccm.

- CURRENT 6" configuration: GaN Etching with Cl2/BCl3/Ar at 200°C - Etch Data
- CURRENT 6" configuration: GaN Etching with Cl2/BCl3/Ar at 200°C - Plots

OLD Recipe: _Std GaN Etch - BCl3/Cl2/Ar - 200C (Public)_, on 1cm x 1cm with 4" configuration, _~1.2µm deep GaN etch with Cl2/BCl3/Ar at 200°C._ Sapphire substrate with SiO2 mask for GaN.

- [GaN Etching with Cl2/BCl3/Ar at 200°C - Etch Data](https://docs.google.com/spreadsheets/d/1Pk8VwZlZ2lUf3aL9J2El5ZygqHY040TX3ZAMwa33LpE/edit?gid=0#gid=0)
- [GaN Etching with Cl2/BCl3/Ar at 200°C - Plots](https://docs.google.com/spreadsheets/d/1Pk8VwZlZ2lUf3aL9J2El5ZygqHY040TX3ZAMwa33LpE/edit?gid=507237279#gid=507237279)

 [![example of Process Control Charts](https://wiki.nanofab.ucsb.edu/w/images/thumb/0/08/GaN_SPC.png/300px-GaN_SPC.png)](https://docs.google.com/spreadsheets/d/1Pk8VwZlZ2lUf3aL9J2El5ZygqHY040TX3ZAMwa33LpE/edit?gid=507237279#gid=507237279)

 [Click for Process Control Charts](https://docs.google.com/spreadsheets/d/1Pk8VwZlZ2lUf3aL9J2El5ZygqHY040TX3ZAMwa33LpE/edit?gid=507237279#gid=507237279)

 ---

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Oxford\_ICP\_Etcher\_(PlasmaPro\_100\_Cobra)&oldid=163639](https://wiki.nanofab.ucsb.edu/w/index.php?title=Oxford_ICP_Etcher_(PlasmaPro_100_Cobra)&oldid=163639)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [NOID](https://wiki.nanofab.ucsb.edu/wiki/Category:NOID 'Category:NOID')
- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch')