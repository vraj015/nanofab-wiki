# Source: https://wiki.nanofab.ucsb.edu/wiki/PECVD_1_(PlasmaTherm_790)

# PECVD 1 (PlasmaTherm 790)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/PECVD_1_(PlasmaTherm_790)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/PECVD_1_(PlasmaTherm_790)#searchInput)

| 
| PECVD 1 (PlasmaTherm 790) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/f/f2/PECVD1.jpg/300px-PECVD1.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:PECVD1.jpg)

 |
| --- |

 |
| 

| Location | Bay 3 |
| --- | --- |
| Tool Type | [Vacuum Deposition](https://wiki.nanofab.ucsb.edu/wiki/Category:Vacuum_Deposition 'Category:Vacuum Deposition') |
| Manufacturer | Plasma-Therm |
| Description | PECVD Plasma Therm 790 For Oxides And Nitrides |
| 
---

 |
| Primary Supervisor | [Michael Barreraz](https://wiki.nanofab.ucsb.edu/wiki/Michael_Barreraz 'Michael Barreraz') |
| (805) 893-4147 |
| [mikebarreraz@ece.ucsb.edu](mailto:mikebarreraz@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Don Freeborn](https://wiki.nanofab.ucsb.edu/wiki/Don_Freeborn 'Don Freeborn') |
| 

---

 |
| Recipes | **[Vacuum Deposition Recipes](https://wiki.nanofab.ucsb.edu/wiki/Vacuum_Deposition_Recipes 'Vacuum Deposition Recipes')** |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=16) |

 |

 |
| --- |

## About

**Films:** This is a Plasma-Therm model 790 plasma enhanced chemical vapor deposition system for depositing SiO2, Si3N4, or SiOxNy dielectric films.

**Hardware:** The system uses a capacitively-coupled 13.56 MHz source excitation to produce the plasma between two parallel aluminum plates. The gas is injected over the sample through a 6” diameter showerhead. The samples are placed on the system anode (to minimize ion damage) which is heated to 250-350°C (250°C is standard).

**Gases:**

SiH4 (Silane) is the Silicon precursor gas. It is diluted with He down to 2% Silane for safety.

N2O is the Oxygen precursor gas, for producing SiO2.

NH4 is the Nitrogen precursor gas, for producing Si3N4.

CF4 & O2 are used for plasma-cleaning the chamber, by etching off deposited SiO2/Si3N4 films from the chamber walls (in addition to wet-cleaning the chamber walls).

N2 is available as a purging gas or carrier gas. A very low percentage of N2 is expected to "crack" at the low RF powers used on this system.

**Film Properties:**

SiO2 is produced from SiH4/He 2%/98% and N2O at 250°C. The typical deposition rate is 400 Å/min at 300 mT pressure. The typical BOE etch rate of this oxide is about 400 nm/min.

Si3N4 is produced from SiH4/He 2%/98% and NH3 at 250°C or 350°C. The more dense films are produced at 350°C. The stress of the nitride can be altered by adjusting the N2:He ratio of the deposition.

**Applications:** These films are typically used for reactive ion etching masks, electrical insulators, chemical passivation layers, optical anti-reflective coatings and capacitor dielectrics. The system is fully programmable with windows-based software.

**Usage:** Users type in a deposition time for each recipe, using the published (or user-measured) deposition rates. Current dep rates for standard films can be found on [the PECVD#1 process control data charts](https://wiki.nanofab.ucsb.edu/wiki/Process_Group_-_Process_Control_Data#PECVD_#1_(PlasmaTherm_790)_-_Process_Control 'Process Group - Process Control Data').

Custom programs for dielectric stacks or different process parameters or SiOxNy films can be written and saved.

## Detailed Specifications

- Gases available: NH3, N2O, 2%SiH4/He, N2,CF4 and O2
- ~10mT base chamber pressure
- 13.56 MHz excitation freq.
 - Automatic tuning network
 - RF Power control
- Sample size: pieces to 6” wafers
- Full computer operation
- Standard recipes with deposition variable time

## Documentation

- [Operating Instructions](https://wiki.nanofab.ucsb.edu/w/images/6/64/IMG_7361.jpg)
- [Wafer Coating Process Traveler](https://wiki.nanofab.ucsb.edu/wiki/PECVD1_Wafer_Coating_Process 'PECVD1 Wafer Coating Process')
- For particle counting method, see the [Surfscan Scanning Procedure](https://wiki.nanotech.ucsb.edu/wiki/Wafer_scanning_process_traveler)

## Recipes & Data

- Standard Recipes: [**Recipes > Deposition > PECVD#1**](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#PECVD_1_.28PlasmaTherm_790.29 'PECVD Recipes')
 - A list of _all available_ deposited films can be found here: [Recipes > Vacuum Deposition Recipes](https://wiki.nanofab.ucsb.edu/wiki/Vacuum_Deposition_Recipes 'Vacuum Deposition Recipes')
- Process Control Charts: **[Process Control > PECVD#1](https://wiki.nanofab.ucsb.edu/wiki/Process_Group_-_Process_Control_Data#PECVD_#1_(PlasmaTherm_790)_-_Process_Control 'Process Group - Process Control Data')**

[![SPC chart example](https://wiki.nanofab.ucsb.edu/w/images/thumb/7/72/PECVD_SPC_Chart_Example.png/205px-PECVD_SPC_Chart_Example.png)](https://wiki.nanofab.ucsb.edu/wiki/File:PECVD_SPC_Chart_Example.png)

Example Process Control Charts (SPC) for thin-film DepCals.

[![screenshot of surfscan particle count](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/99/Surfscan_230113A7G2_after_low_particles.jpg/205px-Surfscan_230113A7G2_after_low_particles.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Surfscan_230113A7G2_after_low_particles.jpg)

Example particle counts taken on each film.

[![Screenshot of Filmetrics F50 wafermap of typical DepCals film](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/cd/PECVD1_SiO2_F50_WaferMap_example.jpg/208px-PECVD1_SiO2_F50_WaferMap_example.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:PECVD1_SiO2_F50_WaferMap_example.jpg)

Example of DepCals Thickness/Refractive Index uniformity measurement (4% shown here).

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=PECVD\_1\_(PlasmaTherm\_790)&oldid=163303](https://wiki.nanofab.ucsb.edu/w/index.php?title=PECVD_1_(PlasmaTherm_790)&oldid=163303)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Vacuum Deposition](https://wiki.nanofab.ucsb.edu/wiki/Category:Vacuum_Deposition 'Category:Vacuum Deposition')