# Source: https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring

# Laser Etch Monitoring

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring#searchInput)

| 
| Laser Etch Monitoring |
| --- |
| 
| 
[![](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/9d/Intellemetrics_LEP500_Photo.jpg/144px-Intellemetrics_LEP500_Photo.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Intellemetrics_LEP500_Photo.jpg)

 |
| --- |

 |
| 

| Tool Type | [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch') |
| --- | --- |
| Location | ICP1, ICP2, Fluorine Etcher, DSE-iii, Oxford Cobra |
| Supervisor | [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') |
| Supervisor Phone | (805) 893-5934 |
| Supervisor E-Mail | [demis@ucsb.edu](mailto:demis@ucsb.edu) |

| Description | Laser Endpoint Detection for Dry Etching |
| --- | --- |
| Manufacturer | Intellemetrics |
| Model | LEP 500 |
| **[Dry Etch Recipes](https://wiki.nanofab.ucsb.edu/wiki/Dry_Etching_Recipes 'Dry Etching Recipes')** |

 |

 |
| --- |

## Overview

A number of our dry etching systems have Laser Etch monitors installed, for "endpoint detection". These systems allow you to end your etch at a known etch depth, or within a certain layer (with some caveats). They provide optical feedback "live" during the etch, allowing you to make the decision to terminate the etch once a target layer has been removed. This nearly eliminates the need to calibrate etch rates or to use timed etching only, which is especially important in our lab where etch rates can vary depending on the previous etches performed in the chamber.

### Theory of Operation

Laser Etch monitoring works similarly to optical thin-film measurement via reflectivity spectra (eg. like our [Filmetrics systems](https://wiki.nanofab.ucsb.edu/wiki/Optical_Film_Spectra_%2B_Optical_Properties_(Filmetrics_F10-RT-UVX) 'Optical Film Spectra + Optical Properties (Filmetrics F10-RT-UVX)') - also similar to the [Woollam ellipsometer](https://wiki.nanofab.ucsb.edu/wiki/Ellipsometer_(Woollam) 'Ellipsometer (Woollam)'), but different technique). However, instead of varying the optical wavelength and measuring a fixed thin-film, we measure a constant wavelength and a thin-film that is getting thinner as it is etched. Thus, similar to the thin-film measurements, you can only measure a useful signal when the optical properties (reflection or interference) change during your etch. So _if_ you can measure the start/end etch points with a Filmetrics spectrometer, then you could also use Laser Endpoint Monitor to perform the stop "live" during your etch.

For example, etching from high-reflectivity Aluminum to Lower reflectivity Silicon will usually give you a clear drop showing that your Aluminum has been fully etched-through.

Etching films that are transparent at the laser monitor wavelength (670nm on most) produces a sinusoidal signal due to optical wave interference, which gives you numerous possible stopping points to end the etch upon. See the [examples](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitoring#Examples) below.

##### Limitations

Spot Size

Ideally the entire laser spot should fit inside an etched area of your wafer. The exact spot size varies on different systems based on the distance between Wafer and Laser. For the Intellemetrics systems, an open etched area of about 500 µm or larger is generally adequate to line up your laser spot. The larger the easier the alignment will be.

You also want to make sure that the laser monitor etched area is accessible to the laser on the system you are using. Please note the laser location on the dry accurate you are targeting, and to make your alignment easier, it may be beneficial to repeat the laser monitoring region on multiple die.

Layer Requirements

Because the method is based on optical interference of the incoming beam with a reflected beam, there must be some reflection of the beam by an embedded layer in order to detect an interferometric signal.  Thus, the technique _does not help when etching into a substrate_, but only when stopping within a few microns of a layer boundary.  These layer boundaries must have a refractive index difference in order to reflect the light.

The layered materials should have some transparency at the monitor wavelength of 670 nm, or exhibit a significant change in reflectivity upon etching. Layers that absorb the laser wavelength will still produce an interference signal, but only once those layers are etched thin enough to be partially transparent (eg. ~50nm for Si). You can endpoint on the removal of a metal layer, such as Al, since the reflectivity will drop significantly when the Al is fully removed.

Uniformity

Etch uniformity must still be accounted for. The laser monitor will indicate the depth at the specified laser spot, but the user must account for etch rate variations across the wafer (eg. higher etch rate at the edges of a mounted piece). Users typically will overetch past the endpoint to account for this.

## Procedures

### General Procedure

The basic method for performing an etch with laser monitoring endpoint, is as follows:

1. Simulate or estimate what the laser monitor trace will look like, decide when to stop the etch according to the laser monitor plot.
2. Mount the sample such that the laser will be able to reach a region to monitor the etch - typically ~100-300µm wide area.
3. Load sample into chamber - wafer transfer **only**, no etch.
4. Align Laser onto area to monitor using co-axial microscope.
5. Start laser power monitoring/logging.
6. Start Etch (time set longer than expected etch time) - etch only, no wafer transfers.
 1. Closely observe laser monitor plot, comparing to known/simulated plot.
7. Use "Next Step" or "End Step" when appropriate laser monitor trace is reached. Wait for process to complete any final steps.
8. Transfer wafer out of chamber.
9. Save laser monitor data, turn off laser & microscope illumination.

### Specific Procedures

Procedures for specific machines are found on the following pages:

- [Intellemetrics Laser Etch Monitor Procedure - Panasonic ICP Etchers](https://wiki.nanofab.ucsb.edu/wiki/Intellemetrics_Laser_Etch_Monitor_Procedure_for_Panasonic_ICP_Etchers 'Intellemetrics Laser Etch Monitor Procedure for Panasonic ICP Etchers')
 - Installed on [Panasonic ICP #1](https://wiki.nanofab.ucsb.edu/wiki/ICP_Etch_1_(Panasonic_E626I) 'ICP Etch 1 (Panasonic E626I)') & [ICP #2](https://wiki.nanofab.ucsb.edu/wiki/ICP_Etch_2_(Panasonic_E640) 'ICP Etch 2 (Panasonic E640)')
- [Intellemetrics Laser Etch Monitor Procedure - Plasma-Therm Etchers](https://wiki.nanofab.ucsb.edu/wiki/Intellemetrics_Laser_Etch_Monitor_Procedure_for_Plasma-Therm_Etchers 'Intellemetrics Laser Etch Monitor Procedure for Plasma-Therm Etchers')
 - Installed on [Plasma-Therm DSE-iii](https://wiki.nanofab.ucsb.edu/wiki/DSEIII_(PlasmaTherm/Deep_Silicon_Etcher) 'DSEIII (PlasmaTherm/Deep Silicon Etcher)') and [Fluorine ICP Etcher](https://wiki.nanofab.ucsb.edu/wiki/Fluorine_ICP_Etcher_(PlasmaTherm/SLR_Fluorine_ICP) 'Fluorine ICP Etcher (PlasmaTherm/SLR Fluorine ICP)')
- Intellemetrics Laser Etch Monitor - Installed on [Oxford ICP Etcher](https://wiki.nanofab.ucsb.edu/wiki/Oxford_ICP_Etcher_(PlasmaPro_100_Cobra) 'Oxford ICP Etcher (PlasmaPro 100 Cobra)')
 - _Very similar procedure as PlasmaTherm tools. This one is an invisible 980nm nIR laser, for III-V etching._
- [Horiba Laser Etch Monitor Procedure for Unaxis VLR](https://wiki.nanofab.ucsb.edu/w/index.php?title=Horiba_Laser_Etch_Monitor_Procedure_for_Unaxis_VLR&action=edit&redlink=1 'Horiba Laser Etch Monitor Procedure for Unaxis VLR (page does not exist)')
- [Custom Laser Etch Monitor Procedure for RIE#2](https://wiki.nanofab.ucsb.edu/w/index.php?title=Custom_Laser_Etch_Monitor_Procedure_for_RIE&action=edit&redlink=1 'Custom Laser Etch Monitor Procedure for RIE (page does not exist)')
- [Laser Etch Monitor Procedure for RIE5](https://wiki.nanofab.ucsb.edu/w/index.php?title=Laser_Etch_Monitor_Procedure_for_RIE5&action=edit&redlink=1 'Laser Etch Monitor Procedure for RIE5 (page does not exist)')

### Video Training

```
You may self-train on the Laser Monitors with the below video. Please contact Demis for any additional questions or hands-on help.
```

- [**Video Training for Intellemetrics LEP500 Laser Etch Monitors**](https://gauchocast.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c0cec10a-3498-40a2-a7ca-acdb0068d89f)
 - Applies to Plasma-Therm Fluorine ICP (SLR) & DSE-iii, Oxford Cobra, Panasonic ICP#1 and ICP#2.

## Examples

### Monitoring Photoresist Etch Rate

Even if you don't use the laser monitor to determine when your etched material is removed, monitoring the photoresist mask alone is very helpful. For example, you can known exactly what time the photoresist is fully etched through during an etch (even if by accident), allowing you to stop the etch at that time, and still determine selectivity if desired.

[![example of photoresist monitor during etch.](https://wiki.nanofab.ucsb.edu/w/images/thumb/6/65/ARC_etch_%2B_Cr_etch_-_UV6_at_2krpm_%28900nm%29_survived_v2_-_screenshot.jpg/900px-ARC_etch_%2B_Cr_etch_-_UV6_at_2krpm_%28900nm%29_survived_v2_-_screenshot.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:ARC_etch_%2B_Cr_etch_-_UV6_at_2krpm_(900nm)_survived_v2_-_screenshot.jpg)

Monitoring photoresist during two sequential etches: (1) ARC Etch (short O2 etch) from 100sec→120sec, and (2) subsequent Chromium etch (Cl2/O2) from 180sec until the etch completed at 500 sec. Plot shows that the photoresist survived - the sinusoid continued until the etch stopped, indicating that photoresist was still present and being etched.

[![annotated laser monitor plot of PR during a 3-step etch.](https://wiki.nanofab.ucsb.edu/w/images/thumb/8/8a/Annotated_PR_etch_-_Om1000_03_-_ARC_%2B_Cl_%2B_PR_etch_v1.jpg/900px-Annotated_PR_etch_-_Om1000_03_-_ARC_%2B_Cl_%2B_PR_etch_v1.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Annotated_PR_etch_-_Om1000_03_-_ARC_%2B_Cl_%2B_PR_etch_v1.jpg)

Monitoring the photoresist during a 3-step etch. Etch (1) Etches the Anti-Reflection underlayer (BARC) with O2, (2) etches Chromium with Cl2/O2 gases, and (3) intentionally etches the photoresist quickly with O2 to remove it fully. Manually Ended the step 30 sec after the plot showed the PR was fully removed, to account for any nonuniformity across the wafer.

### Substrate Temperature Stabilization

We have found that double-side polished epitaxial substrates can show an optical interference during the warm-up phase. If you see this, you need to wait until the substrate temperature has stabilized and the laser interference trace stops changing. (Thanks to [Joel Guo](https://optoelectronics.ece.ucsb.edu/node/782), [Bowers Group](https://optoelectronics.ece.ucsb.edu/))

[![laser monitor trace showing strogn oscillations gradually reducing after 8 min](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/9e/LaserMon_-_Temp_Stabilize_JoelGuo_-_240725_noGas_hold200C_InPepi_DSP.png/520px-LaserMon_-_Temp_Stabilize_JoelGuo_-_240725_noGas_hold200C_InPepi_DSP.png)](https://wiki.nanofab.ucsb.edu/wiki/File:LaserMon_-_Temp_Stabilize_JoelGuo_-_240725_noGas_hold200C_InPepi_DSP.png)

Double-side polished InP epitaxial piece sitting on a carrier at 200°C, strong laser traces coming from the substrate warming up. The laser trace stabilizes at around 500 sec (~8min). (Courtesy [Joel Guo](https://optoelectronics.ece.ucsb.edu/node/782), [Bowers Group](https://optoelectronics.ece.ucsb.edu/))

## References

_See the following pages for more information about laser endpoint detection._

- [Intellemetrics LEP](http://www.intellemetrics.com/LEP.htm)
 - _The Intellemetrics Manuals are available on the tool computers in the lab - you can copy these to your Nanofiles Sync folder to access them remotely._
- [Simulation of Laser Endpoint Signal in Python](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitor_Simulation_in_Python 'Laser Etch Monitor Simulation in Python')

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Laser\_Etch\_Monitoring&oldid=162125](https://wiki.nanofab.ucsb.edu/w/index.php?title=Laser_Etch_Monitoring&oldid=162125)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [NOID](https://wiki.nanofab.ucsb.edu/wiki/Category:NOID 'Category:NOID')
- [Tools](https://wiki.nanofab.ucsb.edu/wiki/Category:Tools 'Category:Tools')
- [Dry Etch](https://wiki.nanofab.ucsb.edu/wiki/Category:Dry_Etch 'Category:Dry Etch')