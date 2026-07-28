# Source: https://wiki.nanofab.ucsb.edu/wiki/Thermal_Processing_Recipes

# Thermal Processing Recipes

From UCSB Nanofab Wiki

[Jump to navigation](https://wiki.nanofab.ucsb.edu/wiki/Thermal_Processing_Recipes#mw-head) [Jump to search](https://wiki.nanofab.ucsb.edu/wiki/Thermal_Processing_Recipes#searchInput)

## [Tystar 8300](https://wiki.nanofab.ucsb.edu/wiki/Tube_Furnace_(Tystar_8300) 'Tube Furnace (Tystar 8300)')

### Available Recipes (Tystar 8300)

The following are the available recipes on each furnace tube:

**Tube 1: Various applications**

- SOG425.001 - _Spin-On Glass Cure_
- ALGAAS.001 - _Oxidation of AlGaAs_
- ANNEAL.001 - _Anneal with variable time and temp._

**Tube 2: Cleaned Silicon Only**

- WET1050.002 - _WetOx at 1050°C_
- DRY1050.002 - _DryOx at 1050°C_
- WETVAR.002 - _WetOx, variable temp._
- DRYVAR.002 - _DryOx, variable temp._

**Tube 3: Processed silicon or other anneals.**

- WET1050.003 - _WetOx at 1050°C_
- DRY1050.003 - _DryOx at 1050°C_
- WETVAR.003 - _WetOx, variable temp._
- DRYVAR.003 - _DryOx, variable temp._
- ANNEAL.003 - _Anneal with variable time and temperature_

Data: Tube3, Recipe "WetVar.003" at 750C, TOX rate= 0.228nm/min, n@632.8nm= 1.47067, BHF etch rate=79nm/min

### Process Limits (Tystar 8300)

- **Max temperatures (Tystar 8300)**
 - Tube 1: 800°C max.
 - Tube 2: 1100°C, for ≤24hr
 - Tube 3: 1100°C, for ≤24hr
- **DRY1050** may not be run for more than 3hrs. O2 flow is 3SLPM, which is too high to run for more than 3hr without depleting the bottle.
 - Contact supervisor for other options, such as _**DRYVAR**_ @ 1100°C, or with lower O2 flow.
- **WET1050** may not be run for more than 24hrs without authorization, due to O2 bottle capacity. Contact supervisor if need to run longer.
- No recipe should be run with >1slpm gas flow without discussing with supervisor first, or gas bottles will be depleted very fast and likely run out during your process.

### Wafer Cleaning

For Tube #2, Silicon wafer cleaning, the following process is recommended:

1. If brand new wafers, they should be already relatively clean. Otherwise Acetone/ISO clean might be needed to remove particles - optional
2. Use [Bay 4 toxic corrosive bench](https://wiki.nanofab.ucsb.edu/wiki/Wet_Benches#Wafer_Toxic_Corrosive_Benches 'Wet Benches') to submerge wafers for 20min in PureStrip @ 60°C. Replenish if needed, since PureStrip degrades after a few days at 60°C.
3. QDR - rinse.
4. Transport to Bay 5 HF bench (keep in water - optional) - use Chemical Transport Container.
5. Submerge in HF for 10min.
6. Rinse in DI 3x at HF bench. Pure HF goes down special drain, while rinse water can go down normal drain.
7. Dry with Nitrogen gun OR SRD "Spin Rinse Dryer" at Bay 5.
8. Ready to load into Tystar quartz boats, run recipe on Tystar.

### Oxidation Recipes (Tystar 8300)

#### Calculating Oxidation Times

Online calculators for thermal oxidation can be used to estimate the oxidation time for a desired oxidation thickness. Please see the [Calculators + Utilities](https://wiki.nanofab.ucsb.edu/wiki/Calculators_%2B_Utilities 'Calculators + Utilities') page for links to these oxidation calculators.

Using the [Stanford Leland Jr. "Advanced Silicon Thermal Oxide Thickness Calculator"](http://www.lelandstanfordjunior.com/thermaloxide.html), we have determined the following simulation parameters (“partial pressure” in particular) to predict oxidation times. Please note, however, that doping level, impurity concentration and other factors can alter these calibrations, so you may need to calibrate the _Partial Pressure_ yourself if you need higher accuracy.

A simpler but less accurate oxidation calculator can be found at the [BYU Thermal Oxidation Calculator](https://cleanroom.byu.edu/oxidetimecalc/).

#### 1050°C Dry Oxidation

- Recipe Name: _**DRY1050**_
- Tube #2 for Cleaned Silicon Only
- Tube #3 for processed silicon or other anneals.

##### Simulation Parameters

- Partial Pressure = 1.12 (best fit to measured data below)
- <100>, 1050°C, 10Å Native Oxide, no dopants

[![plot of Measurements and Curve-Fitting for 1050°C Dry oxidations.](https://wiki.nanofab.ucsb.edu/w/images/thumb/0/02/TyStar_Thermal_Oxidations_-_DryOx_1050%C2%B0C_2018-04-09.png/300px-TyStar_Thermal_Oxidations_-_DryOx_1050%C2%B0C_2018-04-09.png)](https://wiki.nanofab.ucsb.edu/wiki/File:TyStar_Thermal_Oxidations_-_DryOx_1050%C2%B0C_2018-04-09.png)

**Measurements and Curve-Fitting for 1050°C Dry oxidations. Note: three data points only. _(Demis D. John, 2017-12)_**

#### 1050°C Wet Oxidation

- Recipe Name: _**WET1050**_
- Tube #2 for Cleaned Silicon Only
- Tube #3 for processed silicon or other anneals.

##### Simulation Parameters

- Partial Pressure = 1.09 (best fit to measured data below)
- <100>, 1050°C, 10Å Native Oxide, no dopants

| 
[![plot of Measurements and Curve-Fitting for 1050°C Wet oxidations.](https://wiki.nanofab.ucsb.edu/w/images/thumb/f/f2/TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09.png/300px-TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09.png)](https://wiki.nanofab.ucsb.edu/wiki/File:TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09.png)

Measurements and Curve-Fitting for 1050°C Wet oxidations. _**(Demis D. John, 2017-12)**_

 | 

[![plot of Zoom-in on Measurements and Curve-Fitting for 1050°C Wet oxidations.](https://wiki.nanofab.ucsb.edu/w/images/thumb/9/93/TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09_zoom.png/300px-TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09_zoom.png)](https://wiki.nanofab.ucsb.edu/wiki/File:TyStar_Thermal_Oxidations_-_WetOx_1050%C2%B0C_2018-04-09_zoom.png)

Zoom-in on Measurements and Curve-Fitting for 1050°C Wet oxidations.

 |
| --- | --- |

#### AlGaAs Oxidation

A recipe is available on Tube #1 for thermal oxidation of AlGaAs layers, at much lower temperatures than Tubes #2 & #3. There are special procedures for running this lower-temp. oxidation at shorter times, please contact [Tony Bosch](https://wiki.nanofab.ucsb.edu/wiki/Tony_Bosch 'Tony Bosch') or the NanoFab process Group for more information.

## Wafer Substrate Bonding

### Direct Bonding

Numerous research groups perform direct wafer bonding (of various materials) using either the [Suss Wafer Bonder](https://wiki.nanofab.ucsb.edu/wiki/Wafer_Bonder_(SUSS_SB6-8E) 'Wafer Bonder (SUSS SB6-8E)'), or a custom graphite fixture in conjunction with any one of [numerous ovens](https://wiki.nanofab.ucsb.edu/wiki/Thermal_Processing 'Thermal Processing'), such as the N2-purged [Wafer Bonding Furnace](https://wiki.nanofab.ucsb.edu/wiki/Tube_Furnace_Wafer_Bonding_(Thermco) 'Tube Furnace Wafer Bonding (Thermco)') (with glove box) or N2-purged [Blue M oven](https://wiki.nanofab.ucsb.edu/wiki/High_Temp_Oven_(Blue_M) 'High Temp Oven (Blue M)') or HeraTherm oven.

Il addition, the [Fine-Tech Flip-Chip Bonder](https://wiki.nanofab.ucsb.edu/wiki/Flip-Chip_Bonder_(Finetech) 'Flip-Chip Bonder (Finetech)') can perform aligned bonding of various-sized pieces. The Fine-Tech can do metal-to-metal thermo-compression bonding with ultrasonic assist.

The [EVG Plasma Activation](https://wiki.nanofab.ucsb.edu/wiki/Plasma_Activation_(EVG_810) 'Plasma Activation (EVG 810)') system and [Goniometer](https://wiki.nanofab.ucsb.edu/w/index.php?title=Goniometer_(Rame-Hart_A-100)&action=edit&redlink=1 'Goniometer (Rame-Hart A-100) (page does not exist)') allow for surface prep/inspection prior to bonding.

### Bonding with Intermediate/adhesive layer

The [Logitech Bonder](https://wiki.nanofab.ucsb.edu/wiki/Wafer_Bonder_(Logitech_WBS7) 'Wafer Bonder (Logitech WBS7)') allows wafer-bonding with a CrystalBond wax or other intermediate layer, while applying pressure to the top surface to improve uniform wax distribution. Please see the _**Recipes > Packaging > [Logitech Bonder](https://wiki.nanofab.ucsb.edu/wiki/Packaging_Recipes#Wafer_Bonder_.28Logitech_WBS7.29 'Packaging Recipes')**_ page for recipes.

## [Tube Furnace AlGaAs Oxidation (Lindberg)](https://wiki.nanofab.ucsb.edu/wiki/Tube_Furnace_AlGaAs_Oxidation_(Lindberg) 'Tube Furnace AlGaAs Oxidation (Lindberg)')

Oxidation of AlGaAs (high-Aluminum content >90%) is performed in this furnace, at temperatures between 200°C → 500°C.

Maximum time is about 3 hours before the bubbler water temperature becomes uncontrolled.

Recipes are available, please ask the NanoFab Process group staff.

## [Rapid Thermal Processor (SSI Solaris 150)](https://wiki.nanofab.ucsb.edu/wiki/Rapid_Thermal_Processor_(SSI_Solaris_150) 'Rapid Thermal Processor (SSI Solaris 150)')

| **To Do:** Add starting recipes for RTP |
| --- |

## Rapid Thermal Annealer (AET RTA)

| **To Do:** Add starting recipes for RTA |
| --- |

Retrieved from "[https://wiki.nanofab.ucsb.edu/w/index.php?title=Thermal\_Processing\_Recipes&oldid=162993](https://wiki.nanofab.ucsb.edu/w/index.php?title=Thermal_Processing_Recipes&oldid=162993)"

[Categories](https://wiki.nanofab.ucsb.edu/wiki/Special:Categories 'Special:Categories'):

- [Processing](https://wiki.nanofab.ucsb.edu/w/index.php?title=Category:Processing&action=edit&redlink=1 'Category:Processing (page does not exist)')
- [To Do](https://wiki.nanofab.ucsb.edu/wiki/Category:To_Do 'Category:To Do')