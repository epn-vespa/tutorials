# Querying EPN-TAP services with ADQL

## Summary

This tutorial shows how to write robust queries against EPN-TAP services, avoiding empty or misleading results. The first part covers basic queries; the second part covers service discovery and less common cases. This is a practical cheat sheet rather than an ADQL course (see references below for this); examples use the Titan atmospheric profiles service (`titan_profiles`, Cassini/CIRS experiment).

[Introduction](#introduction)  
[Basic](#part-i--basic)  
[Advanced](#part-ii--advanced)  
[ADQL or the VESPA portal?](#adql-or-the-vespa-portal)  
[To go further](#to-go-further)  

### Change log

| Version | Author   | Note      |
| ------- | -------- | --------- |
| 1.0     | S. Erard | 4/12/2026 |
| 1.1     | S. Erard | 16/12/2026 |

### Requirements and dependencies

Any TAP client: TOPCAT (VO > TAP query), [pyvo](https://pyvo.readthedocs.io/) in python, VESPA portal in ADQL query mode, TAPHandle in a browser, or a direct HTTP request to `/tap/sync`. 

Basic knowledge of EPN-TAP data services, see [Data_access.md](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md).

Examples below use the planetary science server at Paris Observatory (on DaCHS): `http://voparis-tap-planeto.obspm.fr/tap` 

### Keywords

ADQL
EPN-TAP
TAP
EPNCore

## Use case

Retrieving and filtering granule metadata from an EPN-TAP service: select one target, one data type, filter on quantity and coverage, and know what a service actually contains before using it.

## Introduction

EPN-TAP services expose one main table per service: `<schema>.epn_core`. 

One row = one *granule*, i.e. a data element described by its metadata: target, acquisition time, spectral range, instrument, access URL... The data can be either a data product linked in the table, a set of scalar values included in the table, or a parameterized call to a data service. Several rows may refer to the same observation and present, e.g., different products or different formats. 

ADQL queries return the metadata, including access links if any — the data products themselves are retrieved separately from `access_url` (see [TOPCAT as an EPN-TAP client](https://github.com/epn-vespa/tutorials/blob/master/misc/Tuto_Topcat_generic/TOPCAT_client_Titan.md)) and in some cases from `datalink_url` (see the [DataLink tutorial](https://github.com/epn-vespa/tutorials/blob/master/misc/datalink/DataLink.md)). 

# Part I — Basic

## 1- First queries

The service name is the schema name, and the table is always qualified as `<schema>.epn_core`. Run this first, to check that the service answers and to see the column set:

```
SELECT TOP 100 * FROM titan_profiles.epn_core
```

Then count the content, before any filtering:

```
SELECT COUNT(*) FROM titan_profiles.epn_core
```

→ 6416 granules in the entire table (at the time of writing). 

**Good practices** to reduce the traffic:

- Use `COUNT(*)` to get the number of granules in the service table without transferring them (this reduces the load on the server)
- Use `TOP` to avoid demanding queries, especially for tests
- Select only the columns you need, not `SELECT *`, once the first look is done
- Add constraints progressively, checking the result at each step

**Beware** `TOP N` limits the number of *returned* rows. A query that returns exactly N rows is probably truncated and incomplete.

## 2- EPNCore conventions

Parameters in `epn_core` tables are always provided with given units and conventions, whatever the units used in the attached data files.

- **Time**: `time_min`/`time_max` in Julian Days
- **Spectral range**: `spectral_range_min`/`max` in Hz (as well as other spectral quantities)
- **Spatial coordinates**: the c1-c2-c3 parameters provide a 3D spatial coverage in various frames, as indicated by the `spatial_frame_type` parameter
- **Body-fixed coordinates**: resolved observations of surfaces and atmospheres are usually located in body-fixed frame (`spatial_frame_type` = body) where coordinates provide the position on the target: `c1min`/`c1max` (longitude), `c2min`/`c2max` (latitude) in degrees, `c3min`/`c3max` = altitude in km (optional). Longitudes are always provided in eastward convention
- **Sky coordinates** are identified by `spatial_frame_type` = celestial, with `c1min`/`c1max` = right ascension and `c2min`/`c2max` = declination
- **Enumerated fields** (`dataproduct_type`, `spatial_frame_type`...) take values from controlled lists — read the [EPNCore specification](https://ivoa.net/documents/EPNTAP) before filtering on them
- **Physical quantities** are identified by UCD descriptors in **`measurement_type`** 
- **Multiple values** are accepted for many parameters, as lists separated by `#` (e.g. `phys.pressure#phys.temperature#phys.abund`)

You very often want to plot metadata from the table in TOPCAT to understand a data collection. This may involve conversions (e.g., time and spectral coordinates) which are described in [Setting up tools.md](https://github.com/epn-vespa/tutorials/blob/master/misc/setting_up_tools/setting_up_tools.md).

## 3- Filtering

A query is made more specific by using a `WHERE` clause to **add constraints on parameters**.

When assessing such constraints, you often refine the results iteratively to get a limited number of results. You therefore do not need to download the actual result at each step, and `COUNT` is again useful to **reduce the load on the server**, e.g.:

```
SELECT COUNT(*) FROM vvex.epn_core WHERE c2min BETWEEN -5 AND 5
```


String values take **single quotes** (double quotes are reserved for identifiers in ADQL):

> Note: when copy/pasting ADQL queries from a text document, check that quotes are single straight ones, not curly ones - those will produce errors with no specific message

```
SELECT TOP 5 granule_uid, obs_id, c1min, c2min
FROM titan_profiles.epn_core
WHERE species = 'HCN'
```

`LIKE` with `%` wildcards handles **partial matches** — useful on names and identifiers:

```
SELECT TOP 2 granule_uid, c1min FROM titan_profiles.epn_core
WHERE obs_id LIKE '%106E%'
```

→ `0N_106E_Ls34_profT_t`, c1min = 106.0: the observation id may encode more information than the columns (here: 0° latitude, 106° East longitude, solar longitude Ls = 34, temperature profile).

**Combine constraints** carefully according to standard algebra:

```
WHERE target_class = 'planet'
  AND (instrument_name = 'VIRTIS' OR instrument_name = 'OMEGA')
```

**Before filtering on a quantity**, check what the service actually contains — e.g. the altitude coverage of the profiles:

```
SELECT MIN(c3min), MAX(c3max) FROM titan_profiles.epn_core
```

→ 0 to 722.81 km: the altitude coverage of the service.

**NULL values:** In EPN-TAP many parameters are optional and may be NULL. Two things to know:

- The correct way to check if a parameter is empty uses `IS NULL` / `IS NOT NULL` — a comparison with NULL (e.g. `column_name = NULL`) would return incorrect results:

```
-- rows where the parameter is available
WHERE spectral_range_min IS NOT NULL

-- rows where the parameter is missing
WHERE spectral_range_min IS NULL
```

- Filters in the WHERE clause will therefore reject absent values: `WHERE c3min > 200` silently drops the rows where `c3min` is NULL. This is not necessarily what you expect, especially with the != operator; depending on the context, you may want to write:

```
SELECT * FROM titan_profiles.epn_core WHERE species != 'HCN' OR species IS NULL
```

If a column matters, check first that it is populated:

```
SELECT COUNT(*), COUNT(c1min), COUNT(species) FROM titan_profiles.epn_core
```

→ 6416 / 6416 / 1146: on this service every granule has coordinates, but only some have indication of species (the others are T/P profiles only). COUNT(*) counts all rows; COUNT(column) only counts non-null / non-NaN values — comparing them shows how many granules actually carry a parameter.

**Optional parameters:** EPN-TAP allows optional and free parameters in service tables. Do not assume that such parameters are present in all related services, e.g., `solar_longitude_min/max` (optional) is often present in atmospheric services but not always; `mars_year` (free parameter) is only present in a few services which require it. Queries on absent parameters will produce an ADQL error.

## 4- Ranges and intervals

Coverages are always provided as intervals defined by two columns to cover all situations (`time_min`/`time_max`, `spectral_range_min`/`max`, `solar_longitude_min`/`max`, `c1min`/`c1max`...).

- To select granules *entirely included* in a search range, constrain both ends:

```
WHERE time_min >= 2456650 AND time_max <= 2457120
```

- To select granules *overlapping* (partly included in) a range (e.g. solar longitudes 30–40°), invert the bounds and conditions:

```
WHERE solar_longitude_min <= 40 AND solar_longitude_max >= 30
```

This selects intervals that overlap the search range even if they are not entirely contained in it — usually what a search means.

- To select granules *containing* the entire search range (e.g. solar longitudes 30–40°):

```
WHERE solar_longitude_min <= 30 AND solar_longitude_max >= 40
```

This is a particular case of the previous one, providing less results.

## 5- Explore and sort

(If you are running these queries from TOPCAT's TAP panel, set Query mode to Quick Look to get immediate, temporary results)

First check what `granule_gid` tells you, as it is intended to group granules of similar nature. The logic is however left to the provider and depends on the service (in this case, different types of profiles).

```
SELECT DISTINCT granule_gid FROM titan_profiles.epn_core
```

Then, `GROUP BY` with `COUNT` is the fastest way to know what a service really contains:

```
SELECT species, COUNT(*) FROM titan_profiles.epn_core
GROUP BY species ORDER BY COUNT(*) DESC
```

→ on `titan_profiles`: an empty species first (the temperature/pressure profiles, 5270 granules), then C2H2 (284), C2H6 (282), HCN (282), and so on.

Use `ORDER BY` when the order matters. The sort is performed before the `TOP` cut, so `TOP n` always returns the same list. Conversely, `TOP n` without `ORDER BY` does not guarantee which rows are returned:

```
SELECT TOP 20 granule_uid, c1min, c1max
FROM titan_profiles.epn_core
ORDER BY c1min
```

# Part II — Advanced

## 6- Finding services and tables: registry, TOPCAT, TAP_SCHEMA

A basic problem is to identify a table of interest for your science (which server, which schema?). The VO addresses this question with a global registry of services which keeps track of all public information. The registry can also be queried with TAP but this can however be demanding, especially for the many astronomy services. Shortcuts exist:

- The **VESPA portal** uses a local registry of validated EPN-TAP services. Queries from the entry page are sent to all these services, so you can identify tables of interest from their content
- From **TOPCAT**'s TAP window you can search services in the VO registry by keywords. The Select service tab will identify servers of interest (Keywords field, possibly using the By Service Properties sub-tab, checking the Description box): type `PADC`, select the Paris node, and the list of `*.epn_core` tables is there. Then go to the Use service tab and enter a keyword in the Find field, with the description box checked (e.g., `mars`)
- **Aladin** uses a similar system to search its data tree. The Select field at the bottom left accepts keywords and expressions. Look for EPN-TAP results in the Solar System > Tabular data directory (other results in Solar System are planetary HiPS)
- The **VO registry** also has web interfaces (not covered here; the clients above wrap it)

When looking for details on a server's tables, TOPCAT's Use Service panel provides several subtabs. See also its examples about TAP_SCHEMA (you may want to set Query mode to Quick Look to get immediate results).

## 7- Hashlist columns

Columns such as `measurement_type` (or `alt_target_name` in some services) may hold hash-separated lists. `LIKE '%phys.abund%'` mostly works but will also match substrings. The function `ivo_hashlist_has` properly splits the value into sub-strings:

```
SELECT TOP 10 granule_uid FROM titan_profiles.epn_core
WHERE ivo_hashlist_has(measurement_type, 'phys.abund') = 1
```

This syntax is not standard ADQL but is supported by most EPN-TAP servers (those running on DaCHS). 

## 8- Using footprints

Some services expose complex spatial footprints in two possible formats: `s_region` provides a contour (STC-S format), while `coverage` provides a MOC or ST-MOC (ascii serialization). Such footprints are typically more accurate (smaller) than bounding boxes built from C1/C2 coordinates.

The ADQL geometric functions (`POINT`, `CIRCLE`, `CONTAINS`, `INTERSECTS`...) apply to contours. They have been originally designed for celestial footprints and their use can be difficult on planetary targets (e.g., issues can occur at the poles, or with very large footprints of orbital images).

MOC usage is more robust and faster in python (MOCpy library; use MOC-set for writing). In ADQL context, the same geometric functions can be used on MOC (at least on recent DaCHS servers), for instance (Fig. 1):

```
SELECT TOP 10 * FROM vvex.epn_core 
WHERE 1=contains(MOC('2/185'), coverage)
```

Here, the MOC command builds the searched footprint from an ascii string. A practical difficulty is to handle long ascii strings - but you can remove the highest orders if needed.

The MOC command can also convert a `s_region` to MOC, with the desired order as a first argument:

```
SELECT TOP 10 MOC(5, s_region) FROM lunar_craters.epn_core
```

This syntax is a powerful help to cross-match different services on spatial footprints.

<img src="img/Fig_1.png" width="500">

*Fig. 1: Result of a spatial query on MOC in TOPCAT*


## 9- Target names

Target names are difficult to handle for solar system bodies, which have many designations. New designations may appear over time (in particular: asteroid or satellite names) but are not always updated in services tables.

- Use quaero (or another name resolver) to retrieve all aliases of the target and run the query on all aliases if possible. This is what the VESPA portal does when selecting a proposed value in the target_name field
- When using a single value, query the `alt_target_name` parameter rather than the `target_name` one (or both) to make sure you retrieve all results, especially when looking for many small bodies
- You may want to also specify `target_class` to remove the few homonyms
- Beware however that some services publish variations on names which are not covered by quaero (e.g., removed spaces, transcription of non-ascii characters, etc)

This is an example of query generated by the VESPA portal when using quaero:

```
SELECT * FROM m4ast.epn_core 
WHERE (1 = ivo_hashlist_has(lower("target_name"),lower('Vesta')) 
OR 1 = ivo_hashlist_has(lower("target_name"),lower('00004')) 
OR 1 = ivo_hashlist_has(lower("target_name"),lower('1807 FA')) 
OR 1 = ivo_hashlist_has(lower("target_name"),lower('20000004')) 
OR 1 = ivo_hashlist_has(lower("target_name"),lower('4')) 
OR 1 = ivo_hashlist_has(lower("target_name"),lower('I07F00A'))) 
AND ("target_class" LIKE '%asteroid%')
```

## 10- Command line queries

ADQL queries can be sent from the command line on Unix systems :

- Using curl with post:

```
curl -s -A "my-script/1.0 (+contact@example.org)" \
  "http://voparis-tap-planeto.obspm.fr/tap/sync" \
  --data-urlencode "REQUEST=doQuery" \
  --data-urlencode "LANG=ADQL" \
  --data-urlencode "FORMAT=csv" \
  --data-urlencode "QUERY=SELECT COUNT(*) FROM titan_profiles.epn_core"
```

- Using curl with get:

```
curl -s -A "my-script/1.0 (+contact@example.org)"  "http://voparis-tap-planeto.obspm.fr/tap/sync?REQUEST=doQuery&LANG=ADQL&FORMAT=csv&QUERY=SELECT%20COUNT(*)%20FROM%20titan_profiles.epn_core"
```

- Using wget with get

```
wget -qO- --user-agent="my-script/1.0 (+contact@example.org)" \
  "http://voparis-tap-planeto.obspm.fr/tap/sync?REQUEST=doQuery&LANG=ADQL&FORMAT=csv&QUERY=SELECT%20COUNT(*)%20FROM%20titan_profiles.epn_core"
```


> **Note**: `REQUEST=doQuery` will be deprecated in the future but is still required at the time of writing.

> **Note**: Identify your script. When querying services repeatedly from a script, set a User-Agent with your tool name and a contact (e.g. curl -A "my-script/1.0 (+me@example.org)"). This helps operators distinguish automated from human traffic and lets them contact you instead of blocking you if something goes wrong. Use the User-Agent header, not an ad-hoc query parameter (will not be supported in the long run). Note that the (IVOA-...) marker in a User-Agent is reserved for operational traffic (validation, monitoring, harvesting), not for science queries.

## 11- Large or long-running queries

Check the size of the answer first: `SELECT COUNT(*)` with the same constraints is evaluated server-side and only returns a number — refine the query if it is too large before launching the download.

If you expect many requests and want to see all results:

- Remove the limit of returned rows in the query (`TOP n`) but also check the client-side row limit (TOPCAT, TAPHandle, and most VO tools have one. It is called `Max Rows` in TOPCAT, `Result limit` in TAPHandle, `Limit to` in DaCHS, etc)
- Use asynchronous execution for long-running queries (`/tap/async`, or the async option of your client), and poll the job. Some clients can specify a time-out limit in this mode
- Check the QUERY_STATUS info in the result VOTable: OVERFLOW means the answer was truncated (this is the server-side signal, complementing the client-side row limits above)
- On archives with millions of granules (e.g. PSA interface), query metadata in slices (by target, by time range) rather than with one broad `SELECT *`, and add filters on parameters — see the service-specific rules


## 12- TAP upload

The TAP protocol provides a mechanism for uploading a local table to a TAP server, allowing it to be used in ADQL queries. This is particularly useful for joining a local table with a remote dataset, for example to retrieve data associated with a list of targets. It avoids downloading a large remote table when only a subset of its rows is needed. This functionality is part of the TAP standard, but servers may not allow it or restrict the maximum upload size (indicated in the Uploads field of TOPCAT's TAP panel, next to Max Rows).

It is easily done from TOPCAT's TAP panel, using `TAP_UPLOAD.t1` in the FROM clause (where t1 is the table reference in TOPCAT). 
See a worked example in the [TNO spectroscopy tutorial](https://github.com/epn-vespa/tutorials/blob/master/surfaces/TNO_spect/TNO_spectroscopy.md), §4.


```
SELECT *
FROM remote_service.epn_core AS e
JOIN TAP_UPLOAD.targets AS t
ON e.target_name = t.target_name
```

Or see Examples > Upload in the bottom menu.


## ADQL or the VESPA portal?

The [VESPA portal](https://vespa.obspm.fr) builds the query for you from a graphical search form, translating the selected criteria into an EPN-TAP query — no ADQL to type. The tips of this page still apply (units, optional parameters, interval semantics), but the portal takes care of part of the syntax. 

Direct ADQL in TOPCAT, TAPHandle or python, gives finer control: on the returned columns, on the combination of criteria, and on what the query does not return.

## To go further

- **Where to run queries**: [Data_access.md](https://github.com/epn-vespa/tutorials/blob/master/misc/data-access/Data_access.md) — VESPA portal, TOPCAT, SPLAT-VO, CASSIS, Aladin, TAPhandle, python
- **A complete worked example**: [TOPCAT as an EPN-TAP client - Titan profiles](https://github.com/epn-vespa/tutorials/blob/master/misc/Tuto_Topcat_generic/TOPCAT_client_Titan.md) — from query to interactive plots
- **Cross-matching services**: [TNO_spectroscopy](https://github.com/epn-vespa/tutorials/blob/master/surfaces/TNO_spect/TNO_spectroscopy.md) — joins, `alt_target_name` and hash lists in practice
- **Learn ADQL properly**: [A Short Course on ADQL](https://docs.g-vo.org/adql/notes.pdf) (GAVO) — a full course with exercises and solutions, beyond the EPN-TAP specificities
- **Python MOC libraries** [MOC-set](https://github.com/cds-astro/cds-moc-rust/tree/main/crates/set) and [MOCpy](https://cds-astro.github.io/mocpy/)
- **References**: [IVOA ADQL 2.1](https://ivoa.net/documents/ADQL) and the [EPNCore 2.0 specification](https://ivoa.net/documents/EPNTAP/)