# Source: https://wiki.nanofab.ucsb.edu/wiki/Fluorine_ICP_Etcher_(PlasmaTherm/SLR_Fluorine_ICP)

# Fluorine ICP Etcher (PlasmaTherm/SLR Fluorine ICP)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Fluorine_ICP_Etcher_(PlasmaTherm/SLR_Fluorine_ICP)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Fluorine_ICP_Etcher_(PlasmaTherm/SLR_Fluorine_ICP)#searchInput)

| 
| Fluorine ICP Etcher (PlasmaTherm/SLR Fluorine ICP) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/7/7b/SiDeep.jpg/300px-SiDeep.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:SiDeep.jpg)

 |
| --- |

 |
| 

| Location | Bay 2 |
| --- | --- |
| Tool Type | [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch') |
| Manufacturer | Plasmatherm (Unaxis) |
| Model | SLR Series |
| Description | SiRIE Based Flourine Etcher for Bosch MEMS Processes |
| 
---

 |
| Primary Supervisor | [Tony Bosch](https://wiki.nanofab.ucsb.edu/wiki/Tony_Bosch 'Tony Bosch') |
| (805) 893-3486 |
| [bosch@ece.ucsb.edu](mailto:bosch@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Aidan Hopkins](https://wiki.nanofab.ucsb.edu/wiki/Aidan_Hopkins 'Aidan Hopkins') |
| 

---

 |
| Recipes | **[Dry Etch Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes')** |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=28) |

 |

 |
| --- |

# About

The system is a Plasma-Therm 770 SLR series system with a loadlock, dedicated to fluorine-based gases (system aka. "FICP"). The system has an Inductively Coupled Plasma (ICP) coil and a capactively coupled substrate RF supply to independently control plasma density and ion energy in the system. Helium back-side cooling is available to keep the sample cool during the etch. The system is fully computer controlled in all aspects of the pumping cycles and process control, and can be programmed by the user.

The system is generally meant for any fluorine-containing etch, which is typically for etching materials like SiO2, Si3N4, Silicon, or other materials with volatile fluoride etch products.

The fixturing is configured for 4" diameter Si wafers and uses a ceramic clamp on the outer ~5mm of the 100mm wafer to hold the sample on the RF chuck.

Smaller samples can be mounted onto 100mm carrier wafers, either with no adhesive (sample temperature will be higher), or with Santovac oil for better thermal cooling. However, great care must be taken to ensure no oil, photoresist or small pieces are placed on the outer 5mm of the carrier wafer, as the ceramic clamp will physically press on this outer region, potentially causing stiction or wafer breakage if foreign or sticky substances are in those regions.

The in-situ [laser monitor](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring') installed on the chamber allows for repeatable etches and endpoint detection via continuous optical monitoring of the wafer reflectivity in a user-determined location, through a porthole on the chamber.

# Detailed Specifications

- 1000 W ICP coil power at 2 MHz and 500 W substrate bias at 13.56 MHz plasma generators
- C4F8, SF6, O2, Ar, N2, CHF3, CF4 gases available
- He-back-side cooling, 10°C std. chuck temp.
- Single 100mm/4-inch wafer handling with physical topside clamp, contacting outer 5mm of wafer.
 - Small samples may be mounted with oil or no adhesive, but must be far away from this 5mm edge exclusion zone.
 - No photoresist or oil is allowed to contact the clamp, or wafers will get stuck and possibly break in the chamber.
- Windows-based computer control of process and wafer handling
 - Easy to chain recipes via "Batch" programming, eg. _SiO2 Etch / Si Etch / PR strip_ in a single load.
- [Laser endpoint monitoring](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring') with camera and simulation software, for repeatable etching - see: [Intellemetrics LEP 500](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')

# Documentation

- [Fluorine Etcher Operating Instructions (Cortex Software)](https://wiki.nanofab.ucsb.edu/w/images/a/a5/Running_a_process_on_Plasma_Therm_SLR.pdf 'Running a process on Plasma Therm SLR.pdf')

- [How to restart software on Plasma-Therm Cortex Software](https://wiki.nanofab.ucsb.edu/w/images/2/2f/How_to_restart_the_software_on_Si_Deep_Etch.pdf 'How to restart the software on Si Deep Etch.pdf')
- [Laser Monitor procedures](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring')
- [How to edit recipe](https://wiki.nanotech.ucsb.edu/w/images/6/65/Editing_a_Recipe_on_Plasma.pdf)
- [Cleaning rules](https://wiki.nanotech.ucsb.edu/w/images/6/69/Cleaning_Rules_for_Fluorine_ICP_Etch_tool.pdf)
- [Manual Edge-Bead Removal Techniques](https://wiki.nanofab.ucsb.edu/wiki/Photolithography_-_Manual_Edge-Bead_Removal_Techniques 'Photolithography - Manual Edge-Bead Removal Techniques') - 5mm of outer edge must be free of photoresist, use these techniques to accomplish that for full wafers.

# Recipes

- Recipes > [Dry Etching](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes') > [**PlasmaTherm/SLR Fluorine Etcher**](https://wiki.nanotech.ucsb.edu/w/index.php?title=ICP_Etching_Recipes#PlasmaTherm.2FSLR_Fluorine_Etcher)
 - Starting point recipes for the FL-ICP, including SiO2 and Si etches.
 - _Process Control Data_ records "calibration" etches to test tool performance.
- You can see a full list of all tools and all materials able to be etched on our [Dry Etching Recipes Table](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes').

### Process Control Data

We have two different EtchCals on this tool:

#### SiO2 Etching

_We have found that SiO2 etching is fairly insensitive to chamber condition._

- [SiO2 Etching with CHF3/CF4 - **Etch Data**](https://docs.google.com/spreadsheets/d/15hYkCqL3UNNayt4sXrvVi4mBj-OSdnF7PE29mQW9AEY/edit?usp=sharing)
- [SiO2 Etching with CHF3/CF4 - **Plots**](https://docs.google.com/spreadsheets/d/15hYkCqL3UNNayt4sXrvVi4mBj-OSdnF7PE29mQW9AEY/edit#gid=1804752281)

 [![example of Process Control Charts](https://wiki.nanofab.ucsb.edu/w/images/thumb/2/25/FL-ICP_Process_Control_Data_Example.jpg/242px-FL-ICP_Process_Control_Data_Example.jpg)](https://docs.google.com/spreadsheets/d/15hYkCqL3UNNayt4sXrvVi4mBj-OSdnF7PE29mQW9AEY/edit#gid=1804752281)

 [Click for Process Control Charts](https://docs.google.com/spreadsheets/d/15hYkCqL3UNNayt4sXrvVi4mBj-OSdnF7PE29mQW9AEY/edit#gid=1804752281)

#### Si Etching

_This Si etch is much more sensitive to chamber condition, allowing us to detect chamber contamination faster._

- [Si Etching with C4F8/SF6/CF4 - **Etch Data**](https://docs.google.com/spreadsheets/d/15iRs-JhfgkMto5rZVtG0hJjcLMiHy039_ahv2nus0UQ/edit?gid=0#gid=0)
- [Si Etching with C4F8/SF6/CF4 - **Plots**](https://docs.google.com/spreadsheets/d/15iRs-JhfgkMto5rZVtG0hJjcLMiHy039_ahv2nus0UQ/edit?gid=1804752281#gid=1804752281)

 [![example of Process Control Charts](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/9e/FICP-Si.png/242px-FICP-Si.png)](https://docs.google.com/spreadsheets/d/15iRs-JhfgkMto5rZVtG0hJjcLMiHy039_ahv2nus0UQ/edit?gid=1804752281#gid=1804752281)

 [Click for Process Control Charts](https://docs.google.com/spreadsheets/d/15iRs-JhfgkMto5rZVtG0hJjcLMiHy039_ahv2nus0UQ/edit?gid=1804752281#gid=1804752281)

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Fluorine\_ICP\_Etcher\_(PlasmaTherm/SLR\_Fluorine\_ICP)&oldid=163348](https://wiki.nanofab.ucsb.edu/w/index.php?title=Fluorine_ICP_Etcher_(PlasmaTherm/SLR_Fluorine_ICP)&oldid=163348)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch')