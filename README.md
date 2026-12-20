# Europlanet VESPA Tutorials

VESPA (Virtual European Solar and Planetary Access) is an integrated system connecting many data services related to the study of the Solar System, mostly developed in the frame of the EC-funded Europlanet programmes — see the main VESPA website: https://www.europlanet-vespa.eu/

**Search, visualise and analyse Solar System data from dozens of archives, in minutes, with or without code.**

The VESPA team has collected a set of tutorials covering data discovery, access, visualization, scientific analysis, and publication of Solar System data services. 


👉 **New here?** Start with [Simple data access](https://github.com/epn-vespa/tutorials/blob/master/misc/vespa-portal/VESPA_access.pdf): no installation, just a browser.

👉 **Comfortable with Python?** Jump to the [Jupyter notebook examples](#advanced-access-and-workflows).

👉 **Unfamiliar acronym?** See the [glossary](misc/glossary.md).

&nbsp;



<img src="https://vespa.obspm.fr/media/images/European-Union-Flag.svg" width="50" alt="EU flag">   Europlanet 2024 RI has received funding from the European Union's Horizon 2020 research and innovation programme under grant agreement No 871149.

---

# Getting started

**VESPA data life cycle:**

Discover → Access → Analyse → Publish → Share results



These tutorials provide a recommended entry point for new users:

| Level | Tutorial                                                                                                                                  | Main tools                                                        |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 🟢    | [Simple data access](https://github.com/epn-vespa/tutorials/blob/master/misc/vespa-portal/VESPA_access.pdf)                           | VESPA portal                                                      |
| 🟢    | [Accessing EPN-TAP services from different tools](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md)     | VESPA portal, TOPCAT, CASSIS, SPLAT-VO, Aladin, TAPhandle, python |
| 🟢    | [VESPA portal walkaround](https://github.com/epn-vespa/tutorials/blob/master/misc/vespa-portal/vespa-portal.md)                           | VESPA portal                                                      |
| 🟢    | [Configuring VO tools for planetary data](https://github.com/epn-vespa/tutorials/blob/master/misc/setting_up_tools/setting_up_tools.md) | TOPCAT, Aladin, AladinLite                                        |

**Levels**:

🟢 Beginner
🟡 Intermediate
🔴 Advanced


**[Glossary](misc/glossary.md)**


---

# Advanced access and workflows

These tutorials illustrate advanced access to EPN-TAP services, advanced VO usage, and programmatic workflows.

| Level | Tutorial                                                                                                                                                                                               | Main tools       |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| 🟡    | [Querying EPN-TAP services with ADQL](https://github.com/epn-vespa/tutorials/blob/master/misc/ADQL/ADQL-for-EPN-TAP.md) | ADQL, TOPCAT, python |
| 🟡    | [TOPCAT as an EPN-TAP client - Titan profiles](https://github.com/epn-vespa/tutorials/blob/master/misc/Tuto_Topcat_generic/TOPCAT_client_Titan.md)           | TOPCAT           |
| 🟡    | [Using EPN-TAP as a service API via python (from Encyclopedia of exoplanets)](http://exoplanet.eu/API/)                                                                                                     | Python           |
| 🟡    | [Accessing metadata and data of a public EPN-TAP service from Jupyter notebook (VIRTIS-VEx)](https://github.com/epn-vespa/tutorials/blob/master/misc/Jupyter-notebook-access/VVEX_demo.ipynb)          | Python, pyvo     |
| 🟡    | [Accessing metadata and data of a private EPN-TAP service from Jupyter notebook (VIRTIS-VEx)](https://github.com/epn-vespa/tutorials/blob/master/misc/Jupyter-notebook-access/VVEX_demo_private.ipynb) | Python, pyvo     |
| 🔴    | [Sending an EPN-TAP query to all EPN-TAP services in python and retrieving cumulative results](https://github.com/epn-vespa/tutorials/blob/master/misc/Jupyter-notebook-access/EPN_TAP_request.ipynb)  | Python, Registry |
| 🟡    | [Retrieving files under DataLink using TOPCAT](https://github.com/epn-vespa/tutorials/blob/master/misc/datalink/DataLink.md)                                     | TOPCAT           |
| 🔴    | [Using ST-MOC: Finding observations of Jupiter in telescopic archives (Jupyter notebook)](https://github.com/epn-vespa/tutorials/blob/master/misc/searching_archives/stmoc-jupiter.ipynb)                                | Python           |

---

# Publishing and sharing your data

Tutorials intended for data providers and service operators.

| Level | Tutorial                                                                                                                                                     |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔴    | [Installing an EPN-TAP service - broadlines](https://github.com/epn-vespa/tutorials/blob/master/misc/Installing-a-data-service/Installing-a-data-service.md) |

---

# Scientific use cases

The following tutorials illustrate how VESPA and VO tools can be used in various scientific domains.

## Atmospheres

* [Imaging spectroscopy: walkaround VIRTIS-Venus-Express](https://github.com/epn-vespa/tutorials/blob/master/atmospheres/vvex-imaging-spectroscopy-of-Venus/vvex-imaging-spectroscopy-of-Venus.md)
* [Comparing vertical profiles in the atmosphere of Mars (SPICAM vs MCD)](https://github.com/epn-vespa/tutorials/blob/master/atmospheres/SPICAM_vs_MCD/profiles_Mars.md)
* [Matisse used with VIRTIS-VEx](http://www.europlanet-vespa.eu/tutos/MATISSEforVESPAtutorial.pdf)

## Surfaces and Planetary Mapping

* [Planetary maps and images in Aladin](https://github.com/epn-vespa/tutorials/blob/master/surfaces/Aladin_Hips_MOC/Images_Aladin.md)
* [Spatial searches - VESPA geoportal demo](https://github.com/epn-vespa/tutorials/blob/master/surfaces/geoportal_demo/Geoportal_demo.md)
* [Mapping sparse spatial data with TOPCAT (VIRTIS-Rosetta)](http://www.europlanet-vespa.eu/tutos/VES-23855284-081219-0903-426.pdf)
* [Studying lunar craters with TOPCAT and Aladin](http://www.europlanet-vespa.eu/tutos/Tutorial_Lunar_Crater_database_en.pdf)
* [Cross-matching overlapping observations from EPN-TAP services (HRSC vs OMEGA vs SPICAM)](https://github.com/epn-vespa/tutorials/blob/master/surfaces/HRSC_vs_OMEGA/HRSC_vs_OMEGA-tutorial.md)
* [Plotting shape models of small bodies in TOPCAT](https://github.com/epn-vespa/tutorials/blob/master/surfaces/shape_models/shape_models.md)

## Spectroscopy

* [CASSIS as a spectroscopy tool for VESPA](http://www.europlanet-vespa.eu/tutos/CASSIS_VESPA_tutorial.pdf)
* [Cross-matching services: spectra of TNOs](https://github.com/epn-vespa/tutorials/blob/master/surfaces/TNO_spect/TNO_spectroscopy.md)
* [Plotting bandlists in TOPCAT (SSHADE)](https://github.com/epn-vespa/tutorials/blob/master/surfaces/bandlists/bandlists.md)
* [Comparing observations with laboratory spectra](https://github.com/epn-vespa/tutorials/blob/master/surfaces/asteroid_spect/Spectro_asteroids.md)

## Magnetospheres and Plasma Physics

* [APIS - Auroral Planetary Images and Spectra](https://github.com/epn-vespa/tutorials/blob/master/magnetospheres/APIS-Tutorial/APIS-Tutorial.md)
* [Searching data for a space mission phase with 3DView (Cassini Titan fly-by)](https://github.com/epn-vespa/tutorials/blob/master/magnetospheres/cassini-titan-flyby/README.md)
* [Connection of Helio Tools, AMDA & 3DView: CME impact on Venus and Earth](https://github.com/epn-vespa/tutorials/blob/master/magnetospheres/Connection-between-HELIO-and-IMPEx-tools/Tutorial.md)
* [Mars Global Surveyor plasma data compared with models](https://github.com/epn-vespa/tutorials/blob/master/magnetospheres/Mars-Global-Surveyor-plasma-data-compared-with-models/Mars-Global-Surveyor-plasma-data-compared-with-models.md)
* [Magnetodisc modelling](https://github.com/epn-vespa/tutorials/blob/master/magnetospheres/MDISC/README.md)
* [ExPRES/MASER modelling of radio emissions](https://github.com/epn-vespa/tutorials/blob/master/exoplanets/ExPRES-tutorial/ExPRES-Tutorial.md)
<!-- * [HAPI — heliophysics time-series](http://www.europlanet-vespa.eu/tutos/hapi-tutorial.pdf) -->

## Exoplanets

* [Plotting exoplanets with TOPCAT and Aladin — simple plots](http://www.europlanet-vespa.eu/tutos/vo_description_basic.pdf)
* [Plotting exoplanets with TOPCAT and Aladin — advanced plots](http://www.europlanet-vespa.eu/tutos/vo_more_advanced.pdf)


---

# Beyond planetary science

General VO tutorials (stellar and extragalactic data, VO tools, Simbad, CDS services, Heliophysics...)
are listed on the 

* VESPA web site, [tutorials page](http://www.europlanet-vespa.eu/tutos.shtml)

---

# Reference material

These tutorials focus on technical methods, coordinate systems, and reusable procedures. They describe Astropy procedures with planetary coordinates:

* [Mars body-fixed frame and representation conversions (Jupyter notebook)](https://github.com/epn-vespa/tutorials/blob/master/surfaces/astropy-planetary-coordinate-frames/bodyfixed-frame-conversions.ipynb)
* [Planetary images WCS manipulations (Jupyter notebook)](https://github.com/epn-vespa/tutorials/blob/master/surfaces/astropy-planetary-coordinate-frames/planetary-images-wcs.ipynb)
* [Manipulating fireball network data (Jupyter notebook)](https://github.com/epn-vespa/tutorials/blob/master/misc/fireball_networks/Fireball_networks.ipynb)

---

# Legacy material

* [Video tutorials](https://github.com/epn-vespa/tutorials/blob/master/misc/VESPA-Video-Tutorials/VESPA-Tutorial-Video.md)

These videos originate from the FP7 Europlanet-RI programme (2009–2012). Some content remains useful, but interfaces and workflows have evolved significantly since their production. In particular, the VESPA portal, Aladin, TOPCAT, and several VO services now provide additional features not covered in these videos.

* [CRISM cubes in TOPCAT and Aladin](https://github.com/epn-vespa/tutorials/blob/master/surfaces/jra-t4-EPN1-CRISM/jra-t4-EPN1-CRISM-Tutorial.md)
* [Using QGIS plugin to obtain vector data from VO and place into QGIS](https://github.com/epn-vespa/tutorials/blob/master/surfaces/vo_qgis_plugin/vo-qgis-plugin.md)

These two tutorials are based on the deprecated CRISM service at Constructor University. They still provide indications about sending VO data to the QGIS application (with dedicated plugin).

---

## Citing VESPA

This corpus is archived on Zenodo: concept DOI: concept DOI: [10.5281/zenodo.25451860](https://doi.org/10.5281/zenodo.25451860)

If your research benefits from the use of VESPA, we would appreciate if you could include the following acknowledgement and reference in your publication:

> "This research has made use of the VESPA portal and services (https://vespa.obspm.fr) funded by the European Union's Horizon 2020 research and innovation programme under grant agreement No 871149."

> Erard, S., Cecconi, B., Le Sidaner, P., et al., 2018. VESPA: A community-driven Virtual Observatory in Planetary Science. Planetary and Space Science 150, 65. doi:[10.1016/j.pss.2017.05.013](https://doi.org/10.1016/j.pss.2017.05.013)

Please also acknowledge the original data providers and archives (e.g. ESA/PSA, NASA/PDS), as indicated on the service pages

Metadata produced by VESPA are distributed under the Etalab Open License 2.0 (compatible with CC-BY 2.0); the data themselves remain under the terms of their original providers and archives.