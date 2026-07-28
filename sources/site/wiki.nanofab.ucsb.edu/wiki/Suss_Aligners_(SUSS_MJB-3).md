# Source: https://wiki.nanofab.ucsb.edu/wiki/Suss_Aligners_(SUSS_MJB-3)

# Suss Aligners (SUSS MJB-3)

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Suss_Aligners_(SUSS_MJB-3)#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Suss_Aligners_(SUSS_MJB-3)#searchInput)

| 
| Suss Aligners (SUSS MJB-3) |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/5/56/SussAligner.jpg/300px-SussAligner.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:SussAligner.jpg)

 |
| --- |

 |
| 

| Location | Bay 6 |
| --- | --- |
| Tool Type | [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography') |
| Manufacturer | Karl Suss America |
| Description | Mask Aligner - MJB 3 UV400 |
| 
---

 |
| Primary Supervisor | [Lee Sawyer](https://wiki.nanofab.ucsb.edu/wiki/Lee_Sawyer 'Lee Sawyer') |
| (805) 893-2123 |
| [lee\_sawyer@ucsb.edu](mailto:lee_sawyer@ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Bill Millerski](https://wiki.nanofab.ucsb.edu/wiki/Bill_Millerski 'Bill Millerski') |
| 

---

 |
| Recipes | |

 |

 |
| --- |

## About

We have two high-performance mask aligners for contact exposure processes. They are manual mechanical systems alignment, contact/proximity, with exposure shuttered by a timer. The resolution (depending on contact mode, optics and exposure wavelength and "operator technique") is into the submicron region. (See descriptions for our "Std." and "IR" units).

Our units are configured for the near-UV window (365 and 405 nm). All units have the "vacuum contact" option extending resolution to ~0.7 microns. Higher resolution optic systems that can be supplied by Suss are given below. The standard soft and hard contact modes of mechanical and pneumatic pressure respectively, give resolution to ~1 micron.

Exposures can be done on substrates from small "piece parts" of less than 1 cm square to substrates of 3 inch diameter or square. Masks up to 4 inches in size can be used although only 3” x 3” of this area is usable. A 4” wafer can be exposed with the system. However, only 3” x 3” will be exposed on the wafer and vacuum mode is unavailable.

#### Backside Alignment

On the Standard MJB-3, special black chucks may be used for optically transparent materials, allowing you to view through the wafer.

For backside alignment through opaque materials such as Si or GaAs, our IR aligner has backside infrared illumination (halogen bulb) through these black chucks. An IR camera is installed to view the infrared image.

Using a filter, the IR system can be configured for I-line (350 nm) only, assisting in resolution.

## Detailed Specifications

- Wafer size: 3" max. for vacuum mode; 4” for soft contact (3” x 3” exposure area)
- Substrate size: 3" x 3" max.
- Wafer / substrate thickness: 0-4.5 mm
- Mask plate size: 4" x 4" x 0.090", typically soda-lime glass. Smaller (eg. 3") is also acceptable.
- Exposure optics:
 - Standard unit (Aligner #1): 350-450 nm/200 W mercury lamp
 - IR unit: 280-450 nm/200 W mercury lamp (can filter to 350 nm)
- Additional manufacturer options (none installed on our systems):
 - DUV (polychromatic): 240-260 nm/350 W Cd-Xe lamp; 0.2 micron resolution (PMMA)
 - DUV (monochromatic): 248 nm/KrF excimer laser; 0.3 micron resolution (PMMA)
 - 193 nm/ArF excimer laser; 0.2 micron resolution (PMMA)
- Uniformity:
 - ±3% over 2" diameter
 - ±5% over 3" diameter
- Min. Feature Size:
 - Approx.

### IR Aligner

- Backside illumination with halogen bulb & transparent chuck
- Infrared camera and computer for imaging.
- Through-wafer alignment and/or inspection.
- Design your alignment marks according to this field of view:

[![Screenshto of IR camera showing front-to-back alignment](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/cd/IR_Alignment_check_01_-_crop.png/300px-IR_Alignment_check_01_-_crop.png)](https://wiki.nanofab.ucsb.edu/wiki/File:IR_Alignment_check_01_-_crop.png)

MJB-IR front-to-back alignment check through Silicon substrate, with one square on the front, aligned to few-mm photoresist pattern on the backside. 2025-11-19. (Credit: [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))

### Exposure Optical Spectrum with No Filter

[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/1/1d/DUV-Spectra-No-Filter.png/300px-DUV-Spectra-No-Filter.png)](https://wiki.nanofab.ucsb.edu/wiki/File:DUV-Spectra-No-Filter.png)

Aligner with No Filter

### Exposure Optical Spectrum with Filter for i-line Exposure

[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/6/65/DUV-Spectra-With-Filter.png/302px-DUV-Spectra-With-Filter.png)](https://wiki.nanofab.ucsb.edu/wiki/File:DUV-Spectra-With-Filter.png)

Aligner with Filter for i-line Exposure

## Operating Procedures

- [MJB-3 Standard Operating Procedure](https://wiki.nanotech.ucsb.edu/wiki/images/d/de/MJB_3_SOP.pdf)
- [MJB-3 IR Camera Operation](https://wiki.nanotech.ucsb.edu/w/images/7/70/MJB_3_IR_Camera_SOP_Rev_B.pdf)
- [MJB-3 IR Alignment Mode Conversion](https://wiki.nanotech.ucsb.edu/w/images/1/11/MJB_3_IR_Alignment_Mode_Conversion.pdf)

### Mask Plate Info

- [Mask Making Guidelines - Contact Masks](https://wiki.nanofab.ucsb.edu/wiki/Mask_Making_Guidelines_for_Contact_Aligners 'Mask Making Guidelines for Contact Aligners') - _in progress_
- [Photomask Ordering Procedure for UCSB Users](https://wiki.nanofab.ucsb.edu/wiki/Photomask_Ordering_Procedure_for_UCSB_Users 'Photomask Ordering Procedure for UCSB Users') - see this page for how to submit your order into the purchasing system.

### CAD Files

_For designing your mask plates._

- Male/female alignment marks (GDS): [MA6-FrontBack\_AlignMarks\_only.gds](https://wiki.nanofab.ucsb.edu/w/images/6/67/MA6-FrontBack_AlignMarks_only.gds 'MA6-FrontBack AlignMarks only.gds')
- [CAD Layout Programs](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Layout_Programs 'Calculators + Utilities')
- [CAD Design Tips](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Design_Tips 'Calculators + Utilities')
- [CAD Files & Templates](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Files_.26_Templates 'Calculators + Utilities') - alignment markers, verniers and other useful CAD objects

## Recipes

- Recipes > Lithography > Photolithography Recipes > [**SUSS MJB-3**](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Suss_Aligners_.28SUSS_MJB-3.29 'Contact Alignment Recipes')
 - _Starting recipes for various I-Line photoresists, positive and negative._
- [Photolithography - Manual Edge-Bead Removal Techniques](https://wiki.nanofab.ucsb.edu/wiki/Photolithography_-_Manual_Edge-Bead_Removal_Techniques 'Photolithography - Manual Edge-Bead Removal Techniques')
 - Edge bead removal helps improve resolution and alignment quality.

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Suss\_Aligners\_(SUSS\_MJB-3)&oldid=163525](https://wiki.nanofab.ucsb.edu/w/index.php?title=Suss_Aligners_(SUSS_MJB-3)&oldid=163525)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [NOID](https://wiki.nanofab.ucsb.edu/wiki/Category:NOID 'Category:NOID')
- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography')