# Source: https://wiki.nanofab.ucsb.edu/wiki/Tutorials

# Tutorials

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Tutorials#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Tutorials#searchInput)

The following are various tutorials from our NanoFab Wiki, collected here for your convenience.

## General Fabrication

- [Processing - How Do I…?](https://wiki.nanofab.ucsb.edu/wiki/Processing_-_How_Do_I%E2%80%A6%3F 'Processing - How Do I…?') ← This page attempts to list common solutions to fabrication issues our lab users often run into.
- [Design of Experiments: Taguchi/L9 DOE methods](https://drive.google.com/file/d/1B-Xg254T-RdALisnms0jvpJQ34i5TNXN/view) - [Gopi](https://wiki.nanofab.ucsb.edu/wiki/Gopikrishnan_G_M 'Gopikrishnan G M') explains how to identify trends in your process, using multi-variable experiments (to minimize the number of experiments). Do this when you don't have a good physical understanding of how the process variables interact.

## Fabrication Tracking and Process Design

Designing experiments, tracking your fabrication steps/process improvements, and keeping track of your results are key to achieving repeatable and improved results!

[**Processing: Experiment Setup**](https://wiki.nanofab.ucsb.edu/wiki/Processing_-_How_Do_I%E2%80%A6%3F#Experiment_Setup 'Processing - How Do I…?')

See the above ↑ tutorial pages for examples of:

- [Process Travelers/RunCards/Followers](https://wiki.nanofab.ucsb.edu/wiki/Processing_-_How_Do_I%E2%80%A6%3F#Travelers_(aka._RunCards,_Process_Followers,_Work_Instructions) 'Processing - How Do I…?') - _Write your process and track what you actually did during the fab_
- [Design of Experiments](https://wiki.nanofab.ucsb.edu/wiki/Processing_-_How_Do_I%E2%80%A6%3F#Design_of_Experiments_(DOE) 'Processing - How Do I…?') - _Develop/optimize a fab step_
- [Manufacturing Execution Systems](https://wiki.nanofab.ucsb.edu/wiki/Processing_-_How_Do_I%E2%80%A6%3F#Tracking_your_processes 'Processing - How Do I…?') - _Track all your designs, fab runs and experiment results, so you can iterate._

Tracking to-do and completed tasks.Example Job Folder on Google Drive with in-process traveler, microscope/SEM images, testing results etc. | Example job card for a fabrication run.

## CAD/Drawing Mask Plates

Here are pages to help you design your devices in drawing programs, and make photomasks (aka. "masks" or "reticles") for various systems in our lab.

[![screenshot of KLayout view of Device_Layout](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/97/CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png/300px-CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png)](https://wiki.nanofab.ucsb.edu/wiki/File:CAD_Tutorial_for_ASML_Reticle_v1_-_screenshot_Device_Layout_cell.png)

KLayout: example CAD file.

Microfabrication CAD drawings are simple 2D drawings with layers, even though they are intended to become 3D devices through the fabrication process. The fabrication is all top-down, hence only 2D patterning is used.

- [Calculators + Utilities > CAD Layout and Mask Design](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Layout_and_Mask_Design 'Calculators + Utilities') - links to drawing programs and tutorials
- [Calculators + Utilities > CAD Design Tips](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Design_Tips 'Calculators + Utilities') - key concepts you should utilize in your drawings, and tips for setting up your CAD programs
- [Calculators + Utilities > Example CAD File](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#Example_CAD_File 'Calculators + Utilities') - example stepper mask CAD files, including advanced layout for multiple experiments.
- [Calculators + Utilities > CAD Files & Templates](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities#CAD_Files_&_Templates 'Calculators + Utilities') - example GDS/OAS files for various useful structures (alignment marks, verniers, fonts etc)

## Mask Making Guidelines

_Info for mask/CAD layout for specific tools._

#### General

- [Photomask Ordering Procedure for UCSB Users](https://wiki.nanofab.ucsb.edu/wiki/Photomask_Ordering_Procedure_for_UCSB_Users 'Photomask Ordering Procedure for UCSB Users') - see this page for how to submit your order into the purchasing system.
- See [CAD tutorials above](https://wiki.nanofab.ucsb.edu/wiki/Tutorials#CAD/Drawing_Mask_Plates) for layout tips and examples.
- [Tutorial - How Photomasks are Made](https://wiki.nanofab.ucsb.edu/wiki/Tutorial_-_How_Photomasks_are_Made 'Tutorial - How Photomasks are Made') - this will help you submit your mask orders and clear up common misconceptions.

#### Stepper Mask Tutorials

[![Schematic of stepper blocking off adjacent Images on reticle and exposure onto different wafer locations.](https://wiki.nanofab.ucsb.edu/w/images/thumb/0/0b/Stepper_Reticle_Tutorial_-_Reticle_Masking_Schematic.png/300px-Stepper_Reticle_Tutorial_-_Reticle_Masking_Schematic.png)](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf)

**[Click for Stepper Reticle Tutorial](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf)** Stepper Reticle Patterns (“images”) can optionally be much more sophisticated and flexible than contact plates.

- **[Stepper Reticle Layout vs Wafer Layout (Demis D. John)](https://wiki.nanofab.ucsb.edu/w/images/c/cb/Demis_D_John_-_Stepper_Reticle_Layout_vs_Wafer_Layout.pdf)** _\-_ explains how Stepper mask layout is very different than other litho systems.
- **[Stepper Reticle Layout (Advanced) - Complex Experiments and Variations](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Reticle_Layout_(Advanced)_-_Complex_Experiments_and_Variations 'Stepper Reticle Layout (Advanced) - Complex Experiments and Variations')** - If you need many design variations on your wafer.

#### Steppers

- [Stepper Mask-Making Guidelines](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Mask-Making_Guidelines_(Generic) 'Stepper Mask-Making Guidelines (Generic)') - Info needed to design and order a reticle for our Stepper systems.
- [ASML-specific Mask Making Guidelines (Private)](https://docs.google.com/document/d/1b9YT11RPsl-UlLvN74hrQvG01OcYDL16r6I5lPOlBEo/edit?usp=sharing) - More detailed info to design and order a reticle for this specific ASML system.
 - _Access is restricted to trained users only by ASML's requirement - please contact [tool supervisor](https://wiki.nanofab.ucsb.edu/wiki/Demis_D._John 'Demis D. John') for access._

- [Autostep 200 Mask Making Guidance](https://wiki.nanofab.ucsb.edu/wiki/Autostep_200_Mask_Making_Guidance 'Autostep 200 Mask Making Guidance') - information on designing and ordering your photomasks for the GCA AutoStep 200.
- [GCA 6300 Mask Making Guidance](https://wiki.nanofab.ucsb.edu/wiki/GCA_6300_Mask_Making_Guidance 'GCA 6300 Mask Making Guidance') (_Work in progress_) - GCA 6300 Stepper

#### Contact Aligners

- [Mask Making Guidelines - Contact Masks](https://wiki.nanofab.ucsb.edu/wiki/Mask_Making_Guidelines_for_Contact_Aligners 'Mask Making Guidelines for Contact Aligners') - for the MJB-3 & MA6 Contact Aligners

#### Direct-Write

- [MLA150 - Design Guidelines](https://wiki.nanofab.ucsb.edu/wiki/MLA150_-_Design_Guidelines 'MLA150 - Design Guidelines') - for the Heidelberg MLA150 Direct-Writer

## Lithography Tutorials

- [Lithography Calibration - Analyzing a Focus-Exposure Matrix (FEM)](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix') - Projection litho systems (steppers, direct-writers) usually require a lithography calibration, using a Focus-Exposure Matrix/Array (FEM/FEA).
- [Lift-Off Description/Tutorial](https://wiki.nanofab.ucsb.edu/w/images/b/bc/Liftoff-Techniques.pdf 'Liftoff-Techniques.pdf') - How it works, process limits and considerations for designing your process.

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Tutorials&oldid=163836](https://wiki.nanofab.ucsb.edu/w/index.php?title=Tutorials&oldid=163836)"