# Source: https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes

# Wet Etching Recipes

From UCSB Nanofab Wiki

Revision as of 22:10, 16 April 2026 by [John d](https://wiki.nanofab.ucsb.edu/wiki/User:John_d 'User:John d') ([talk](https://wiki.nanofab.ucsb.edu/wiki/User_talk:John_d 'User talk:John d') | [contribs](https://wiki.nanofab.ucsb.edu/wiki/Special:Contributions/John_d 'Special:Contributions/John d')) ([→Table of Wet Etching Recipes](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#Table_of_Wet_Etching_Recipes): added InGaAsP stop-etch removal.)

([diff](https://wiki.nanofab.ucsb.edu/w/index.php?title=Wet_Etching_Recipes&diff=prev&oldid=163675 'Wet Etching Recipes')) [← Older revision](https://wiki.nanofab.ucsb.edu/w/index.php?title=Wet_Etching_Recipes&direction=prev&oldid=163675 'Wet Etching Recipes') | Latest revision (diff) | Newer revision → (diff)

[Jump to navigation](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#searchInput)

## Chemicals Available

- [**The Chemical Lists**](https://wiki.nanofab.ucsb.edu/wiki/Chemical_List 'Chemical List') show stocked chemicals, photolithography chemicals, and how to bring new chemicals.

## **Table of Wet Etching Recipes**

_Use the ↑ ↓ Arrows in the header row to sort the entire table by material, selectivity, etchant etc._

| Material | Etchant | Rate (nm/min) | Anisotropy | Selective to | Selectivity | Ref. | Notes | Confirmed By/Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Photoresist, polymers/organics | H2SO4:H2O2 = 3:1 [Piranha Solution](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#Organic_removal) | typ. 5-10min etch for polymer residue | | Cr, W, Au, Pt, Si, SiO2, SiN | | | _**Dangerous**_ boiling hazard - see _**[Piranha Solution](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#Piranha_Solution)**_ section below. Etches Ti, Ni, Hf | [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'), 2017 |
| InP | H3PO4:HCl = 3:1 | ~1000 | Highly | InGaAsP | High | [Lamponi (p.102)](http://tel.archives-ouvertes.fr/docs/00/76/94/02/PDF/VA2_LAMPONI_MARCO_15032012.pdf) | | |
| InP | H3PO4:HCl = 3:1 | ~1000 | Highly | InGaAs | High | [Lamponi (p.102)](http://tel.archives-ouvertes.fr/docs/00/76/94/02/PDF/VA2_LAMPONI_MARCO_15032012.pdf) | | |
| InP | HCl:H2O = 3:1 | ~5000 | | InGaAs or InGaAsP ~200nm stop-etch | High | | Bubbles while etching | |
| InGaAs | H2SO4:H2O2:H2O = 1:1:10 | ~600 | | InP | High | | Exothermic, may reduce selectivity if hot | |
| InGaAsP | H2SO4:H2O2:H2O = 1:1:10 | ~600 | | InP | High | | Exothermic, may reduce selectivity if hot (same as InGaAs stop-etch removal) | |
| GaAs | NH4OH:H2O2 = 1:30 | | \- | AlGaAs, Al > 80%<br>~200nm stop-etch | High | | | Garrett Cole |
| AlGaAs, Al ≥80% | HF:H2O = 1:20 | | \- | GaAs | High | | | Garrett Cole |
| Oxide of InP | NH4OH:H2O = 1:10 | 1min to remove | | InP | unknown | | | [Ning Cao](https://wiki.nanofab.ucsb.edu/wiki/Ning_Cao 'Ning Cao') |
| Oxide of GaAs | HCl:H2O = 1:10 | 1min to remove | | GaAs | unknown | | | [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') |
| Al2O3 _(ALD Plasma 300C)_ | Developer: 300MIF | ~1.6 | None | Most non-Al Materials. | High | Measured in-house | Rate slows with time. | JTB |
| Al2O3 _(ALD Plasma 300C)_ | Developer: 400K | ~2.2 | None | Most non-Al Materials. | High | Measured in-house | Rate slows with time. | JTB |
| Al2O3 _(ALD Plasma 300C)_ | Developer: 400K (1:4) | ~1.6 | None | Most non-Al Materials. | High | Measured in-house | Rate slows with time. | JTB |
| Al2O3 _(ALD Plasma 300C)_ | NH4OH:H2O2:H2O (1:2:50) | ~<0.5 | | | | Measured in-house | Rate slows with time | JTB |
| [Al2O3 _(IBD)_](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#Al2O3_deposition_.28IBD.29) | HF ("Buffered HF Improved", Transene) | ~170 | None | Photoresist | High | Measured in-house | May need to increase adhesion with thin SiO2 layer, and 100°C baked HMDS. | Biljana Stamenic, 2017-12 |
| [Al2O3 _(IBD)_](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#Al2O3_deposition_.28IBD.29) | Developer: 726 MiF | 3.5 | None | Most non-Al Materials. | High | Measured in-house | | Demis D. John, 2017-11 |
| [Al2O3 _(AJA#4)_](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#Al2O3_Deposition_.28Sputter_4.29) | Developer: 300 MiF | 4.30 | None | Most non-Al Materials. | High | Measured in-house | | Demis D. John 2018-02 |
| [SiO2 _(PECVD #1)_](https://wiki.nanotech.ucsb.edu/w/index.php?title=PECVD_Recipes#SiO2_deposition_.28PECVD_.231.29) | HF ("Buffered HF Improved", Transene) | ~550 | None | Photoresist | High | Measured in-house | May need to increase adhesion with 100°C baked HMDS. | Biljana Stamenic 2023 |
| [SiO2 _(PECVD #2)_](https://wiki.nanotech.ucsb.edu/w/index.php?title=PECVD_Recipes#SiO2_deposition_.28PECVD_.232.29) | HF ("Buffered HF Improved", Transene) | ~680 | None | Photoresist | High | Measured in-house | May need to increase adhesion with 100°C baked HMDS. | Biljana Stamenic 2023 |
| SiO2 _(ALD -BDEAS 300C)_ | HF ("Buffered") Diluted with DI BHF:H2O = 1:100 | ~7.46 | | | | Measured in-house | | Biljana Stamenic 2024 |
| [SiO2 (IBD)](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#SiO2_deposition_.28IBD.29) | HF ("Buffered HF Improved", Transene) | ~260 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [SiO2 LDR _(Unaxis VLR)_](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#ICP-PECVD_.28Unaxis_VLR.29) | HF ("Buffered HF Improved", Transene) | ~170 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [SiO2 HDR _(Unaxis VLR)_](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#ICP-PECVD_.28Unaxis_VLR.29) | HF ("Buffered HF Improved", Transene) | ~230 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [Si3N4 (PECVD#1)](https://wiki.nanotech.ucsb.edu/w/index.php?title=PECVD_Recipes#SiN_deposition_.28PECVD_.231.29) | HF ("Buffered HF Improved", Transene) | ~120 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [Si3N4 (PECVD#2)](https://wiki.nanotech.ucsb.edu/w/index.php?title=PECVD_Recipes#SiN_deposition_.28PECVD_.232.29) | HF ("Buffered HF Improved", Transene) | ~35 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [Si3N4 Low-Stress (PECVD#2)](https://wiki.nanotech.ucsb.edu/w/index.php?title=PECVD_Recipes#Low-Stress_SiN_deposition_.28PECVD_.232.29) | HF ("Buffered HF Improved", Transene) | ~30 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [Si3N4 (IBD)](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#Si3N4_deposition_.28IBD.29) | HF ("Buffered HF Improved", Transene) | ~5 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [SiN _(Unaxis VLR)_](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#ICP-PECVD_.28Unaxis_VLR.29) | HF ("Buffered HF Improved", Transene) | ~10 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [SiN Low Stress _(Unaxis VLR)_](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#ICP-PECVD_.28Unaxis_VLR.29) | HF ("Buffered HF Improved", Transene) | ~135 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [Ta2O5 (IBD)](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#Ta2O5_deposition_.28IBD.29) | HF ("Buffered HF Improved", Transene) | 0.07 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2023 |
| [TiO2 (IBD)](https://wiki.nanotech.ucsb.edu/w/index.php?title=Sputtering_Recipes#TiO2_deposition_.28IBD.29) | HF ("Buffered HF Improved", Transene) | 1.0–2.0 | None | Photoresist | High | Measured in-house | | Biljana Stamenic 2014-12 |
| Si (<100> crystalline) | KOH (45%) @ 87°C | ~730 | High, Crystallographic, ~55° | Low-Stress Si3N4 - either [PECVD #2](https://wiki.nanofab.ucsb.edu/wiki/PECVD_Recipes#Low-Stress_SiN_deposition_.28PECVD_.232.29 'PECVD Recipes') or Commercial LPCVD Si3N4 Other Si3N4 also OK. | LS-SiN: High PR etches quickly, SiO2 etches slowly. | Measured In-House - Search online. | Use the Covered, Heated vertical bath ([Dedi cated bath in Bay 4](https://wiki.nanofab.ucsb.edu/wiki/Wet_Benches#Wafer_Toxic_Corrosive_Benches 'Wet Benches')). Slight Bubbler. | Brian Thibeault 2017 |
| Material | Etchant | Rate (nm/min) | Anisotropy | Selective to | Selectivity | Ref. | Notes | Confirmed By/Date |

## Wet Etching References

1. [Etch rates for Micromachining Processing (IEEE Jnl. MEMS, 1996)](http://ieeexplore.ieee.org/abstract/document/546406/) - includes tables of etch rates of numerous metals vs. various wet and dry etchants.
2. [Etch rates for micromachining-Part II (IEEE Jnl. MEMS, 2003)](http://ieeexplore.ieee.org/abstract/document/1257354/) - expanded tables containing resists, dielectrics, metals and semiconductors vs. many wet etch chemicals.
3. [Guide to references on III±V semiconductor chemical etching](http://www.sciencedirect.com/science/article/pii/S0927796X00000279) - exhaustive list of wet etchants for etching various semiconductors, including selective etches.
4. [Transene's Chemical Compatibility Chart](http://transene.com/etch-compatibility/) provides a useful quick-reference for which Transene etchants attack which materials.
 1. As a side-note, [Transene](http://transene.com/) provides many pre-mixed solutions that you can order, saving you the time and uncertainty of measuring/mixing such chemicals yourself. Make sure you check with us before ordering so we know how to handle the chemical before it arrives.

### Compound Semiconductor Etching

[Guide to references on III±V semiconductor chemical etching (A.R. Clawson, 2001)](http://www.sciencedirect.com/science/article/pii/S0927796X00000279)

- Impressively vast list of various III-V wet etches, organized by various applications (eg. "selective GaAs against AlGaAs" or "non-selective InP/InGaAsP" etc.)
- Please add any confirmed etches from this reference to the [The Master Table of Wet Etching (Include All Materials)](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#The_Master_Table_of_Wet_Etching_(Include_All_Materials)).

### Metal Etching

- [Selective Wet Etch of Cr over Ta using Cr Etchant](https://wiki.nanotech.ucsb.edu/w/images/c/c3/Ta_and_Cr_E-beam_deposition_and_wet_etch_test.pdf)
- [Wet Etch of ITO using Heated, Diluted HCl Solution](https://wiki.nanotech.ucsb.edu/w/images/d/dc/ITO_Deposition-250C-Ebeam2-HCl-Wet-Etch.pdf)

### Silicon etching

[Etch rates for micromachining processing](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=546406)

[Etch rates for micromachining processing-part II](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=1257354)

Please add any confirmed etches from this reference to the [The Master Table of Wet Etching (Include All Materials)](https://wiki.nanofab.ucsb.edu/w/index.php?oldid=163675&title=Wet_Etching_Recipes#The_Master_Table_of_Wet_Etching_(Include_All_Materials)).

## Organic removal

### Piranha Solution

- **Careful!** Read about how to prepare and handle this safely:
 - [MIT's Piranha Solution safety document](http://web.mit.edu/cortiz/www/PiranhaSafety.doc)
 - [Harvard EHS's Handling Document](https://www.ehs.harvard.edu/sites/default/files/lab_safety_guideline_piranha_etch.pdf)
 - Used for etching away Photoresist residues after dry etching.

### PureStrip (Transene)

- Heat to @ 70°C
 - [Vertical heated bath on Wafer Toxic-Corrosive bench in Bay 4](https://wiki.nanofab.ucsb.edu/wiki/Wet_Benches#Wafer_Toxic_Corrosive_Benches 'Wet Benches')
 - After a few days heated, it loses potency - must drain + replenish with fresh solution.
 - ~30-90min will remove stubborn, microscopic PR residues from dry etching.

## [Gold Plating Bench (Technic SEMCON 1000)](https://wiki.nanofab.ucsb.edu/wiki/Gold_Plating_Bench 'Gold Plating Bench')

Standard plating recipes are described and taught during the equipment training for this tool.

Electroplating first requires a Gold seed layer to be present on all surfaces to be plated. Common ways to produce this are to:

- [Sputter-coat](https://wiki.nanofab.ucsb.edu/wiki/Tool_List#Sputter_Deposition 'Tool List') a thin (~100nm) Au "seed layer" on all surfaces of the wafer, being careful to consider shadowing effects during the dep (eg. in high-aspect ratio trenches).
- Perform photolithography to protect (and prevent plating) in desired areas - areas with no photoresist will be plated.
 - Leave _Open_ the 4 contact points on the edge of the wafer, or some other contact point, for an electrode to make contact to the Seed layer.
 - Optionally use EBR100 to swab away photoresist from the contact points.
- Perform the electroplating on the [Technic SemCon](https://wiki.nanofab.ucsb.edu/wiki/Gold_Plating_Bench 'Gold Plating Bench'), contacting the seed layer with electrodes and executing the program for the desired current/time to achieve the plating thickness (typically microns).
- Strip the photoresist using standard solvents.
- Use the [Oxford Ion Mill](https://wiki.nanofab.ucsb.edu/wiki/CAIBE_(Oxford_Ion_Mill) 'CAIBE (Oxford Ion Mill)') to blanket etch the seed layer all over the wafer (the 100nm removed from the plated regions will be negligible compared to the ~1µm plated).

## [Chemi-Mechanical Polishing (CMP)](https://wiki.nanofab.ucsb.edu/wiki/Chemical-Mechanical_Polisher_(Logitech) 'Chemical-Mechanical Polisher (Logitech)')

_To Be Added_

## [Mechanical Polishing (Allied)](https://wiki.nanofab.ucsb.edu/wiki/Mechanical_Polisher_(Allied) 'Mechanical Polisher (Allied)')

_To Be Added_

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Wet\_Etching\_Recipes&oldid=163675](https://wiki.nanofab.ucsb.edu/w/index.php?title=Wet_Etching_Recipes&oldid=163675)"

[Category](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Processing](https://wiki.nanofab.ucsb.edu/w/index.php?title=Category:Processing&action=edit&redlink=1 'Category:Processing (page does not exist)')