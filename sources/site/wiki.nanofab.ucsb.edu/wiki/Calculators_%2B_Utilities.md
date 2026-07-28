# Source: https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities

# Calculators + Utilities

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#searchInput)

_This page lists a few online calculators and utilities that are useful to lab users._

## Fabrication Processes & Converters

- [Example Fab Job tracking on Trello](https://trello.com/b/Oxs8nMlt/example-fabrication-jobs-board)
 - Includes Example Travelers/Process Followers ([MEC](https://en.wikipedia.org/wiki/Manufacturing_execution_system), process documentation+tracking)
 - Includes Example [DOE](https://en.wikipedia.org/wiki/Design_of_experiments) spreadsheets - how to organize a process development experiment according to the scientific method.

- [Thermal Oxide Calculator (BYU)](https://cleanroom.byu.edu/oxidetimecalc/)
- [Thermal Oxide Calculator (Leland Stanford Jr.)](http://www.lelandstanfordjunior.com/thermaloxide.html)
 - _This Thermal Ox calculator allows you to tweak the calculation using the Partial Pressure variable, to match your experimental data._
- [Conversion of Pressure Units (calculatoredge.com)](http://www.calculatoredge.com/optical%20engg/pressure%20converter%20calc.htm)
- [Mean Free Path tables (Pfeiffer Vacuum)](https://www.pfeiffer-vacuum.com/en/know-how/introduction-to-vacuum-technology/fundamentals/mean-free-path/)
- [LelandStanfordJunior.com](http://www.lelandstanfordjunior.com): Film Stress, Ion Implant, Thermal Oxidation, KOH Etching & online curve-fitting

## Material Parameters

- [WebElements: Compounds](https://www.webelements.com/compounds.html)
 - _Boiling points of various compounds can tell you how volatile an etch product may be in a reactive ion etch, or whether they need to be wet-etched instead._
- [Physical Properties of Semiconductors (Ioffe Institute)](http://www.ioffe.ru/SVA/NSM/Semicond/index.html)
- [Kurt J Lesker: Material Deposition Chart](https://www.lesker.com/newweb/deposition_materials/materialdepositionchart.cfm?pgid=0)
 - _Useful info about evaporating and sputtering many materials_
- [Kurt J. Lesker: Sputter Rates](https://www.lesker.com/newweb/ped/rateuniformity.cfm)
 - _Sputter rates of various materials, indicative or hardness and dry etching properties._

## Wet Etching

- [Transene Inc. Chemical Compatibility Chart](http://transene.com/etch-compatibility/)
 - _This table shows common metals and which Transene etchants they are attacked by/impervious to._
- [A.R. Clawson, "Guide to references on III±V semiconductor chemical etching", 2001](http://www.sciencedirect.com/science/article/pii/S0927796X00000279)
 - _Enormous review of published wet etches of many semiconductors and alloys. The only thing it's missing is a hyperlinked table of contents._

## Refractive Indices

_Optical constants of many common materials. Useful for Optical thin-film analysis (ellipsometry/spectroscopic fitting), laser etch monitoring, optical filter/mirror/anti-reflection coating design, photonic devices etc._

- [LuxPop.com](http://luxpop.com/HU_v172.cgi?OpCode=73)
- [RefractiveIndex.info](https://refractiveindex.info)
- [Filmetrics Inc.](https://filmetrics.com/refractive-index-database)
- [Ioffe Institute](http://www.ioffe.ru/SVA/NSM/nk/index.html)

#### Refractive Indices/Dispersion Models for Python Scripts

- [**nk.py (GitHub)**](https://github.com/demisjohn/nk.py) - Python functions for returning _**n**_ (refractive index) & _**k**_ (extinction coefficient) of various NanoFab thin-films at a specified wavelength (aka. optical dispersion models).

## Scripts + Programs

### Analysis Programs

- [AmScope Software](https://www.amscope.com/software-download) - microscope image analysis software
 - AmScope Calibration File containing calibrations for all NanoFab microscopes: [Download Here](https://wiki.nanotech.ucsb.edu/wiki/Images/uploads/2020/AmScopeCalsAll.magn)
 - Also available on _**Nanofiles-SFTP / Manuals / Amscope**_
- [FIJI](https://fiji.sc) - scientific image anaylsis software
 - [The Microscope Measurement Tools plugin](https://wiki.nanofab.ucsb.edu/wiki/FIJI_-_Microscope_Measurement_Tools 'FIJI - Microscope Measurement Tools') has pre-configured calibrations for NanoFab microscopes & SEMs, and allows you to draw length measurements.
 - _Calibrations in this plugin repository are out of date as of microscope upgrades in 2019_.
 - There are many [other useful plugins](https://imagej.net/Category:Plugins), for particle counting, [creating animations](https://stackoverflow.com/questions/6230353/how-to-create-gif-animation-from-a-stack-of-jpgs/37193012#37193012) etc.
- [Gwyddion](http://gwyddion.net) - free analysis software for Atomic Force Microscopes (AFMs) and other 3D data.
 - Sophisticated leveling, slicing, roughness/particulate analysis functions etc.
 - Can open Bruker NanoScope files, from the [AFM](https://wiki.nanofab.ucsb.edu/wiki/Atomic_Force_Microscope_(Dimension_3100/Nanoscope_IVA) 'Atomic Force Microscope (Dimension 3100/Nanoscope IVA)')
- [ProfilmOnline.com (Filmetrics)](https://www.profilmonline.com) - online analysis/storage/sharing of 3D topographical data and images.
 - You can share an interactive 3D render of your [AFM](https://wiki.nanofab.ucsb.edu/wiki/Atomic_Force_Microscope_(Bruker_ICON) 'Atomic Force Microscope (Bruker ICON)') or [Profilm3D](https://wiki.nanofab.ucsb.edu/w/index.php?title=Optical_Profilometer_-_White-Light/Phase-Shift_Interference_(Filmetrics_Profilm3D)&action=edit&redlink=1 'Optical Profilometer - White-Light/Phase-Shift Interference (Filmetrics Profilm3D) (page does not exist)') scans with this tool.
 - [Example AFM Scan](https://www.profilmonline.com/s/cjezAEur8mC2), taken with NanoFab equipment, shared online for interactive analysis (slice, flatten etc.).

## CAD Layout and Mask Design

### CAD Layout Programs

_Use these for designing your lithography mask plates._

#### L-Edit

Powerful multi-layer layout program. Sophisticated object instantiation and array layout, to reduce files sizes and easily push changes to multiple cells.

- UCSB's ECE dept. provides an **academic** license for this software (no industrial users!), email [help@ece.ucsb.edu](mailto:help@ece.ucsb.edu) to obtain the software.
- Windows only.
- See [this **L-Edit Tutorial**](https://wiki.nanotech.ucsb.edu/wiki/Images/uploads/2018/LEdit_GettingStarted_CherryGupta.pdf) for a good starter guide. Written by [Cherry Gupta](https://scholar.google.com/citations?user=qKzZc7AAAAAJ&hl=en), courtesy of [Prof. Sumita Pennathur](https://me.ucsb.edu/people/sumita-pennathur).

#### [KLayout](https://www.klayout.de)

A free, open-source, and fast/simple CAD tool for mask/reticle layout. Also has powerful functions, DRC, scriptiable and can handle very large files (GB's) efficiently.

Download at [klayout.de](https://www.klayout.de/).

- Available on Windows, Mac or \*Nix.
- Fast viewing of layer overlay, overlay multiple files, cell hierarchy, large (>1GB) files etc.
- Supports the same core functionality as L-Edit - hierarchical Cell Instances, arrays, programmable Cells (PCells) etc.
- Scriptable with Python or Ruby, with decent tutorials.
- [**KLayout Design Tips**](https://wiki.nanofab.ucsb.edu/wiki/KLayout_Design_Tips 'KLayout Design Tips'): important info on making "valid" CAD files, and setting up the program for efficient use.
- Univ. of Waterloo QNFCF has produced some good [_**video tutorials on KLayout, here**_](https://www.youtube.com/@qnfcf6093/videos).

#### [LayoutEditor](https://layouteditor.com/)

- Free editor for GDS, OASIS, DXF etc. available on Windows, MacOS, Linux.
- Scriptable with Python, Ruby, C++

#### AutoCAD

Many photomask vendors can accept AutoCAD DWG files, but these can only be opened in AutoCAD (not KLayout or other layout programs). Although AutoCAD can produce a cross-compatible DXF file, we see many design/conversion issues with these files. This is because many shapes and line-types (Curves and Line/polyline/LWLine for example) used in AutoCAD don't convert as expected into the polygons needed for printing. Also the DXF file format itself often creates problems, such as incorrect scaling (undefined units: mm or µm?) or badly-filled/unclosed polygons.

### CAD Design Tips

##### _Cells and Instancing_

All major chip layout programs support "Cells" and similar structures for hierarchical layout. It is highly recommended that you understand and use the concept of "Cells" in your design. This circumvents many problems with enormous file sizes (due to huge numbers of identical polygons), and if used properly, helps tremendously with programming the Stepper lithography machines. Links to documentation below:

- Create a new cell, and instancing that cell: [KLayout Docs : Creating a Cell instance](https://www.klayout.de/doc/manual/create_instance.html)
- Viewing only some levels of the heirachy, to prevent drawing all objects: [KLayout Docs: Viewing Cell Heirarchy](https://www.klayout.de/doc/manual/hier.html)

##### _File Types_

OASIS files tend to be much smaller than GDS files, and they also save the Layer Names (not just number). Alternatively, in KLayout the function **File > Save Session** will save the entire view including layer styles and window/zoom locations will be saved. You can share this file, as the entire design file is embedded within it, but it may not be as robust between KLayout versions.

DXF Files can often cause problems because the format varies widely depending on the program they are exported from. For example, DXF can lose the "scaling" causing polygons to be 1000x larger than expected, or unexpectedly cause some shares to get filled in.

##### [_KLayout Design Tips_](https://wiki.nanofab.ucsb.edu/wiki/KLayout_Design_Tips 'KLayout Design Tips')

See the above page for important info on making "valid" CAD files, and setting up KLayout for efficient use.

##### _Handling very large files_

If you will be generating millions of identical shapes (eg. repeating array of circles), the file size can quickly become enormous due to all the stored polygon points. You can reduce the number of polygon points stored by:

1. Reduce the number of points in each shape/circle if possible.
2. Use Cell instancing so that only one, or a few, polygons are defined, and that same polygon is then only referenced as a repeating Cell instance. (See above for tutorials).
3. The OAS file type generates much smaller files, and most photomask vendors can accept this. Photomask vendors are used to handling large files.
4. Photomask vendors are able to take multiple files and insert them into the final reticle – you just need to provide a clear schematic showing the exact insertion coordinates for each file (with respect to the origin of each file). They can also do some boolean operations (for a fee).

### Example CAD File

Here is an example CAD file, showing the use of Layers and Cells, designed in KLayout. The device is fictional, for illustrative purposes only.

- [CAD\_Tutorial\_for\_Reticle\_v1.OAS](https://wiki.nanotech.ucsb.edu/w/images/a/ae/CAD_Tutorial_for_ASML_Reticle_v1.OAS) , or [GDS version](https://wiki.nanofab.ucsb.edu/w/images/0/0f/CAD_Tutorial_for_ASML_Reticle_v1_GDS.gds 'CAD Tutorial for ASML Reticle v1 GDS.gds') (_Demis D. John_)
- Cell "**Device\_Layout**" shows a single device, with each _Layer_ overlaid as it would be in a fabricated device. Each Layer (eg. a "process step" such as Mesa etch, Pad Metal etc.) is placed into it's own Cell.

[![screenshot of KLayout view of Device_Layout](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/97/CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png/530px-CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png)](https://wiki.nanofab.ucsb.edu/wiki/File:CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png)

"Device\_Layout" Cell showing as the "top cell"

- Every Cell's _Origin_ (0,0) lies on top of one another in the final _Device\_Layout_.
 - One way this can be accomplished is by selecting the objects/polygons you want to make into a new Cell, then use the function **Edit >** **Selection > Make Cell**, and _uncheck_ the "_Put Origin at..._" checkbox, so the new Cell maintains the same origin as the original view.
- The Cell "**Reticle\_Layout**" can be exported by itself (right-click the Cell name), for sending to the photomask manufacturer.
 - [Here is an example GDS file (download)](https://wiki.nanotech.ucsb.edu/w/images/3/34/DEMISJAN2020_-_Reticle_Layout_v1.GDS) for submission to the photomask manufacturer, with all objects moved to a single Layer.
- See the [Stepper Mask Making Guidelines page](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Mask-Making_Guidelines_(Generic) 'Stepper Mask-Making Guidelines (Generic)') for an example of how to program this Reticle into an ASML Stepper job.

#### Advanced Stepper Mask Layout

- [CAD\_Tutorial\_for\_ASML\_Reticle\_v2\_DEMIS-DOE.OAS](https://wiki.nanofab.ucsb.edu/w/images/2/23/CAD_Tutorial_for_ASML_Reticle_v2_DEMIS-DOE.OAS 'CAD Tutorial for ASML Reticle v2 DEMIS-DOE.OAS') - example CAD file for reticle with many design variations.
 - Cell "_**Reticle\_Layout**_" shows the mask that would be printed by a photomask vendor. You would print **Layers 1,2 and 3** onto a single mask plate, with the CAD file origin at the center of the mask plate (no automatic centering).
 - Cell "_**Wafer\_Layout**_" shows an estimation/"simulation" of design variations to be exposed on the wafer. It is only a "simulation" because the real layout would be programmed on the Stepper tool itself, which may make changes (such as automatically filling to the wafer's edge).
- [ASML\_Reticle\_Programming\_Params\_-\_DEMIS-DOE\_v1.xlsx](https://wiki.nanofab.ucsb.edu/w/images/5/56/ASML_Reticle_Programming_Params_-_DEMIS-DOE_v1.xlsx 'ASML Reticle Programming Params - DEMIS-DOE v1.xlsx') - stepper programming sheet for the above CAD file, for typing in the mask's _**Images**_ into the Stepper software.

### CAD Files & Templates

#### General CAD files for Lithography

- [Vented Font (GDS)](https://wiki.nanofab.ucsb.edu/w/images/f/f8/Vented_font_DDJ.gds 'Vented font DDJ.gds') - a font good for liftoff (no enclosed holes). (Designed by [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))
 - See [this comment](https://www.klayout.de/forum/discussion/comment/6919/#Comment_6919) for instructions on installing the font into KLayout.

 [![Screenshot of Vented_font_DDJ.gds](https://wiki.nanofab.ucsb.edu/w/images/thumb/6/6f/Vented_font_screnshot.jpg/200px-Vented_font_screnshot.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Vented_font_screnshot.jpg)

 Vented font schematic.

- [Alignment/Registration Vernier Scales (GDS)](https://wiki.nanofab.ucsb.edu/w/images/a/a8/Vernier_Template.gds 'Vernier Template.gds') - used to measure the misalignment between different layers (step=0.1um). (Designed by [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))
 - [How to use a Vernier Scale (UC Berkeley)](http://www-inst.eecs.berkeley.edu/~ee143/fa10/lab/vernier.pdf)

 [![screenshot of vernier_template.gds CAD file](https://wiki.nanofab.ucsb.edu/w/images/thumb/c/c4/Vernier_Template_v2_screenshot.jpg/200px-Vernier_Template_v2_screenshot.jpg)](https://wiki.nanofab.ucsb.edu/wiki/File:Vernier_Template_v2_screenshot.jpg)

 Vernier Template schematic.

- [Resolution Test structures](https://wiki.nanofab.ucsb.edu/w/index.php?title=Resolution_Test_structures&action=edit&redlink=1 'Resolution Test structures (page does not exist)') - _**To Be Added**_

#### Contact Aligners

- Alignment Marks for Contact Aligners:
 1. [CNF Contact Marks](https://www.cnfusers.cornell.edu/contact_litho_alignment_keys#:~:text=Standard%20Contact%20Alignment%20Mark) - designed by the Cornell Nanoscale Science & Technology Facility staff.
 - "_Polygons are Clear_" polarity, so 2nd layer has transparent region around alignment mark.
 2. Male/female alignment marks with vernier (step=0.5um): [OASIS](https://wiki.nanofab.ucsb.edu/w/images/6/6d/Contact-AlignMarks_Vernier_DemisDJohn_v5.oas 'Contact-AlignMarks Vernier DemisDJohn v5.oas') / [GDS](https://wiki.nanofab.ucsb.edu/w/images/3/3d/Contact-AlignMarks_Vernier_DemisDJohn_v5.gds 'Contact-AlignMarks Vernier DemisDJohn v5.gds') format (Designed by [Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))
 - Contains 3 separate Cells, as illustrated in the image below.
 - 2nd layer has cells with both polarities (positive and negative, with window for viewing during alignment)

[![screenshot of overlaid alignment marks](https://wiki.nanofab.ucsb.edu/w/images/thumb/f/f9/Contact-AlignMarks_Vernier_DemisDJohn_v5_screenshot_overlay.png/308px-Contact-AlignMarks_Vernier_DemisDJohn_v5_screenshot_overlay.png)](https://wiki.nanofab.ucsb.edu/wiki/File:Contact-AlignMarks_Vernier_DemisDJohn_v5_screenshot_overlay.png)

Overlay of Lyr1 + Lyr2 ([Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))

[![screenshot of Contact-AlignMarks_Vernier_DemisDJohn_v5.oas](https://wiki.nanofab.ucsb.edu/w/images/thumb/2/22/Contact-AlignMarks_Vernier_DemisDJohn_v3_Screenshot.png.png/672px-Contact-AlignMarks_Vernier_DemisDJohn_v3_Screenshot.png.png)](https://wiki.nanofab.ucsb.edu/wiki/File:Contact-AlignMarks_Vernier_DemisDJohn_v3_Screenshot.png.png)

Alignment Mark with Vernier, each version in it's own Cell. ([Demis D. John](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John'))

#### GCA Stepper

- [Stepper Mask-Making Guidelines (Generic)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Mask-Making_Guidelines_(Generic) 'Stepper Mask-Making Guidelines (Generic)')

- [GCA Photomask Template](https://wiki.nanofab.ucsb.edu/wiki/File:GCA_Stepper_MaskPlate_Master-DarkField_5x.gds 'File:GCA Stepper MaskPlate Master-DarkField 5x.gds'): Dark-field (polygons/objects are clear) at 5x Magnification (GDS)
 - _This template is designed to be submitted to the photomask vendor to print as-is, no scaling applied._
 - _Insert your designs into the template as Instances scaled UP by 5x._
 - _During exposure, set the blades to 90/90 to block out AutoStep200 DFAS openings_
- [GCA Global Alignment Mark CAD File (GDS)](https://wiki.nanofab.ucsb.edu/w/images/9/92/GCA_Global_Mark.gds 'GCA Global Mark.gds')
- [GCA Local Alignment Mark (GDS)](https://wiki.nanofab.ucsb.edu/wiki/File:GCA_Local_Alignment_Mark.gds 'File:GCA Local Alignment Mark.gds')
- [GCA Local Alignment Mark Dotted (GDS)](https://wiki.nanofab.ucsb.edu/wiki/File:GCA_Local_Alignment_Mark_Dotted.gds 'File:GCA Local Alignment Mark Dotted.gds') - helps for low-contrast topography

#### ASML Stepper

- [Stepper Mask-Making Guidelines (Generic)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Mask-Making_Guidelines_(Generic) 'Stepper Mask-Making Guidelines (Generic)')
- [ASML-specific Mask Making Guidelines](https://docs.google.com/document/d/1b9YT11RPsl-UlLvN74hrQvG01OcYDL16r6I5lPOlBEo/edit?usp=sharing) - _Access is restricted to trained users only._
- [Example Reticle/Mask CAD File](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#Example_CAD_File), designed in [KLayout](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#KLayout).
- "DEMIS\_DOE" - [Example Reticle CAD File](https://wiki.nanofab.ucsb.edu/w/images/2/23/CAD_Tutorial_for_ASML_Reticle_v2_DEMIS-DOE.OAS) for many design variations, and accompanying [stepper-programming worksheet](https://wiki.nanofab.ucsb.edu/w/images/5/56/ASML_Reticle_Programming_Params_-_DEMIS-DOE_v1.xlsx).

#### Heidelberg MLA150

- [MLA150 - CAD Files and Templates](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_CAD_Files_and_Templates 'MLA150 - CAD Files and Templates')

#### Other sources of lithography CAD files

- [MEMS Exchange](https://www.mems-exchange.org/users/litho-templates/) - has some useful alignment markers, registration/alignment verniers etc.
- [EPFL CMi](https://www.epfl.ch/research/facilities/cmi/process/photolithography/layout-design/) - CMi layout template has some useful guidelines and resolution test structures.

## General Calculators

- [Anaconda Python](https://www.anaconda.com/download/)
 - A free Matlab-like IDE and GUI, using the Python language. The _**Spyder**_ interface is modeled after Matlab.
 - Includes the scientific Python libraries needed for array math (numpy), plotting (matplotlib), data science (pandas) and many others. Many open-source packages are available to extend capabilities. The [PyVisa](https://pyvisa.readthedocs.io/en/stable/) module adds equipment control capabilities for automated measurements.

- [Octave Online Interpreter (online-utility.org)](https://www.online-utility.org/math/math_calculator.jsp)
 - A Matlab-like command-line interface, powered by Python Octave.

- [Wolfram Alpha](http://www.wolframalpha.com)
 - A versatile online interpreter/calculator, allowing calculations such as "Volume of 1.5g of Silicon", "melting point of SiO2" or "520°C in Fahrenheit".

## Python Scripts

_These scripts are best run in the [Spyder IDE](https://pythonhosted.org/spyder/installation.html), which is easily installed via [Anaconda](https://www.anaconda.com/download/), [Python(X,Y)](http://python-xy.github.io)._

**If you use/modify these scripts in a publication, please consider citing the author(s).** See our [publication policy](https://wiki.nanofab.ucsb.edu/wiki/Frequently_Asked_Questions#Authorship_on_Publications 'Frequently Asked Questions') for more info.

#### [Keithley I-V Sweep](https://github.com/demisjohn/Keithley-I-V-Sweep)

- Sweep voltage and plot current vs. voltage using a Keithley SMU.
- Already installed at the Probe Station in Bay 4, and on the QFI Thermal Microscope (Use _**Spyder (Anaconda Python)**_ to run).
- Requires the [pyvisa](https://pyvisa.readthedocs.io/en/stable/) python module.

#### [QFIScope Thermal Analysis (Demis D. John)](https://github.com/demisjohn/QFI-Scope-Thermal-Analysis)

- Import 2D temperature data from the [IR Thermal Microscope (QFI)](https://wiki.nanofab.ucsb.edu/wiki/IR_Thermal_Microscope_(QFI) 'IR Thermal Microscope (QFI)') and plot temperature profiles at user-specified locations.
- Already installed on the QFI Infrared Microscope.

#### [Laser Etch Monitor Simulation in Python (Demis D. John)](https://wiki.nanofab.ucsb.edu/wiki/Laser_Etch_Monitor_Simulation_in_Python 'Laser Etch Monitor Simulation in Python')

- Simulate your laser endpoint signal as you dry-etch through a stack of thin-film layers, using an open-source electromagnetics module.

#### [Optical Constants of Nanofab Films - nk.py (Demis D. John)](https://github.com/demisjohn/nk.py)

- Python functions for returning _**n**_ (refractive index) & _**k**_ (extinction coefficient) of various NanoFab thin-films at a specified wavelength (aka. optical dispersion models)

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Calculators\_%2B\_Utilities&oldid=163669](https://wiki.nanofab.ucsb.edu/w/index.php?title=Calculators_%2B_Utilities&oldid=163669)"