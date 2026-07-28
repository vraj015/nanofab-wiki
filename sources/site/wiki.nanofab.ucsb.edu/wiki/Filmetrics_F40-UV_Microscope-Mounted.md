# Source: https://wiki.nanofab.ucsb.edu/wiki/Filmetrics_F40-UV_Microscope-Mounted

# Filmetrics F40-UV Microscope-Mounted

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Filmetrics_F40-UV_Microscope-Mounted#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Filmetrics_F40-UV_Microscope-Mounted#searchInput)

| 
| Filmetrics F40-UV Microscope-Mounted |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/6/67/Filmetrics_F40-UV_-_system_pic_01.jpg/300px-Filmetrics_F40-UV_-_system_pic_01.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Filmetrics_F40-UV_-_system_pic_01.jpg)

 |
| --- |

 |
| 

| Location | Bay #4 |
| --- | --- |
| Tool Type | [Inspection, Test and Characterization](https://wiki.nanofab.ucsb.edu/wiki/Category:Inspection,_Test_and_Characterization 'Category:Inspection, Test and Characterization') |
| Manufacturer | Filmetrics Inc. |
| Model | F40-UV |
| Description | Microscope-mounted optical reflectometry |
| 
---

 |
| Primary Supervisor | [Aidan Hopkins](https://wiki.nanofab.ucsb.edu/wiki/Aidan_Hopkins 'Aidan Hopkins') |
| (805) 893-2343 |
| [hopkins@ece.ucsb.edu](mailto:hopkins@ece.ucsb.edu) |
| 

---

 |
| Secondary Supervisor | [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') |
| 

---

 |
| Recipes | |

 |

 |
| --- |

## About

The Filmetrics F40-UV is a microscope-mounted thin-film measurement system, allowing you to non-destructively measure thin-film thicknesses in small (patterned) areas on your sample. The microscope is a standard Olympus BHJML metallurgical trinocular microscope. It is an optical reflectometer, acquiring reflection spectra between 400-900nm optical wavelengths (Vis to Near-IR) with a regular halogen microscope light source. The Filmetrics software then performs curve-fitting to determine the thickness and/or refractive index of the measured films.

## Capabilities

- Measure optically transparent thin-films down to ~30nm thickness.
- Microscope Objectives: 10x, 20x, 50x, 100x, 150x
 - Can measure thin-films in few-micron spot.
- Acquire Optical Reflection Spectra from 400-900nm
- Spectrometer/Detector is capable of detecting down to UV ~190nm, but light source does not support this wavelength.
- Reflectivity curve-fitting for thin-film thickness analysis, supporting many common materials (Si3N4, SiO2 dielectrics, Si, GaAs, InP semiconductors, metals, photoresists etc.)
- Approx ≥20nm film transparent measurement up to tens of microns.

## Operating Procedures

- [Quick Start Procedure](https://wiki.nanofab.ucsb.edu/wiki/Filmetrics_F40-UV_Quick_Start 'Filmetrics F40-UV Quick Start')

## Examples

### Good Curve-Fitting

Do not believe your thickness measurements unless the red/blue curves show a reasonably good match!

[![example spectrum curve fit](https://wiki.nanofab.ucsb.edu/w/images/thumb/4/4d/Filmetrics_F40-UV_-_Measurement_screenshot_on_metal_pad_01.PNG/500px-Filmetrics_F40-UV_-_Measurement_screenshot_on_metal_pad_01.PNG)](https://wiki.nanofab.ucsb.edu/wiki/File:Filmetrics_F40-UV_-_Measurement_screenshot_on_metal_pad_01.PNG)

Screenshot showing 10x microscope view and optical spectrum/curve fitting of the SiO2 film thickness on top of Platinum contact metal. This is considered a "reasonable" fit because the curves are very similar, but don't overlay perfectly, giving only reasonable confidence in the reported numbers.

[![example spectrum curve fit](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c6/Filmetrics_F40-UV_-_spectrum_curve_fit_07.jpg/300px-Filmetrics_F40-UV_-_spectrum_curve_fit_07.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Filmetrics_F40-UV_-_spectrum_curve_fit_07.jpg)

A good fit should show the Calculated (red) curve overlay on top of the Measured (blue) curve. This is a very good curve-fit and the reported thickness/index should be accurate.

### Checking whether a dry etch is complete

The F40-UV is very useful for measuring whether a thin-film has been completely removed during a dry etch. This is similar to using [laser monitoring](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring 'Laser Etch Monitoring') during the etch, except that the microscope enables you to measure inside small patterned areas that a laser monitor spot may not fit inside.

In the following example, we are trying to etch away the SiO2 from on top of a Platinum contact metal. The 20x objective allows us to measure the SiO2 thickness on top of the Platinum as we continue to etch in 1 minute increments, measuring in between etches.

Finally, when the SiO2 has been fully removed, we see that we can't get a good fit between the measured (blue) and simulated (red) data.

Since the Platinum layer is thick enough to be opaque to visible light (>50nm), we just modelled this as SiO2 on top of Platinum, ignoring any other materials below the platinum.

Incomplete Dry-Etch, showing some residual SiO2 left. "Goodness of Fit" is close to 1.0 in the results pane, and the red+blue curves match closely so we believe the measurement. | After re-etching, measurement shows bad fit (red and blue curves), and "Goodness of Fit" = 0 in the results pane. The thickness value shown is not real, and this indicates that the SiO2 film has been fully removed since no parameter can give a good fit.

## Other Info

_**Equip > Characterization > [Microscopes](https://wiki.nanofab.ucsb.edu/wiki/Microscopes 'Microscopes')**_ - _see a list of all our microscopes_

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Filmetrics\_F40-UV\_Microscope-Mounted&oldid=160490](https://wiki.nanofab.ucsb.edu/w/index.php?title=Filmetrics_F40-UV_Microscope-Mounted&oldid=160490)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [NOID](https://wiki.nanofab.ucsb.edu/wiki/Category:NOID 'Category:NOID')
- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Inspection, Test and Characterization](https://wiki.nanofab.ucsb.edu/wiki/Category:Inspection,_Test_and_Characterization 'Category:Inspection, Test and Characterization')