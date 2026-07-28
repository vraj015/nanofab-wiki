# Source: https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes

# Lithography Recipes

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes#searchInput)

Table of Contents
Photolithography ProcessesUV Optical LithographyStocked Lithography Chemical + DatasheetsLists all stocked photolith. chemicals, PRs, strippers, developers, and links to the chemical's application notes/datasheet, which detail the spin curves and nominal processes.Photo Lithography Recipe sectionStarting recipes (spin, bake, exposure, develop etc.) for all photolith. tools.Substrate/surface materials/pattern size can affect process parameters. Users may need to run Focus/Exposure Arrays/Matrix (FEA's/FEM's) with these processes to achieve high-resolution.Contact Aligner RecipesSuss MJB AlignersSuss MA6Stepper RecipesStepper #1: GCA 6300 (I-Line)Stepper #2: GCA Autostep 200 (I-Line)Stepper #3: ASML PAS 5500/300 (DUV)Direct-Write RecipesHeidelberg MLA150 (I-Line)Raith EBPG 5150+ (Electron-Beam)Raith Velion FIB (Ion Beam)Automated Coater Recipes (S-Cubed Flexi)General Photolithography TechniquesTechniques for improving litho. or solving common photolith. problems.HMDS Process for Improving AdhesionEdge-Bead Removal TechniquesPhotoresist reflow (MicroChem)Lithography Calibration - Analyzing a Focus-Exposure MatrixLift-Off RecipesVerified Recipes for lift-off using various photolith. toolsGeneral educational description of this technique and it's limitations/considerations.E-beam LithographyE-Beam Lithography RecipesHas links to starting recipes. Substrates and patterns play a large role in process parameters.EBL Photoresist DatasheetsProvided for reference, also showing starting recipes and usage info.HolographyFor 1-D and 2-D gratings with 220nm nominal period, available on substrates up to 1 inch square.Recipes for silicon substrates are provided, and have been translated to other substrates by users.Datasheets are provided with starting recipes and usage info.Edge-Bead RemovalEdge photoresist removal methods needed for clamp-based etchersImproves resolution for contact lithography
Photolithography Chemicals/MaterialsUnderlayersThese are used beneath resists for both adhesive purposes and to enable bi-layer lift-off profiles for use with photoresist.Datasheets are provided.Anti-Reflection Coatings:The Photoresist Recipes section contains recipes using these materials.Bottom Anti-Reflection Coatings (BARC) are used in the stepper systems, underneath the resists to eliminate substrate reflections that can affect resolution and repeatability for small, near resolution limited, feature sizes.Datasheets are provided for reference on use of the materials.Contrast Enhancement Materials (CEM)The Photoresist Recipes section contains recipes using these materials.Used for resolution enhancement. Not for use in contact aligners, typically used on I-Line Steppers.Datasheets provided with usage info.Adhesion PromotersThese are used to improve wetting of photoresists to your substrate.Datasheets are provided on use of these materials.Low-K Spin-on DielectricsSpin-On DielectricsDatasheets for BCB, Photo-BCB, and SOG (spin-on-glass) for reference on use.Low-K Spin-On Dielectric RecipesRecipes for usage of some spin-on dielectrics.Developers and RemoversDatasheets provided for reference.Remover and Photoresist Strippers are used to dissolve PR during lift-off or after etching.

## General Photolithography Techniques

#### [**HMDS Process for Improving Adhesion**](https://wiki.nanofab.ucsb.edu/wiki/Photolithography_-_Improving_Adhesion_Photoresist_Adhesion 'Photolithography - Improving Adhesion Photoresist Adhesion')

- _Use these procedures if you are finding poor adhesion PR lifting-off), or for chemicals (like BHF) that attack the PR adhesion interface strongly._

#### [**Edge-Bead Removal Techniques**](https://wiki.nanofab.ucsb.edu/wiki/Photolithography_-_Manual_Edge-Bead_Removal_Techniques 'Photolithography - Manual Edge-Bead Removal Techniques')

- _These techniques are required for loading full-wafers into etchers that use top-side clamps, to prevent photoresist from sticking to the clamp (and potentially destroying your wafer)._
- _For contact lithography, this improves the proximity of the mask plate and sample, improving resolution. For some projection systems, such as the [Maskless Aligner](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_(Heidelberg_MLA150) 'Maskless Aligner (Heidelberg MLA150)'), EBR can help with autofocus issues._
- _For small samples (<1cm) some techniques here to reduce edge-bead via shims._

#### [**Photoresist reflow (MicroChem)**](https://www.microchemicals.com/technical_information/reflow_photoresist.pdf)

- _To create slanted sidewalls or curved surfaces._

[**Lithography Calibration - Analyzing a Focus-Exposure Matrix**](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Calibration_-_Analyzing_a_Focus-Exposure_Matrix 'Lithography Calibration - Analyzing a Focus-Exposure Matrix')

- _On tools with autofocus (steppers & direct-write litho tools), you calibrate your litho by shooting a "Focus Exposure Matrix/Array", or "FEM/FEA", which exposes a grid with Dose varying in one axis, and Focus varying in the other._
- _Explains how to locate the_ _"Process Window" for your lithography._

## Photolithography Recipes

- **R**: _Recipe is available. Clicking this link will take you to the recipe._
- **A**: _Material is available for use, but no recipes are provided._

### **Process Ranking Table**

Processes in the table above are ranked by their "_Process Maturity Level_" as follows:

