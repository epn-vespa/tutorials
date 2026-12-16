# VIRTIS/Venus-Express: exploring spectral cubes



## Summary

We're showing how to search for data in EPN-TAP data services from various environments, and display the results. This tutorial uses spectral data as an example.

This tutorial walks through an **imaging spectroscopy** use case on the `vvex` service: finding VIRTIS spectral cubes of Venus, checking their footprints and observing conditions, downloading one cube, and extracting spectra from it with VO tools. 

[The VVEx service and its data](#1--the-vvex-service-and-its-data)  
[Find the cubes](#2--find-the-cubes)  
[Inspect the metadata in TOPCAT](#3--inspect-the-metadata-in-topcat)  
[Footprints](#4--footprints)  
[Get a cube](#5--get-a-cube)  
[Explore the cube in APERICubes](#6--explore-the-cube-in-apericubes)  
[Analysing the spectra in VO tools](#7--analysing-the-spectra-in-vo-tools)  
[To go further](#to-go-further)  

### Change log

| Version | Author | Notes |
| ------- | ------ | ----- |
| 1.4 | S. Erard, B. Cecconi, P. Le Sidaner, F. Henry, <br> R. Savalle, C. Chauvin | 7/1/2017 Original VIRTIS/Venus-Express demo |
| 2.0 | S. Erard, C. Azria | 15/12/2026 Rebuilt with modern tools |

### Requirements and dependencies

- Any web browser (VESPA portal: https://vespa.obspm.fr)
- [TOPCAT](http://www.star.bristol.ac.uk/~mbt/topcat/) (tables, plots, spectra quick-look)
- [Aladin](https://aladin.cds.unistra.fr/) (images, footprints)
- [SPLAT-VO](https://www.g-vo.org/pmwiki/About/SPLAT) (spectra)
- [CASSIS](https://cassis.irap.omp.eu/) (spectra)
- For section 6: APERICubes (online spectral cube slicer)

### Keywords

Atmospheres 
Venus-Express
VIRTIS
imaging spectroscopy
spectral cube
TOPCAT
Aladin
APERICubes

## 1- The VVEx service and its data

The `vvex` service gives access to imaging spectroscopy data from the VIRTIS instrument on the ESA Venus-Express mission. VIRTIS-M (with two mapping channels, in the visible and NIR ranges) is an imaging spectrometer operating in push broom mode: a set of spectra is acquired at each time step, the second spatial dimension is acquired through time. VIRTIS-H (the HR channel, NIR only) is an échelle spectrometer operating in whisk broom mode (one spectrum per time step). Both channels provide a spectral cube for each observation session — a 1D or 2D image with one spectral dimension, where every pixel carries a spectrum. Each spectral cube is associated with a geometry file, another cube providing computed coordinates, footprints, illumination angles, local time, etc. The EPN-TAP service is described here: [https://sites-lira.obspm.fr/data-services/virtis-venus-express-archive/](https://sites-lira.obspm.fr/data-services/virtis-venus-express-archive/)

The original dataset is archived at the [PSA](https://archives.esac.esa.int/psa/) (ESA), and the VESPA service exposes their metadata through the EPN-TAP protocol: one row = one granule = one cube, with target, time, location, spectral coverage, and a direct link to the PSA file. This encompasses the orbital phase of the mission (including targets other than Venus) and provides access only to calibrated data and geometry files (45,864 files in total). The service is hosted at the PI institute - the metadata have been partly rebuilt and some inconsistencies have been fixed relative to the PSA version.

This tutorial exploits the datacube structure: we will use the spatial metadata to select an observation, then open the cube itself to extract spectra at chosen locations.

Some metadata facts on this service:

- c1/c2 coordinates provide longitude and latitude of the FOV projected at the top of the cloud layer (at 60 km), with min and max values (bounding box for cubes). The opacity of the Venus atmosphere is such that the radiation originates near the cloud top. Lines of sight being nearly vertical, the projected position at 60 km is a good approximation of the emission region, down to the ground.
- the `coverage` column provides MOC footprints — which is much more precise than the `c1min/c1max` bounding box. Footprints include only spectra intercepting the cloud layer and are provided on top of this layer (i.e., pixels pointing above the clouds are not included in the footprints); beware that these MOC are limited in resolution and may look discontinuous in some cases, in particular for H sessions.
- Both coordinates and coverages correspond to the part of a session intercepting the cloud layer. Sessions intended to study the upper atmosphere or other bodies (about 5%) are entirely located in the sky and have NULL coordinates and no coverage.
- RA / Dec coordinates are provided to document pointing in inertial mode (set to -999.99 otherwise)
- data files are described with `dataproduct_type` = `sc` (spectral cube) while geometry files are described as `cu` (cube). Spectral cubes provide calibrated radiance as a function of wavelength plus instrumental parameters, while geometry cubes contain much more metadata than the table itself, e.g., coordinates projected on several layers.

## 2- Find the cubes

On the [VESPA portal](https://vespa.obspm.fr), search all public data services from the entry page:

- Enter search parameters, e.g.:
  - `Target_name` = Venus
  - `Dataproduct_type` = spectral cube
- Add constraints if needed, e.g. a time range (June–August 2006) and a location (`c2max < 0` selects the southern hemisphere)

The `vvex` service appears with a result count; click the service name to get the list of matching granules. In the service result page, the search menu contains an additional tab (`Other`) providing access to service-specific parameters such as local time and solar longitude.

<img src="img/Portal_vvex.png" width="600" alt="Portal search">

*Figure 1. Portal search for Venus cubes.*

> **Alternative: direct ADQL** (any TAP client, e.g. TOPCAT's VO > TAP query or the [ADQL tutorial](https://github.com/epn-vespa/tutorials/blob/master/misc/ADQL/ADQL-for-EPN-TAP.md)):

> send this query to http://voparis-tap-planeto.obspm.fr/tap
> ```sql
> SELECT TOP 20 granule_uid, time_min, c1min, c1max, c2min, c2max, local_time_min
> FROM vvex.epn_core
> WHERE dataproduct_type = 'sc'
> ```
>
> In EPNCore 2.0, spectral cubes are coded `sc` in the `dataproduct_type` vocabulary (http://voparis-ns.obspm.fr/rdf/epn/2.0/product-type) — this is supported by the portal, but in ADQL, check the vocabulary page before filtering on an enumerated column. 

## 3- Inspect the metadata in TOPCAT

From the portal result list, click `All metadata / Send table`: TOPCAT receives the full metadata table for the selected granules (or select some lines first and use `Metadata selection`).

In TOPCAT:

- Double-click the table name to open it and browse the column descriptions
- **Sky plot** (or Graphics > Sky plot) with `c1min`/`c2min` gives a spherical map of the cube locations on Venus; in the **Form** tab, set **Mode = Aux** with `local_time_min` as the parameter to colour the points by local time. 
- In **Axes > Projection**, uncheck `Reflect longitude axis` to plot longitude the correct way. 
- In **Aux Axis > Map** use a colour map with uniform or progressive density to display quantities with continuous values. 

<img src="img/TOPCAT_Simple_SkyPlot.png" width="600" alt="TOPCAT sky plot">

*Figure 2. Sky plot of cube locations, coloured by local time.*

- To plot a **cylindrical map** with `c1min` vs `c2min`, select Projection = car0 in the Axes > Projection tab
- Use **Time plot** with `time_min` vs `c2min` to display the coverage of latitudes over time. Using Aux on `solar_longitude_min` identifies successive Venus years and seasons
- Clicking a point in any plot highlights it in the other plots and in the table — an efficient way to track outliers


<img src="img/TOPCAT_CylMap.png" width="600" alt="Cylindrical map">

*Figure 3. Cylindrical map in TOPCAT.*

> Note: if you want to plot the average coordinates rather than the initial ones, the right way is to enter
> `Long = mod(toFloat(c1max)-toFloat(c1min),360) / 2 + c1min` and `Lat = (c2min+c2max)/2` 

> This will however produce an accumulation of points around the 180° meridian, due to footprints which include a pole.


<img src="img/TOPCAT_timePlot.png" width="600" alt="Time plot">

*Figure 4. Latitude coverage over time in TOPCAT.*


## 4- Footprints

In EPN-TAP, detailed spatial footprints can be provided either in `s_region` (a contour, STC-S format) or `coverage` (a MOC, ascii serialization). In the VVEx service, only the coverage parameter is provided.

- **In Aladin**: from the portal result list, click **Footprints / Send coverage MOCs** — Aladin opens and displays the footprint as a MOC on a 3D sphere (load a background map of the target first, here a Venus HiPS, to give the footprint context). Rotate, zoom, and compare footprints with the underlying surface.

<img src="img/VVEX_MOC.png" width="600" alt="MOC footprints">

*Figure 5. MOC footprints in Aladin, a few H channel sessions.*

- **In TOPCAT**: Use the **Area layer** in the Sky Plot window to plot the actual footprints from the `coverage` column of the table.


<img src="img/TOPCAT_MOC.png" width="600" alt="MOC footprints">

*Figure 6. MOC footprints in TOPCAT, selection of H channel sessions.*

- **With ADQL**: you can also query the footprints server-side with a spatial constraint - this will work with recent DaCHS servers like this one:

```sql
SELECT TOP 10 * FROM vvex.epn_core
WHERE 1 = contains(MOC('2/185'), coverage)
```

- If all else fails (no footprint provided) you can still plot the bounding box easily in the Sky Plot window with a **quadrilateral layer**. Bounding boxes include the actual footprints and may be much larger, but may provide an acceptable approximation for relatively small and regular footprints (this is more adapted to OMEGA than VIRTIS boxes; OMEGA does not provide MOC or contours)

> **Caution**: Where c1 or c2 coordinates are missing (= NULL), no query will provide any result. 


<img src="img/TOPCAT_box_OMEGA.png" width="600" alt="bounding boxes">

*Figure 7. Approximate footprint boxes with a quadrilateral layer in TOPCAT, selection of Mars-Express/OMEGA sessions.*


## 5- Get a cube

Back in the portal result list:

- Select one line (or several) and click **Data selection / Download** to retrieve the files from the PSA;
- Or copy the `access_url` of a granule to download it directly.


VIRTIS-M cubes have identifiers starting with `VI` or `VV`.
All files are PDS3 products with attached labels. `access_estsize` gives the size in kB before you commit to a download.

## 6- Explore the cube in APERICubes


From the portal, select one VIRTIS-M Infrared cube and click **Data selection / Send VIRTIS PDS cube** —&nbsp;file VI0067_02.CAL, acquired on the night side, is a good candidate for display. The cube is sent to APERICubes, which opens a new browser tab. 

APERICubes is a dedicated tool to explore VIRTIS-M data cubes only (either from Venus-Express or Rosetta).

- Validate the dialogues (and wait a bit — the PDS3 file is read and converted on the fly)
- Select a channel with a spatial structure, e.g. channels 75 (CO₂ window at 1.73 µm) or 26 (O₂ airglow at 1.27 µm), both prominent on the night side)
- The image display is a Java emulation of ds9 with similar controls. Adjust the contrast by clicking and dragging over the image
- Click a location in the image: the corresponding spectrum is plotted below
- Or select a box region and move it on the image: you get an average spectrum and box statistics, plus a 3D plot and transects

> Note: Venus night side spectra are dominated by the thermal emission of the cloud layer, which is at moderate temperature (~ 250 K). It is essentially opaque and blocks the emissions of the much warmer (~ 700 K) deep layers. Those however show up through narrow atmospheric "windows" and appear as peaks, mostly between 1 µm and 2.3 µm. High altitude clouds signatures and O₂ recombination emission superpose on this.

<img src="img/APERICubes.png" width="600" alt="APERICubes display">

*Figure 8. APERICubes: channel 75 of a VIRTIS-M cube, with the spectrum of the clicked location.*

To push the results to desktop tools: 

- Register with the SAMP hub (if needed) and validate
- then use the **Send ... via SAMP** buttons
- images and cubes display in Aladin, spectra in TOPCAT, CASSIS, and SPLAT-VO


> Notes: VIRTIS files are read with an IDL/GDL library on the APERICubes server - the same thing can be achieved on a Jupyter notebook with a recent version of IDL and the python bridge installed. The extracted products are converted here to fits, but are only for display —&nbsp;most metadata are lost in the conversion. 


## 7- Analysing the spectra in VO tools

Once spectra are sent via SAMP (or loaded from files), each tool brings its own analysis:

- **TOPCAT** receives spectra from APERICubes and can overplot selections: use a **Plane plot** on the spectral channels, **New line form** to connect the channels, add **positional layers** to overplot several spectra. 

<img src="img/TOPCAT_Spectro.png" width="600" alt="TOPCAT spectra">

*Figure 9. A spectrum displayed in TOPCAT.*


- **CASSIS** will first display a metadata panel; click the `Display spectrum` button. Shift gives information on mouse location, click and Alt-click put markers, Alt-drag selects a region (used in the Advanced Fit tab), the **Tools** tab combines spectra (resampled to a common wavelength vector on the fly). The Species tab accesses internal line databases which are mostly ISM-related, including LTE and RADEX modelling.

<img src="img/CASSIS.png" width="600" alt="CASSIS spectra">

*Figure 10. Two spectra in CASSIS with difference.*

- **SPLAT-VO** displays the spectrum directly. It includes analysis functions (continuum and band measurements) from the Analysis menu of the plot window, line identifications via the Option menu, or spectrum combinations from the Operations menu of the main window.

<img src="img/SPLAT_spectra.png" width="600" alt="SPLAT spectra">

*Figure 11. Two spectra in SPLAT-VO with difference.*

See the `Data access in the VO` tutorial for further examples.


## To go further

- [Python access to VIRTIS data](https://github.com/epn-vespa/tutorials/blob/master/misc/Jupyter-notebook-access/VVEX_demo_private.ipynb) — python access and Jupyter notebooks
- [ADQL queries on EPN-TAP services](https://github.com/epn-vespa/tutorials/blob/master/misc/ADQL/ADQL-for-EPN-TAP.md) — query patterns, MOC footprints, vocabularies
- [Data access in the VO](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md) — general EPN-TAP data access workflows
- [Using TOPCAT as an EPN-TAP client](https://github.com/epn-vespa/tutorials/blob/master/misc/Tuto_Topcat_generic/TOPCAT_client_Titan.md) — the Titan atmospheric profiles walkthrough, similar TOPCAT techniques
- The [VESPA portal](https://vespa.obspm.fr) and the original demo (old version, kept as reference)
- Support: [support.vespa @ obspm.fr](mailto:support.vespa@obspm.fr)

