# Using TOPCAT as an EPN-TAP client: atmospheric profiles of Titan

## Summary

TOPCAT is a powerful alternative to the VESPA portal to handle EPN-TAP data services. It can not only query the services but also plot the results, including data in associated files, or browse the data interactively. This tutorial shows a typical workflow on a concrete science case: searching and studying vertical atmospheric profiles of Titan (from Cassini/CIRS measurements).

[Summary](#summary)  
[Query the service](#1--query-the-service)  
[Inspect the table](#2--inspect-the-table)  
[Activation actions](#3--activation-actions)  
[Send results to other tools](#4--send-results-to-other-tools)  
[To go further](#to-go-further)

### Change log

| Version | Author                              | Notes                                                                         |
| ------- | ----------------------------------- | ----------------------------------------------------------------------------- |
| 1.0     | S. Erard, B. Cecconi, P. Le Sidaner | 20/07/2012 - original TOPCAT client tutorial                                               |
| 1.0     | S. Erard, B. Cecconi, P. Le Sidaner | 6/01/2017 - original Titan profiles tutorial                                              |
| 2.0     | S. Erard                            | 3/12/2026 — merged rewrite: TOPCAT as a client, Titan profiles as the example |

### Requirements and dependencies

Download the latest version of TOPCAT (≥ 4.6): [https://www.star.bris.ac.uk/~mbt/topcat/](https://www.star.bris.ac.uk/~mbt/topcat/)

Basic knowledge of the [VESPA portal](https://vespa.obspm.fr), see here: [Overview of the VESPA portal](https://github.com/epn-vespa/tutorials/blob/master/misc/vespa-portal/vespa-portal.md)

### Keywords

TOPCAT
EPN-TAP
Atmospheres
Profiles
Activation actions
SAMP

## Use case

Searching for vertical profiles in the atmosphere of Titan and plotting them interactively.

## Introduction

The `titan_profiles` service provides vertical profiles in Titan's middle atmosphere retrieved from Cassini/CIRS observations and published in successive papers. TOPCAT can query this service directly, display the results, and plot profiles interactively: instead of exporting data and writing a script for a first look, activation actions update a plot as you click through the table rows.

This tutorial focuses on the tool: it shows TOPCAT's mechanics on one example. For a science use case with Martian profiles (including model comparisons via DataLinks), see [this tutorial](https://github.com/epn-vespa/tutorials/blob/master/atmospheres/SPICAM_vs_MCD/profiles_Mars.md); for a quick tour of all VO clients, see [Data\_access.md](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md).

## 1- Query the service

### From the VESPA portal

- Go to the [VESPA portal](https://vespa.obspm.fr) and search for Titan profiles: target\_name = Titan, dataproduct_type = profile
- Results are grouped by data service; click the (i) icon on the far right to read a service description, then select the `titan_profiles` service by clicking its title. This will open the results table, describing measurements by the Cassini/CIRS instrument
- Individual profiles are displayed one per row, each with a thumbnail; click Show all to display the full column set. The search form is still available on the left side to add more constraints and refine the search (e.g. by local time, season, region, or time range if the service permits). You can also plot all thumbnails by clicking on the Gallery view

<img title="Titan VESPA portal" src="img/Fig_1.png" alt="Fig_1.png" width="650">

 *Fig. 1: The query in the VESPA portal (target = Titan, product type = profile)* 

- With TOPCAT open, click All metadata / send table at the bottom of the results page: the entire table is transferred to TOPCAT via SAMP (launching TOPCAT from your desktop is quicker than from the web, but the web-launched version is guaranteed up to date; see [setting\_up\_tools](https://github.com/epn-vespa/tutorials/blob/master/misc/setting_up_tools/setting_up_tools.md))

<img title="Titan table in VESPA portal" src="img/Fig_2.png" alt="Fig_2.png" width="650">

 *Fig. 2: Sending the result table from the portal to TOPCAT* 

### From TOPCAT's TAP access

- In the icon bar of the main window, click the icon: Query remote database… (or VO > TAP query from the menu)
- In the Select service pane, type keywords = padc
- Select http://voparis-tap-planeto.obspm.fr/tap and click Use service — this changes panel


<img title="Titan in TOPCAT" src="img/Fig_3.png" alt="Fig_3.png" width="493">

 *Fig. 3: The TOPCAT TAP query window, PADC server selected* 

- In the ADQL text field, type:

```
SELECT TOP 100 * FROM titan_profiles.epn_core
WHERE target_name = 'Titan'
```

- Click Run query. The result table appears in the table list of the main window (as of writing, the service holds 6416 granules representing 3208 distinct observations provided in two different formats, which differ in granule\_uid and access\_format)
- The above query allows you to explore the service - remove `TOP 100` to retrieve all granules
- To select one species only, add a constraint on the service-specific column, e.g. `AND species = 'HCN'` (1146 of the 6416 granules carry a species; the rest are temperature/pressure profiles)

> Tip: browse the list of `*.epn_core` tables to see all available services on this server, and use the Examples button at the bottom of the panel to get started.

## 2- Inspect the table

Click the Display Table Cells icon (or Views > Table data) to open the table

<img title="Titan table in TOPCAT" src="img/Fig_4.png" alt="Fig_4.png" width="493">

 *Fig. 4: The results table in TOPCAT — raw EPNCore units, obs_id and species columns visible* 

- This is the same table you would see in the VESPA portal, except that units are not converted: times are in Julian Date, spectral quantities in Hz — which is the raw EPN-TAP convention. The VESPA portal can convert some quantities
- Useful columns for a first look include:
  - `obs_id` encodes several parameters: e.g. `0N_106E_Ls34_profq_HCN` = 0° latitude, 106° East longitude, solar longitude Ls = 34, abundance profile (`profq`) of HCN. Acquisition date is also encoded for a subset of the data 
  - `species`: the chemical species of the profile (C2H2, C2H4, C2H6, C3H8, C4H2, C6H6, CH3C2H, CO2, HCN, HC3N); empty for the temperature/pressure profiles
  - `measurement_type`: UCDs describing what is measured — `phys.pressure`and `phys.temperature` for T/P profiles, plus `phys.abund` for species abundances (# is a separator)
  - `c1min/c1max`, `c2min/c2max`: longitude & latitude of the profile foot on the ground; `c3min/c3max`: altitude range (from 0 up to ~720 km)
  - `instrument_name` = `Composite Infrared Spectrometer#CIRS` (Cassini)
  - `access_url` + `access_format`: two formats are served — plain text files (`text/plain`) and VOTables (`application/x-votable+xml`, generated on-the-fly by a converter script)

> **Note:** at the time of writing, acquisition time is only available in the data file headers (e.g. `Observation date: 2014-12-10`) and in `obs_id`. This may evolve in the future.

### Plot profile locations on Titan

- The granule table contains the coordinates of each profile on Titan (body-fixed frame): select the table in the main window and open Graphics > Sky Plot — this will plot the foot of each profile on the surface. `c1min/c2min` are populated for all granules, with c1 always provided as Eastward longitude (the data files may follow another convention, e.g. Westward in the Vinatier et al. 2020 file headers; these values have been converted when building the table)
- In Axes / Projection, unselect "Reflect longitude axis" so that Eastern longitudes are used, and uncheck Sexagesimal in Axis / Grid to match the usual convention

> **Note:** Whenever the footprints are not punctual, add an Area layer in the Sky Plot window to display them (shapes from `s_region` or MOC from `coverage`).

<img title="locations in TOPCAT" src="img/Fig_5.png" alt="Fig_5.png" width="493">

 *Fig. 5: Profile locations on Titan in Sky Plot mode* 


## 3- Activation actions

A common requirement is to easily access data provided in files linked from the table. TOPCAT makes it easy using its Activation actions.

### Plot a profile on selection

- With the table selected in the main window, go to the menu Views > Activation Actions
- Click and select Plot Table; set the plot type to Plane and check that Table location is set to access\_url (link to the file). The columns in the plain-text profiles are for example (depending on the type of profile): `Altitude(km)`, `Pressure(mbar)`, `q(VMR)`, `q_min(VMR)`, `q_max(VMR)`, `sigma`, `Temperature(K)`
- Click Invoke now… — the profile of the current row displays in the plot window
- Choose the quantity to visualize on this first plot: it will be maintained for all subsequent selections. By default the profile is displayed from the first two columns (pressure vs altitude in this case). Exchange X/Y to get altitude on the Y axis, which is more usual to display vertical profiles. You can choose your favorite quantity in X (e.g. abundance `q(VMR)`).
- The Form tab lets you adjust the display (e.g. Add Line, Add XYError)

<img title="profiles in TOPCAT" src="img/Fig_6.png" alt="Fig_6.png" width="493">

 *Fig. 6: The Activation Actions window (Plot Table, Plane — altitude on Y)* 

- Go back to the table window and select another row: the plot updates upon selection. Use the vertical arrows to browse profiles quickly
- Wait a second if the interface does not react, or try another row. The files are read on the fly, and the display will not update if a file can't be read


> Note: you may want to first define subsets for each type of profile, so as to display them separately. This can be achieved by searching the table window on column values or by clicking Subsets in the icon bar (from the crossword-like icon to define several subsets in one go). Then go to the subset tab in the plot window and select subsets of interest.

### Load the data files in TOPCAT

- In the Activation Actions window, check the Load Table action: selecting a row retrieves the file under `access_url` (check the `access_format` column first, and set Table format accordingly — (auto) cover both VOTable and FITS tables, other formats such as ascii or CSV must be selected)
- Many formats are supported, the same that can be ingested directly (including PDS4 *tables*). Activation actions cannot mix formats, however: select rows with the same `access_format` first, then invoke the action - again, you can define a subset for each type
- The Download URL action directly downloads files on your disk. First check the download directory carefully, especially on Mac (files may end up in TOPCAT's bundle)
- The lightning & film icon (Invoke Selected Action on All Rows) applies the action to the whole current subset at once — a quick way to load all profiles before sending them to another tool, e.g. to compute a regional average (the next two icons will become available to pause or stop the sequence, and are helpful if you realize that the table is too long to be handled easily)
- A journal of actions is written in the Results field at the bottom (OK / fails)

See the [Datalink tutorial](https://github.com/epn-vespa/tutorials/blob/master/misc/datalink/DataLink.md) for illustrations of the method. 

Activation actions are not limited to plots and tables: images, spectra or web pages can be displayed on selection just as well, depending on the service (e.g. image previews in surface data services — see the [HRSC vs OMEGA tutorial](https://github.com/epn-vespa/tutorials/blob/master/surfaces/HRSC_vs_OMEGA/HRSC_vs_OMEGA-tutorial.md)).
You can also display a context image for georeferenced data using the Display HiPS cutout action (see the [Geoportal tutorial](https://github.com/epn-vespa/tutorials/blob/master/surfaces/geoportal_demo/Geoportal_demo.md))

## 4- Send results to other tools

Any table loaded in TOPCAT can be dispatched to other VO tools via SAMP (Interoperability menu):

- Start the tool of interest and make sure it is connected to the SAMP hub (TOPCAT is connected by default). It will receive all messages but will only load data it can handle
- Send table to… SPLAT-VO or Aladin — the receiving tool decides how to display the data

<img title="SAMP in TOPCAT" src="img/Fig_7.png" alt="Fig_7.png" width="650">

 *Fig. 7: Sending the table via SAMP from the Interoperability menu* 

### Save the data

- The plot windows can save publication-ready figures directly (Save as PNG/PDF/EPS in the plot toolbar)
- The data table itself can be saved in simple ascii format, as well as CSV, FITS, VOTable... e.g. for easy ingestion in IDL/GDL, python, or other environments

## To go further


- **ADQL query language** in the EPN-TAP context: [ADQL-for-EPN-TAP](https://github.com/epn-vespa/tutorials/blob/master/misc/ADQL/ADQL-for-EPN-TAP.md)
- **Science with profiles**: a similar workflow on Martian profiles, including model comparisons through DataLinks, is described in [profiles_Mars.md](https://github.com/epn-vespa/tutorials/blob/master/atmospheres/SPICAM_vs_MCD/profiles_Mars.md)
- **DataLinks**: retrieving associated products and server-side service calls from TOPCAT is described in [the DataLink tutorial](https://github.com/epn-vespa/tutorials/blob/master/misc/datalink/DataLink.md)
- **Image previews and spatial data**: activation actions also preview images (FITS/WCS options); see the [HRSC vs OMEGA tutorial](https://github.com/epn-vespa/tutorials/blob/master/surfaces/HRSC_vs_OMEGA/HRSC_vs_OMEGA-tutorial.md) for footprint work in TOPCAT and Aladin
- **All clients in one example**: [Data_access.md](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md) — portal, TOPCAT, SPLAT-VO, CASSIS, Aladin, TAPhandle, python
- For planetary data setups of TOPCAT and Aladin, see [setting\_up\_tools](https://github.com/epn-vespa/tutorials/blob/master/misc/setting_up_tools/setting_up_tools.md)