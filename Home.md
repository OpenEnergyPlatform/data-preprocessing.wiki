# OEP Data Review

## Process and Workflow

### Contributor

#### open an GitHub issue
* Use the OEP-repository [data-preprocessing](https://github.com/OpenEnergyPlatform/data-preprocessing/issues)
* Use the issue template (ToDo: Create template)

   issue name: _review/[data-set-name]_  
   issue tag: _review_  
   issue text: (ToDo: Create template)  

#### data upload
* (to be continued)

1. Write data to the database schema **model_draft** using the OEP-API (template [here](https://github.com/OpenEnergyPlatform/examples/tree/master/api))
1. Make sure the table name follows the **OEP Naming Conventions**
1. Write the metadata string (examples and templates [here](https://github.com/OpenEnergyPlatform/examples/tree/master/metadata))
1. Create an issue in this repository with tag **review**
1. Get in contact with [OEP reviewers](https://github.com/orgs/OpenEnergyPlatform/teams/reviewer) and find responsible person
1. If necessary, revise the data and metadata
1. Get familiar with the OEP community and become a OEP data reviewer!

## Naming Conventions

### Dos & Don'ts
* only use lower case
* use the singular instead of the plural.
* use underscores
* use ASCII characters only
* no points, no commas
* no spaces
* avoid dates
* table and column names are limited to 50 characters

### Table Name
* name starts with the copyright owner, source, project or model name (e.g. zensus, ego, oemof)
* main value (e.g. population)
* if separated by [attribute] (e.g. by_gender)
* with resolution [tupel] (e.g. per_mun)

Example: _zensus_population_by_gender_per_mun_
Remember to add new energy-related abbreviations to the [Glossary](https://wiki.openmod-initiative.org/wiki/Category:Glossary)

## Collection of Criteria

### General
* Data, metadata and additional material (e.g., documentation, article) has been provided
* User rights are set

### Metadata
* Include metadata string to repo
* Metadata file has header
  * Metadata licensed with Public Domain (CC0)
  * Authors included
* Metadata follows [additional information](https://github.com/openego/data_processing/blob/master/documentation/metadata_on_table_example.sql#L15-L18)
* All columns are described in _resources/fields_ 
* All languages are listed
* Open Data
  * Suitable [open license](http://licenses.opendefinition.org/)
  * All sources included (all attributions correct)
  * All links to sources included
* Add appropriate [OEP tags](http://openenergy-platform.org/dataedit/tags)

### Data
* Primary Key is set
* Fields that can be empty are specified as Nullable=True

### Geographic Data

* (PostGIS)-Geometry is in column named _geom_ (vector) or _rast_ (raster)
* Data type is geometry (or raster)
  * One of the [Geometric Types](https://www.postgresql.org/docs/current/static/datatype-geometric.html) is defined
* The CRS (SRID) defined is defined as [EPSG](http://spatialreference.org/ref/epsg/)
  * Original data stays with the original CRS
  * Prefered CRS of the oedb are
  1. WGS84 - EPSG: [4326](http://spatialreference.org/ref/epsg/4326/)
  1. ETRS89 / ETRS-LAEA - EPSG: [3035](http://spatialreference.org/ref/epsg/3035/)
  * Spacial Index (GIST) on column _geom_
  * All geometries are valid (ST_IsValid)

To get a basic understanding of CRS, see e.g. [QGIS docs](https://docs.qgis.org/latest/en/docs/gentle_gis_introduction/coordinate_reference_systems.html).

## Data quality

The database set-up of the OEP is designed to support users in achieving good data quality:

* Plausibility and integration tests are applied to identify mistakes in the data.
* When the number of users and reviewers becomes large enough, user evaluations and ratings on data quality will be implemented. 

Further information and guidelines regarding data management and data publication can be found here: [Open Knowledge Foundation](https://okfn.org/opendata/how-to-open-data/), [Open Data Foundation](http://www.odaf.org/?lvl1=resources&lvl2=papers) and [Software Carpentry](https://software-carpentry.org/) (e.g. [here](https://github.com/swcarpentry/good-enough-practices-in-scientific-computing/blob/gh-pages/good-enough-practices-for-scientific-computing.pdf)).

## Badge system

Refer to
https://cos.io/our-services/open-science-badges/

The quality of data is indicated by a badge, e.g.
* Bronze
* Silver
* Gold
* Platin

A certain badge implies that defined criteria are fulfilled, including subordinate ones (e.g. datasets holding a gold badge also fulfill criteria of bronze and silver).

### Badge criteria

1. **Bronze** (must-have)
* Primary key
* Follows naming conventions
* Meta data exist
* ...
2. Silver (should-have)
* Meta data exhaustive
* Spatial index defined
* ...
3. Gold (good-to-have)
* Plausibility and integrity -> a testing script is provided for verification
* ...
4. Platin (best-practice)
* Approved/rated positively by XX users
* ...