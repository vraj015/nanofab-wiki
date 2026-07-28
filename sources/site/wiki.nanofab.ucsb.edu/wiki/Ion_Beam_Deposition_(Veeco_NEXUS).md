# Source: https://wiki.nanofab.ucsb.edu/wiki/Ion_Beam_Deposition_(Veeco_NEXUS)

# Ion Beam Deposition (Veeco NEXUS)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Ion_Beam_Deposition_(Veeco_NEXUS)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Ion_Beam_Deposition_(Veeco_NEXUS)#searchInput)

| 
| Ion Beam Deposition (Veeco NEXUS) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/5/5c/IBD.jpg/300px-IBD.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:IBD.jpg)

 |
| --- |

 |
| 

| Location | Bay 4 |
| --- | --- |
| Tool Type | [Vacuum Deposition](https://wiki.nanofab.ucsb.edu/wiki/Category:Vacuum_Deposition 'Category:Vacuum Deposition') |
| Manufacturer | Veeco |
| Description | Ion Beam Deposition Tool |
| 
---

 |
| Primary Supervisor | [Michael Barreraz](https://wiki.nanofab.ucsb.edu/wiki/Michael_Barreraz 'Michael Barreraz') |
| (805) 893-4147 |
| [mikebarreraz@ece.ucsb.edu](mailto:mikebarreraz@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Bill Millerski](https://wiki.nanofab.ucsb.edu/wiki/Bill_Millerski 'Bill Millerski') |
| 

---

 |
| Recipes | **[Vacuum Deposition Recipes](https://wiki.nanofab.ucsb.edu/wiki/Vacuum_Deposition_Recipes 'Vacuum Deposition Recipes')** |
| 

---

 |
| SignupMonkey: | [Sign up for this tool](http://signupmonkey.ece.ucsb.edu/cgi-bin/users/browse.cgi?tool_ID=14) |

 |

 |
| --- |

# About

This tool is designed for high quality, precise, reproducible deposition of dielectric films for optical quality films. Metallic material is ion bombarded from a target material and a reactive ion beam of oxygen and/or nitrogen is aimed at the surface, creating a metal-oxide or nitride on the sample. The system is fully computer controlled to facilitate multi-layer stack recipes for high reflectivity or low reflectivity coatings. The system is load locked and can handle wafers up to 6” in diameter as well as small pieces. Sample rotation and angling is used to facilitate material quality and allows for sidewall coverage on non-planar surfaces. Uniformity is better than 1.5% over 6" wafers and reproducibility is expected to be within one percent (with pre-dep calibration). The high-energy sputter deposition produces denser films than other techniques, improving optical damage threshold (and thus coating lifetime). This also causes the refractive indices to be slightly higher than comparable stoichiometric films deposited by other techniques.

Four metallic targets can be installed (producing Oxides & Nitrides of each). Ta & Si are always available, the others are rotated out as users need them.

The most common films for High-/Anti-Reflection (HR/AR) coatings are **SiO2** & **Ta2O5**, both of which are extremely stable w/r/to refractive index. Users typically calibrate their dep. rates prior to critical deps. & multi-layer coatings.

# Detailed Specifications

- Full programmable control through GUI, designed for multi-layer optical coatings
- Xenon sputter-target bombardment
- Nitrogen and/or Oxygen deposition assist source for metal oxides/nitrides
- Currently installed Sputter Targets: **Ta, Si, Al, Ti** (ITO target on-hand but not installed)
- Standard Recipes: Ta2O5, SiO2, Si3N4, SiOxNy, TiO2, Al2O3.
 - Custom recipes: AlN, TaN, TiN
- Argon sample cleaning/pre-sputtering with low energy/etch rate
- Base Pressure ≤ 3e-8 Torr
- Accepts small pieces, up to 6” wafers accepted
 - Holders available for etched/cleaved facet coating
- High uniformity over 6-inch area, high density films, low hydrogen content. Higher particle count.
- High quality, High Reflectivity DBR (>99.5%) mirrors demonstrated at UV-Vis & near-IR wavelengths
- Wide-band Anti-Reflection coatings demonstrated in near-IR (~1550nm)

# Procedures

- [Operating Instructions Part 1](https://wiki.nanofab.ucsb.edu/w/images/1/18/IBDoperationguide1.pdf 'IBDoperationguide1.pdf')
- [Operating Instructions Part 2](https://wiki.nanofab.ucsb.edu/w/images/c/c8/IBDoperationguide2.pdf 'IBDoperationguide2.pdf')
- [Troubleshooting Guide](https://wiki.nanofab.ucsb.edu/w/images/1/18/IBD_Troubleshooting_Guide.pdf) \*
- [Method for accurately calibrating multi-layer optical films](https://wiki.nanofab.ucsb.edu/wiki/IBD:_Calibrating_Optical_Thickness 'IBD: Calibrating Optical Thickness')
 - For example, for calibrating and depositing Multi-layer DBR gratings, Anti-Reflection coatings etc.
 - Uses Fabry-Perot depositions to calibration "optical thickness" directly, similar to VCSEL growth calibrations.
- [IBD Standard Operating procedure](https://wiki.nanofab.ucsb.edu/w/images/1/1c/IBD_SOP.pdf) \*

## Recipes

- [Sputtering Recipes: Ion Beam Deposition (Veeco NEXUS)](https://wiki.nanofab.ucsb.edu/wiki/Sputtering_Recipes#Ion_Beam_Deposition_.28Veeco_NEXUS.29 'Sputtering Recipes')
 - _Dep Rates, Refractive Indices, Stress etc. for various available dielectric coatings_

## Schematics/Examples

[![Illustration showing wafer, assist beam and sputter/depo beam](https://wiki.nanofab.ucsb.edu/w/images/thumb/3/31/IBD_Schematic.jpg/300px-IBD_Schematic.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:IBD_Schematic.jpg)

Top-Down Schematic of the Ion Beam Deposition system, where (1) is the substrate/wafer, (2) is the Depo/Sputter ion beam, (3) is the variable sputter target (either Si, Ta, Al, or Ti), and (4) is the Assist Ion Beam (Ar, O2, or N2 beam). _Image_ _Author: [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'), 2010_

[![Screenshot of optical reflection spectrum](https://wiki.nanofab.ucsb.edu/w/images/thumb/2/29/IBD_9-period_DBR_-_Reflectivity_Spectrum_%28EMpy%29.png/300px-IBD_9-period_DBR_-_Reflectivity_Spectrum_%28EMpy%29.png)](https://wiki.nanofab.ucsb.edu/wiki/File:IBD_9-period_DBR_-_Reflectivity_Spectrum_(EMpy).png)

Example reflectivity of a 9-period SiO2/Ta2O5 DBR, with high reflectivity at ~1050nm, measured with the Filmetrics F10-RT

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Ion\_Beam\_Deposition\_(Veeco\_NEXUS)&oldid=163030](https://wiki.nanofab.ucsb.edu/w/index.php?title=Ion_Beam_Deposition_(Veeco_NEXUS)&oldid=163030)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Vacuum Deposition](https://wiki.nanofab.ucsb.edu/wiki/Category:Vacuum_Deposition 'Category:Vacuum Deposition')