| Process Level | Description of Process Level Ranking |
| --- | --- |
| A | Process **A**llowed and materials available but never done |
| R1 | Process has been ran at least once |
| R2 | Process has been ran and procedure is documented |
| R3 | Process has been ran, procedure is documented, and data is available |
| R4 | Process has a documented procedure with regular (≥4x per year) data **no** in-Situ control available |
| R5 | Process has a documented procedure with regular (≥4x per year) data **and** in-Situ control available |
| R6 | Process has a documented procedure and control charts/limits available.  Controlled process. |

_Click the tool title to go to recipes for that tool._

_Click the photoresist title to get the datasheet, also found in [Stocked Chemicals + Datasheets](https://wiki.nanofab.ucsb.edu/wiki/Lithography_Recipes#Chemicals_Stocked_.2B_Datasheets)._

| 
Photolithography Recipes

 |
| --- |
| | **[Contact Aligner Recipes](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes 'Contact Alignment Recipes')** | **[Stepper Recipes](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes 'Stepper Recipes')** | [Direct-Write Litho. Recipes](https://wiki.nanofab.ucsb.edu/wiki/Direct-Write_Lithography_Recipes 'Direct-Write Lithography Recipes') |
| **Positive Resists** | [SUSS MJB-3](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Suss_Aligners_(SUSS_MJB-3) 'Contact Alignment Recipes') | [SUSS MA-6](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Contact_Aligner_(SUSS_MA-6) 'Contact Alignment Recipes') | [Stepper 1 (GCA 6300)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_1_(GCA_6300) 'Stepper Recipes') | [Stepper 2 (AutoStep 200)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_(AutoStep_200) 'Stepper Recipes') | [Stepper 3 (ASML DUV)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_(ASML_DUV) 'Stepper Recipes') | [MLA150 (Heidelberg)](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_Recipes 'Maskless Aligner Recipes') |
| [AZ4110](https://wiki.nanofab.ucsb.edu/wiki/File:AXP4000pb-Datasheet.pdf 'File:AXP4000pb-Datasheet.pdf') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | A | A | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [AZ4210](https://wiki.nanotech.ucsb.edu/w/images/f/fc/AXP4000pb-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | A | A | | A |
| [AZ4330RS](https://wiki.nanotech.ucsb.edu/w/images/f/fc/AXP4000pb-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | A | A | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [AZ4620](https://wiki.nanotech.ucsb.edu/w/images/a/a2/Az_p4620_photoresist_data_package.pdf) | A | A | A | A | | A |
| [OCG 825-35CS](https://wiki.nanotech.ucsb.edu/w/images/8/8b/OCG825-Positive-Resist-Datasheet.pdf) | A | A | A | A | | A |
| [SPR 955 CM-0.9](https://wiki.nanotech.ucsb.edu/w/images/2/29/SPR955-Positive-Resist-Datasheet.pdf) | A | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(GCA_6300) 'Stepper Recipes') | [R5](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(AutoStep_200) 'Stepper Recipes') | | [R3](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [SPR 955 CM-1.8](https://wiki.nanotech.ucsb.edu/w/images/2/29/SPR955-Positive-Resist-Datasheet.pdf) | A | A | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(GCA_6300) 'Stepper Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(AutoStep_200) 'Stepper Recipes') | | [R3](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [SPR 220-3.0](https://wiki.nanotech.ucsb.edu/w/images/3/3f/SPR220-Positive-Resist-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(GCA_6300) 'Stepper Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(AutoStep_200) 'Stepper Recipes') | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [SPR 220-7.0](https://wiki.nanotech.ucsb.edu/w/images/3/3f/SPR220-Positive-Resist-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(GCA_6300) 'Stepper Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(AutoStep_200) 'Stepper Recipes') | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_.28MLA150.29 'MLA Recipes') |
| [THMR-IP3600 HP D](https://wiki.nanotech.ucsb.edu/w/images/b/be/3600_D%2C_D2v_Spin_Speed_Curve.pdf) | | | A | A | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Positive_Resist_(MLA_150) 'MLA Recipes') |
| [UV6-0.8](https://wiki.nanotech.ucsb.edu/w/images/3/38/UV6-Positive-Resist-Datasheet.pdf) | | | | | [R5](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(ASML_DUV) 'Stepper Recipes') | |
| [UV210-0.3](https://wiki.nanotech.ucsb.edu/w/images/f/ff/UV210-Positive-Resist-Datasheet.pdf) | | | | | [R1](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Positive_Resist_(ASML_DUV) 'Stepper Recipes') | |
| [UV26-2.5](https://wiki.nanotech.ucsb.edu/w/images/0/07/UV26-Positive-Resist-Datasheet.pdf) | | | | | A | |
| **Negative Resists** | [SUSS MJB-3](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Suss_Aligners_(SUSS_MJB-3) 'Contact Alignment Recipes') | [SUSS MA-6](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Contact_Aligner_(SUSS_MA-6) 'Contact Alignment Recipes') | [Stepper 1 (GCA 6300)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_1_(GCA_6300) 'Stepper Recipes') | [Stepper 2 (AutoStep 200)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_(AutoStep_200) 'Stepper Recipes') | [Stepper 3 (ASML DUV)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_(ASML_DUV) 'Stepper Recipes') | [MLA150 (Heidelberg)](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_Recipes 'Maskless Aligner Recipes') |
| [AZ5214-EIR](https://wiki.nanotech.ucsb.edu/w/images/b/b0/AZ5214-Negative-Resist-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Negative_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Negative_Resist_(MA-6) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(GCA_6300) 'Stepper Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(AutoStep_200) 'Stepper Recipes') | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Negative_Resist_(MLA_150) 'MLA Recipes') |
| [AZnLOF 2020](https://wiki.nanotech.ucsb.edu/w/images/5/5e/AZnLOF2020-Negative-Resist-Datasheet.pdf) | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Negative_Resist_(MA-6) 'Contact Alignment Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(GCA_6300) 'Stepper Recipes') | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(AutoStep_200) 'Stepper Recipes') | | [R3](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Negative_Resist_(MLA_150) 'MLA Recipes') |
| [AZnLOF 2035](https://wiki.nanotech.ucsb.edu/w/images/5/5e/AZnLOF2020-Negative-Resist-Datasheet.pdf) | A | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Negative_Resist_(MA-6) 'Contact Alignment Recipes') | A | A | | A |
| [AZnLOF 2070](https://wiki.nanotech.ucsb.edu/w/images/5/5e/AZnLOF2020-Negative-Resist-Datasheet.pdf) | A | A | [R2](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_.28GCA_6300.29 'Stepper Recipes') | A | | A |
| [AZnLOF 5510](https://wiki.nanotech.ucsb.edu/w/images/8/82/AZnLOF5510-Negative-Resist-Datasheet.pdf) | A | A | [R1](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(GCA_6300) 'Stepper Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(AutoStep_200) 'Stepper Recipes') | | A |
| [UVN30-0.8](https://wiki.nanotech.ucsb.edu/w/images/c/c9/UVN-30_-_Negative-Resist-Datasheet_-_Apr_2004.pdf) | | | | | [R6](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(ASML_DUV) 'Stepper Recipes') | |
| [SU-8 2005,2010,2015](https://wiki.nanotech.ucsb.edu/w/images/7/78/SU-8-2015-revA.pdf) | A | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Negative_Resist_(MA-6) 'Contact Alignment Recipes') | A | A | | A |
| [SU-8 2075](https://wiki.nanotech.ucsb.edu/w/images/2/2c/SU-8-2075-revA.pdf) | A | A | A | A | | [R1](https://wiki.nanofab.ucsb.edu/wiki/MLA_Recipes#Negative_Resist_(MLA_150) 'MLA Recipes') |
| NR9-[1000](https://wiki.nanotech.ucsb.edu/w/images/8/8f/NR9-1000PY-revA.pdf),[3000](https://wiki.nanotech.ucsb.edu/w/images/7/71/NR9-3000PY-revA.pdf),[6000](https://wiki.nanotech.ucsb.edu/w/images/f/f9/NR9-6000PY-revA.pdf)PY | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MJB-3) 'Contact Alignment Recipes') | [R1](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Positive_Resist_(MA-6) 'Contact Alignment Recipes') | A | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Negative_Resist_(AutoStep_200) 'Stepper Recipes') | | A |
| **Anti-Reflection Coatings** | [SUSS MJB-3](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Suss_Aligners_(SUSS_MJB-3) 'Contact Alignment Recipes') | [SUSS MA-6](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Contact_Aligner_(SUSS_MA-6) 'Contact Alignment Recipes') | [Stepper 1 (GCA 6300)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_1_(GCA_6300) 'Stepper Recipes') | [Stepper 2 (AutoStep 200)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_(AutoStep_200) 'Stepper Recipes') | [Stepper 3 (ASML DUV)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_(ASML_DUV) 'Stepper Recipes') | [MLA150 (Heidelberg)](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_Recipes 'Maskless Aligner Recipes') |
| [XHRiC-11](https://wiki.nanotech.ucsb.edu/w/images/3/33/XHRiC-Anti-Reflective-Coating.pdf) | | | A | A | | A |
| [DUV42-P](https://wiki.nanotech.ucsb.edu/w/images/0/07/DUV42P-Anti-Reflective-Coating.pdf) | | | | | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#DUV-42P-6 'Stepper Recipes') | |
| [DS-K101-304](https://wiki.nanotech.ucsb.edu/w/images/a/af/DS-K101-304-Anti-Reflective-Coating.pdf) | | | | | [R3](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#DS-K101-304 'Stepper Recipes') | |
| | [SUSS MJB-3](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Suss_Aligners_(SUSS_MJB-3) 'Contact Alignment Recipes') | [SUSS MA-6](https://wiki.nanofab.ucsb.edu/wiki/Contact_Alignment_Recipes#Contact_Aligner_(SUSS_MA-6) 'Contact Alignment Recipes') | [Stepper 1 (GCA 6300)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_1_(GCA_6300) 'Stepper Recipes') | [Stepper 2 (AutoStep 200)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_2_(AutoStep_200) 'Stepper Recipes') | [Stepper 3 (ASML DUV)](https://wiki.nanofab.ucsb.edu/wiki/Stepper_Recipes#Stepper_3_(ASML_DUV) 'Stepper Recipes') | [MLA150 (Heidelberg)](https://wiki.nanofab.ucsb.edu/wiki/Maskless_Aligner_Recipes 'Maskless Aligner Recipes') |

## Lift-Off Recipes

- [Lift-Off Description/Tutorial](https://wiki.nanofab.ucsb.edu/w/images/b/bc/Liftoff-Techniques.pdf 'Liftoff-Techniques.pdf')
 - How it works, process limits and considerations for designing your process
- [I-Line Lift-Off: Bi-Layer Process with LOL2000 Underlayer](https://wiki.nanofab.ucsb.edu/wiki/Lift-Off_with_I-Line_Imaging_Resist_%2B_LOL2000_Underlayer 'Lift-Off with I-Line Imaging Resist + LOL2000 Underlayer')
 - _Single Expose/Develop process for simplicity_
 - _Up to ~130nm metal thickness & ≥500nm-1000nm gap between metal._
 - _Can use any I-Line litho tool (GCA Stepper, Contact aligner, MLA)_
- [I-Line Lift-Off: Bi-Layer Process with PMGI Underlayer and Contact Aligner](https://wiki.nanofab.ucsb.edu/w/images/4/47/Bi-LayerContactprocesswithPMGI.pdf 'Bi-LayerContactprocesswithPMGI.pdf')
 - _Multiple processes for Metal thicknesses ~800nm to ~2.5µm_
 - _Uses multiple [DUV Flood exposure](https://wiki.nanofab.ucsb.edu/wiki/DUV_Flood_Expose 'DUV Flood Expose')/develop cycles to create undercut._
 - _Can be transferred to other I-Line litho tools (Stepper, MLA etc.)_
 - Updates to the process:
 - You now only need to do 5min [DUV Flood exposure](https://wiki.nanofab.ucsb.edu/wiki/DUV_Flood_Expose 'DUV Flood Expose') each cycle (lamp optics were replaced)
 - Use the new "101B" developer, which replaced the "SAL/101A" developers but works the same.
 - There are 2 [DUV Flood exposure](https://wiki.nanofab.ucsb.edu/wiki/DUV_Flood_Expose 'DUV Flood Expose') + 101B develop steps because the first exposure doesn't expose the entire PMGI - because PMGI absorbs DUV very strongly so the light doesn't penetrate to the bottom of thick PMGI on the first exposure.
- [DUV Lift-Off: UV6 Imaging Resist + PMGI Underlayer](https://wiki.nanofab.ucsb.edu/wiki/Lift-Off_with_DUV_Imaging_%2B_PMGI_Underlayer 'Lift-Off with DUV Imaging + PMGI Underlayer')
 - _Single-expose/develop process_
 - _Up to ~65nm metal thickness & ~350nm gap between metal_
 - _Use thicker PMGI for thicker metals_

## [E-Beam Lithography Recipes (JEOL JBX-6300FS)](https://wiki.nanofab.ucsb.edu/wiki/E-Beam_Lithography_System_(JEOL_JBX-6300FS) 'E-Beam Lithography System (JEOL JBX-6300FS)')

- Under Development.

## [FIB Lithography Recipes (Raith Velion)](https://wiki.nanofab.ucsb.edu/wiki/Focused_Ion-Beam_Lithography_(Raith_Velion) 'Focused Ion-Beam Lithography (Raith Velion)')

_To Be Added_

## [Automated Coat/Develop System Recipes (S-Cubed Flexi)](https://wiki.nanofab.ucsb.edu/wiki/Automated_Coat/Develop_System_(S-Cubed_Flexi) 'Automated Coat/Develop System (S-Cubed Flexi)')

Recipes pre-loaded on the S-Cubed Flexi automated coat/bake/develop system. Only staff may write new recipes, contact the tool supervisor for more info.

### Available Variations

- We have different recipes with varyious UV6 spin speeds - the same spin speed optionss as found on our manual Headway spinners. This allows for PR thickness control. See the linked UV6 datasheets below for thickness vs. rpm spin curves. **Note** that exact spin RPM may be slightly different between Headway spinners (on benches) vs. S-Cubed.
- DSK is recommended to be spun at 1.5krpm (~40nm) for best anti-reflection properties. 5krpm (~20nm) recipes are also provided for historical/legacy processes.
- DSK can be baked at either 220C to act as a Dry-etchable BARC (similar to DUV-42P), or at lower temps as a developable BARC (no dry etch required).
- "Chain" recipes (with DSK+UV6 spin/cured in succession) are only available for DSK Baked at 185C & 220C, and all UV6 Spin-speed variations. For the other DSK temps you can use the single-PR "Routes".
- Developer recipes are now available for 300 MiF Developer. **Note** that developer is flowing continuously during the develop, so develop times are shorter by ~50% compared to beaker developing.
 - **DO NOT EDIT developer recipes**, they can damage the tool when programmed incorrectly!
- "Chain" recipes for 135\*C Post-exposure Bake + Develop have been made.
- ASML cassettes can be placed directly on this tool for spin / exposure / develop process. Please make sure all cassettes are kept back at their respecting tools when done.

### Recipes Table (S-Cubed Flexi)

Coating Material | Route/Chain | Name: (User: "UCSB Users") | Spin Speed (krpm) | Bake Temp | Notes
BEFORE LITHOGRAPHY (PR Coat and Bake)
Hotplate Set | Route | To pre-set the DSK Hotplate temp (HP4). Note: Only HP4 can be changed.HP1-HP3 remains fixed at: HP1=135°C, HP2=170°C & HP3=170°C
HP4-SET-220C | 220°C | Will over shoot +-2°C when done.
HP4-SET-210C | 210°C
HP4-SET-200C | 200°C
HP4-SET-185C | 185°C
Bottom Anti-Reflection Coating (BARC), DSK101 only:
DS-K101 | Route | DSK101 Develop Rate depends on Bake temp - you can use this to control undercut. See: DSK Bake vs. Dev rate DSK101 spun at 1.5K is equivalent to DUV-42P. See: Stepper Recipes#Anti-Reflective Coatings185°C bake allows the DSK to dissolve during develop, and allows for undercut (may lift-off small features)220°C bake allows DSK to be used as dry-etchable BARC (equiv. to DUV42P), requiring O2 etch to remove. Better for small features. See here for relevant processing info from DUV42P.Note: All PR coat recipes have EBR backside clean steps included in the recipe.
1.5krpm recipes | COAT-DSK101-304[1.5K]-185C | 1.5krpm | 185°C | Requires: HP4=185°C,
COAT-DSK101-304[1.5K]-200C | 1.5krpm | 200°C | Requires: HP4=200°C
COAT-DSK101-304[1.5K]-210C | 1.5krpm | 210°C | Requires: HP4=210°C
COAT-DSK101-304[1.5K]-220C | 1.5krpm | 220°C | Requires: HP4=220°C,
5krpm recipes | COAT-DSK101-304[5K]-185C | 5.0krpm | 185°C | Requires: HP4=185°C,
COAT-DSK101-304[5K]-200C | 5.0krpm | 200°C | Requires: HP4=200°C
COAT-DSK101-304[5K]-210C | 5.0krpm | 210°C | Requires: HP4=210°C
COAT-DSK101-304[5K]-220C | 5.0krpm | 220°C | Requires: HP4=220°C,
Imaging resist (UV6) only:
UV6-0.8 | Route | COAT-UV6[2K]-135C | 2.0krpm | 135°C | Requires: HP1=135°C
varying spin speed | COAT-UV6[2.5K]-135C | 2.5krpm | 135°C | Requires: HP1=135°C
COAT-UV6[3K]-135C | 3.0krpm | 135°C | Requires: HP1=135°C
COAT-UV6[3.5K]-135C | 3.5krpm | 135°C | Requires: HP1=135°C
COAT-UV6[4K]-135C | 4.0krpm | 135°C | Requires: HP1=135°C
COAT-UV6[5K]-135C | 5.0krpm | 135°C | Requires: HP1=135°C
COAT-UV6[6K]-135C | 6.0krpm | 135°C | Requires: HP1=135°C
UV6 Coat with Developable BARC underlayer:
DS-K101 @ 185°C + UV6 | Chain | COAT-DSK101[1.5K]-185C-UV6[2K]-135C | DSK: 1.5krpm UV6: 2.0krpm | DSK: 185°C UV6: 135°C | Requires: – HP4=185°C– HP1=135°CPlan for ~10-15 min per wafer.
1.5krpm DSK recipes with UV6- various spin speeds | COAT-DSK101[1.5K]-185C-UV6[2.5K]-135C | DSK: 1.5krpm UV6: 2.5krpm | same as above | same as above
COAT-DSK101[1.5K]-185C-UV6[3K]-135C | DSK: 1.5krpm UV6: 3.0krpm | same as above | same as above
COAT-DSK101[1.5K]-185C-UV6[3.5K]-135C | DSK: 1.5krpm UV6: 3.5krpm | same as above | same as above
COAT-DSK101[1.5K]-185C-UV6[4K]-135C | DSK: 1.5krpm UV6: 4.0krpm | same as above | same as above
COAT-DSK101[1.5K]-185C-UV6[5K]-135C | DSK: 1.5krpm UV6: 5.0krpm | same as above | same as above
COAT-DSK101[1.5K]-185C-UV6[6K]-135C | DSK: 1.5krpm UV6: 6.0krpm | same as above | same as above
5krpm DSK recipes with UV6- various spin speeds | COAT-DSK101[5K]-185C-UV6[2K]-135C | DSK: 5krpm UV6: 2.0krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[2.5K]-135C | DSK: 5krpm UV6: 2.5krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[3K]-135C | DSK: 5krpm UV6: 3.0krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[3.5K]-135C | DSK: 5krpm UV6: 3.5krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[4K]-135C | DSK: 5krpm UV6: 4.0krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[5K]-135C | DSK: 5krpm UV6: 5.0krpm | same as above | same as above
COAT-DSK101[5K]-185C-UV6[6K]-135C | DSK: 5krpm UV6: 6.0krpm | same as above | same as above
UV6 Coat with Dry-Etchable BARC underlayer:
DS-K101 @ 220°C + UV6 | Chain | COAT-DSK101[1.5K]-220C-UV6[2K]-135C | DSK: 1.5krpm UV6: 2.0krpm | DSK: 220°C UV6: 135°C | Requires: – HP4=220°C– HP1=135°CPlan for ~10-15 min per wafer.
1.5krpm DSK recipes with UV6- various spin speeds | COAT-DSK101[1.5K]-220C-UV6[2.5K]-135C | DSK: 1.5krpm UV6: 2.5krpm | same as above | same as above
COAT-DSK101[1.5K]-220C-UV6[3K]-135C | DSK: 1.5krpm UV6: 3.0krpm | same as above | same as above
COAT-DSK101[1.5K]-220C-UV6[3.5K]-135C | DSK: 1.5krpm UV6: 3.5krpm | same as above | same as above
COAT-DSK101[1.5K]-220C-UV6[4K]-135C | DSK: 1.5krpm UV6: 4.0krpm | same as above | same as above
COAT-DSK101[1.5K]-220C-UV6[5K]-135C | DSK: 1.5krpm UV6: 5.0krpm | same as above | same as above
COAT-DSK101[1.5K]-220C-UV6[6K]-135C | DSK: 1.5krpm UV6: 6.0krpm | same as above | same as above
5krpm DSK recipes with UV6- various spin speeds | COAT-DSK101[5K]-220C-UV6[2K]-135C | DSK: 5krpm UV6: 2.0krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[2.5K]-135C | DSK: 5krpm UV6: 2.5krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[3K]-135C | DSK: 5krpm UV6: 3.0krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[3.5K]-135C | DSK: 5krpm UV6: 3.5krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[4K]-135C | DSK: 5krpm UV6: 4.0krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[5K]-135C | DSK: 5krpm UV6: 5.0krpm | same as above | same as above
COAT-DSK101[5K]-220C-UV6[6K]-135C | DSK: 5krpm UV6: 6.0krpm | same as above | same as above
AFTER LITHOGRAPHY (PEB and Developing)
PEB Wafer Bake | Route | To bake wafer with UV6 after exposure (PEB) for 90sec and cool for 15sec
BAKE-135C-90S | 135°C | Requires: HP1=135°C
PEB and Developing | Route | To post-exposure bake wafer after exposure (std. PEB for UV6) 90sec, cool 15sec, develop using AZ300MIF and water rinse 60sec WARNING: DO NOT USE ANY OTHER DEVELOPER RECIPES OTHER THAN THE ONES LISTED HERE (or equipment damage may occur!)
Varying developer time | BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-10S | Developer chuck: 300rpm | 135°C | Requires: HP1=135°C
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-15S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-20S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-25S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-30S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-35S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-40S | same as above | same as above | same as above
BAKE-135C-90S-DEV[MIF300]-SPIN[300RPM]-45S | same as above | same as above | same as above
Developing | Route | To only develop wafer using AZ300MIF and water rinse 60sec (No PEB) WARNING: DO NOT USE ANY OTHER DEVELOPER RECIPES OTHER THAN THE ONES LISTED HERE (or equipment damage may occur!)
Varying developer time | DEV[MIF300]-SPIN[300RPM]-10S | Developer chuck: 300rpm | 135°C | Requires: HP1=135°C
DEV[MIF300]-SPIN[300RPM]-15S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-20S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-25S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-30S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-35S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-40S | same as above | same as above | same as above
DEV[MIF300]-SPIN[300RPM]-45S | same as above | same as above | same as above

## [Holography Recipes](https://wiki.nanofab.ucsb.edu/wiki/Holographic_Lith/PL_Setup_(Custom) 'Holographic Lith/PL Setup (Custom)')

_The Holography recipes here use the BARC layer XHRiC-11 & the high-res. I-Line photoresist THMR-IP3600HP-D._

- [Standard Holography Process - on SiO2 on Si](https://wiki.nanofab.ucsb.edu/w/images/6/6d/Holography_Process_for_1D-lines_and_2D-dots_%28ARC-11_%26_THMR-IP3600HP-D%29-updated-4-8-2021.pdf 'Holography Process for 1D-lines and 2D-dots (ARC-11 & THMR-IP3600HP-D)-updated-4-8-2021.pdf')
- [Holography Process Variations - Set-up Angle - Etching into SiO2 and Si](https://wiki.nanofab.ucsb.edu/w/images/6/61/Holography-Process-Variation-revA.pdf 'Holography-Process-Variation-revA.pdf')
- [Etch SiO2 Nano-structure - Changing Side-wall Angle - Etching into Si with a different line-width](https://wiki.nanofab.ucsb.edu/w/images/1/1e/05-SiO2_Nano-structure_Etch.pdf '05-SiO2 Nano-structure Etch.pdf')
- [Reduce SiO2 Nanowire Diameter - Thermal Oxidation - Vapor HF Etching](https://wiki.nanofab.ucsb.edu/w/images/3/3f/30-Redicing_Nanowire_Diameter_by_Thermal_Oxidation_and_Vapored_HF_Etch.pdf '30-Redicing Nanowire Diameter by Thermal Oxidation and Vapored HF Etch.pdf')

## Low-K Spin-On Dielectric Recipes

- [Photo BCB (4024-40)](https://wiki.nanofab.ucsb.edu/w/images/e/ef/Lithography-BCB-photo-lowk-dielectric-spinon-4024-40-revA.docx 'Lithography-BCB-photo-lowk-dielectric-spinon-4024-40-revA.docx')
- [Standard BCB (3022-46)](https://wiki.nanofab.ucsb.edu/w/images/7/72/BCB-cyclotene-3000-revA.pdf 'BCB-cyclotene-3000-revA.pdf')
- [SOG (T512B)](https://wiki.nanofab.ucsb.edu/w/images/c/c4/512B-Application-Data-Bake-revA.pdf '512B-Application-Data-Bake-revA.pdf')

## Chemicals Stocked + Datasheets

_The following is a list of the lithography chemicals we stock in the lab, with links to the datasheets for each. The datasheets will often have important processing info such as spin-speed vs. thickness curves, typical process parameters, bake temps/times etc._

Item numbers in (parentheses) indicate the specific stocked formulation, when the datasheet shows multiple formulations.

| 
Positive Photoresists

_**i-line and broadband**_

- [AZP4000 (AZ4110, AZ4210, AZ4330)](https://wiki.nanofab.ucsb.edu/w/images/f/fc/AXP4000pb-Datasheet.pdf 'AXP4000pb-Datasheet.pdf')
- [AZ P4620](https://wiki.nanofab.ucsb.edu/w/images/a/a2/Az_p4620_photoresist_data_package.pdf 'Az p4620 photoresist data package.pdf')
- [OCG825](https://wiki.nanofab.ucsb.edu/w/images/8/8b/OCG825-Positive-Resist-Datasheet.pdf 'OCG825-Positive-Resist-Datasheet.pdf')
- [SPR220 (SPR220-3, SPR220-7)](https://wiki.nanofab.ucsb.edu/w/images/3/3f/SPR220-Positive-Resist-Datasheet.pdf 'SPR220-Positive-Resist-Datasheet.pdf')
- [SPR955CM (SPR955CM-0.9, SPR955CM-1.8)](https://wiki.nanofab.ucsb.edu/w/images/2/29/SPR955-Positive-Resist-Datasheet.pdf 'SPR955-Positive-Resist-Datasheet.pdf')
- THMR-3600HP (Thin I-Line & Holography)
 - [Evaluation Results: THMR-3600HP](https://wiki.nanofab.ucsb.edu/w/images/3/3f/THMR_iP_3500_iP3600.pdf 'THMR iP 3500 iP3600.pdf')
 - [Spin Curves for THMR-3600HP](https://wiki.nanofab.ucsb.edu/w/images/b/be/3600_D%2C_D2v_Spin_Speed_Curve.pdf '3600 D, D2v Spin Speed Curve.pdf')
 - [Safety Datasheet for THMR-3600HP](https://wiki.nanofab.ucsb.edu/w/images/5/57/THMR-iP3600_HP_D_20140801_%28B%29_GHS_US.pdf 'THMR-iP3600 HP D 20140801 (B) GHS US.pdf')

<br>_**DUV-248nm**_

- [UV210-0.3](https://wiki.nanofab.ucsb.edu/w/images/f/ff/UV210-Positive-Resist-Datasheet.pdf 'UV210-Positive-Resist-Datasheet.pdf')
- [UV6-0.8](https://wiki.nanofab.ucsb.edu/w/images/3/38/UV6-Positive-Resist-Datasheet.pdf 'UV6-Positive-Resist-Datasheet.pdf')
- [UV26-2.5](https://wiki.nanofab.ucsb.edu/w/images/0/07/UV26-Positive-Resist-Datasheet.pdf 'UV26-Positive-Resist-Datasheet.pdf')

Negative Photoresists

<br>_**i-line and broadband**_

- [AZ5214](https://wiki.nanofab.ucsb.edu/w/images/b/b0/AZ5214-Negative-Resist-Datasheet.pdf 'AZ5214-Negative-Resist-Datasheet.pdf')
- [AZnLOF5510](https://wiki.nanofab.ucsb.edu/w/images/8/82/AZnLOF5510-Negative-Resist-Datasheet.pdf 'AZnLOF5510-Negative-Resist-Datasheet.pdf')
- [AZnLOF2000 (AZnLOF2020, AZnLOF2035, AZnLOF2070)](https://wiki.nanofab.ucsb.edu/w/images/5/5e/AZnLOF2020-Negative-Resist-Datasheet.pdf 'AZnLOF2020-Negative-Resist-Datasheet.pdf')
- [Futurrex NR9-1000PY(use AZ300MIF dev)](https://wiki.nanofab.ucsb.edu/w/images/8/8f/NR9-1000PY-revA.pdf 'NR9-1000PY-revA.pdf')
- [Futurrex NR9-3000PY(use AZ300MIF dev)](https://wiki.nanofab.ucsb.edu/w/images/7/71/NR9-3000PY-revA.pdf 'NR9-3000PY-revA.pdf')
- [Futurrex NR9-6000PY(use AZ300MIF dev)](https://wiki.nanofab.ucsb.edu/w/images/f/f9/NR9-6000PY-revA.pdf 'NR9-6000PY-revA.pdf')
- [SU-8-2005,2010, 2015](https://wiki.nanofab.ucsb.edu/w/images/7/78/SU-8-2015-revA.pdf 'SU-8-2015-revA.pdf')
- [SU-8-2075](https://wiki.nanofab.ucsb.edu/w/images/2/2c/SU-8-2075-revA.pdf 'SU-8-2075-revA.pdf')

<br>_**DUV-248nm**_

- [UVN-30-0.8](https://wiki.nanofab.ucsb.edu/w/images/c/c9/UVN-30_-_Negative-Resist-Datasheet_-_Apr_2004.pdf 'UVN-30 - Negative-Resist-Datasheet - Apr 2004.pdf')

Underlayers

- [PMGI (PMGI SF3,5,8,11,15)](https://wiki.nanofab.ucsb.edu/w/images/e/e2/PMGI-Underlayer-Datasheet.pdf 'PMGI-Underlayer-Datasheet.pdf')
- [Shipley LOL2000](https://wiki.nanofab.ucsb.edu/w/images/6/6b/LOL2000-Underlayer-Datasheet.pdf 'LOL2000-Underlayer-Datasheet.pdf')

E-beam resists

- [PMMA (PMMA, P(MMA-MAA) copolymer)](https://wiki.nanofab.ucsb.edu/w/images/c/cf/PMMA-E-Beam-Resist-Datasheet.pdf 'PMMA-E-Beam-Resist-Datasheet.pdf')
- [maN 2403](https://wiki.nanofab.ucsb.edu/w/images/5/59/MaN2403-E-Beam-Resist-Datasheet.pdf 'MaN2403-E-Beam-Resist-Datasheet.pdf')

Nanoimprinting

- [NX1020](https://wiki.nanofab.ucsb.edu/w/images/c/cf/NX1020-Nanoimprinting-Datasheet.pdf 'NX1020-Nanoimprinting-Datasheet.pdf')
- [MRI-7020](https://wiki.nanofab.ucsb.edu/w/images/d/d9/MRI-7020-Nanoimprinting-Datasheet.pdf 'MRI-7020-Nanoimprinting-Datasheet.pdf')
- [MR-UVCur21](https://wiki.nanofab.ucsb.edu/w/images/f/f9/Mr-UVCur21.pdf 'Mr-UVCur21.pdf')
- [Ormostamp](https://wiki.nanofab.ucsb.edu/w/images/1/19/OrmoStamp-NIL-Lithography-UV-Soft-RevA.pdf 'OrmoStamp-NIL-Lithography-UV-Soft-RevA.pdf')

 | 

Contrast Enhancement Materials

- [CEM365iS](https://wiki.nanofab.ucsb.edu/w/images/0/04/CEM365iS-Contrast-Enhancement-Datasheet.pdf 'CEM365iS-Contrast-Enhancement-Datasheet.pdf')

Anti-Reflection Coatings

- [XHRiC-11 (i-line)](https://wiki.nanofab.ucsb.edu/w/images/3/33/XHRiC-Anti-Reflective-Coating.pdf 'XHRiC-Anti-Reflective-Coating.pdf')
- [DUV42P-6 (DUV) (For AR2 replacement)](https://wiki.nanofab.ucsb.edu/w/images/0/07/DUV42P-Anti-Reflective-Coating.pdf 'DUV42P-Anti-Reflective-Coating.pdf')
- [DS-K101-304 (DUV developable BARC)](https://wiki.nanofab.ucsb.edu/w/images/a/af/DS-K101-304-Anti-Reflective-Coating.pdf 'DS-K101-304-Anti-Reflective-Coating.pdf')

Adhesion Promoters

- HMDS
- AP3000 BCB Adhesion Promoter
- [Omnicoat, SU-8 Adhesion Promoter](https://wiki.nanofab.ucsb.edu/w/images/2/2c/OMNICOAT-revA.pdf 'OMNICOAT-revA.pdf')
- [Ormoprime08-Ormostsmp Adhesion Promoter](https://wiki.nanofab.ucsb.edu/w/images/f/f3/OrmoPrime-NIL-Adhesion-RevA.pdf 'OrmoPrime-NIL-Adhesion-RevA.pdf')

Spin-On Dielectrics

_Low-K Spin-On Dielectrics such as Benzocyclobutane and Spin-on Glass_

- [BCB, Cyclotene 3022-46(Not Photosensitive)](https://wiki.nanofab.ucsb.edu/w/images/7/72/BCB-cyclotene-3000-revA.pdf 'BCB-cyclotene-3000-revA.pdf')
- [PhotoBCB, Cyclotene 4024-40(Negative Polarity)](https://wiki.nanofab.ucsb.edu/w/images/a/ad/BCB-cyclotene-4000-revA.pdf 'BCB-cyclotene-4000-revA.pdf')
- [BCB Adhesion Notes from Vendor](https://wiki.nanofab.ucsb.edu/w/images/9/99/BCB-adhesion.pdf 'BCB-adhesion.pdf')
- [BCB rework Notes from Vendor](https://wiki.nanofab.ucsb.edu/w/images/c/c8/BCB-rework.pdf 'BCB-rework.pdf')
- [Spin-on-Glass, Honeywell 512B (Not Photosensitive)](https://wiki.nanofab.ucsb.edu/w/images/f/f6/512B-Datasheet-revA.pdf '512B-Datasheet-revA.pdf')
- [Honeywell 512B Apps Data](https://wiki.nanofab.ucsb.edu/w/images/c/c4/512B-Application-Data-Bake-revA.pdf '512B-Application-Data-Bake-revA.pdf')

Developers

- [AZ400K (AZ400K, AZ400K1:4)](https://wiki.nanofab.ucsb.edu/w/images/9/9f/AZ400K-Developer-Datasheet.pdf 'AZ400K-Developer-Datasheet.pdf')
- [AZ300MIF](https://wiki.nanofab.ucsb.edu/w/images/f/f0/AZ300MIF-Developer-Datasheet.pdf 'AZ300MIF-Developer-Datasheet.pdf')
- DS2100 BCB Developer
- SU-8 Developer
- 101A Developer (for DUV Flood Exposed PMGI)

Photoresist Removers

- [AZ NMP](http://www.microchemicals.com/products/remover_stripper/nmp.html)
 - _This replaces [1165](https://wiki.nanofab.ucsb.edu/w/images/d/dd/1165-Resist-Remover.pdf '1165-Resist-Remover.pdf')_
- [AZ300T](https://wiki.nanofab.ucsb.edu/w/images/1/1b/AZ300T-Resist-Remover.pdf 'AZ300T-Resist-Remover.pdf')
- [Remover PG, SU-8 stripper](https://wiki.nanofab.ucsb.edu/w/images/b/b2/RemoverPG-revA.pdf 'RemoverPG-revA.pdf')
- AZ EBR ("Edge Bead Remover", PGMEA)

 |
| --- | --- |

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Lithography\_Recipes&oldid=163607](https://wiki.nanofab.ucsb.edu/w/index.php?title=Lithography_Recipes&oldid=163607)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Processing](https://wiki.nanofab.ucsb.edu/w/index.php?title=Category:Processing&action=edit&redlink=1 'Category:Processing (page does not exist)')
- [Lithography](https://wiki.nanofab.ucsb.edu/wiki/Category:Lithography 'Category:Lithography')
- [Recipes](https://wiki.nanofab.ucsb.edu/wiki/Category:Recipes 'Category:Recipes')