Data Sources and Data Collection Plan

1. Introduction

This document explains which geographical data will be needed for the project and where the data may be obtained.

The study area is Çankaya, Ankara. The main purpose is to examine the distribution of urban green spaces and their accessibility from residential areas.

2. Data Sources

The following sources are planned for the project:

2.1. OpenStreetMap (OSM)

OpenStreetMap will be the main source of geographical data.

The following features will be investigated:

* Parks and gardens
* Urban green spaces
* Roads and streets
* Buildings and residential areas

The data will be checked before being used in the GIS analysis.

Website: https://www.openstreetmap.org/

2.2. Ankara Metropolitan Municipality

The official Ankara GIS platform and open geographical data catalogue will be examined.

These sources may provide additional information about the study area and public places.

Website: https://cbsbaskent.ankara.bel.tr/acik-veri

2.3. Çankaya Municipality

The Çankaya Municipality City Guide will also be examined to check information about parks and other important places.

Website: https://kentrehberi.cankaya.bel.tr/

3. Required Geographical Data

The project will need the following geographical layers:

Data layer	Purpose
Çankaya district boundary	Define the study area
Parks and green spaces	Identify urban green areas
Roads and streets	Support accessibility analysis
Buildings and residential areas	Represent the locations of residents

The availability and quality of each dataset will be checked before the analysis.

4. Data Collection Process

The planned data collection process includes the following steps:

1. Define the study area using the Çankaya district boundary.
2. Search for suitable geographical datasets from OpenStreetMap and official sources.
3. Obtain the available data in suitable GIS formats.
4. Check the coordinate reference systems of the datasets.
5. Check the geometry and attribute information.
6. Identify missing or incorrect features.
7. Organise the original datasets in the project folder.

5. Data Organisation

The collected data will be organised into two main folders:

data/raw/

This folder will contain the original datasets before any changes are made.

data/processed/

This folder will contain the datasets after cleaning, checking and preparation for GIS analysis.

The original data will be kept unchanged.

6. Data Quality

Before using the datasets, the following points will be checked:

* Whether the data covers the study area.
* Whether the geometries are valid.
* Whether the coordinate systems are suitable.
* Whether important attributes are missing.
* Whether the data is up to date.

These checks will help reduce errors in the later analysis.

7. Legal and Data Use Considerations

OpenStreetMap data is available under the Open Database License (ODbL).

The project will include proper attribution to OpenStreetMap and its contributors.

Other datasets will only be used after checking their licences and usage conditions.

Source information, data dates and licence details will be recorded.

8. Expected Result

At the end of the data collection stage, the project is expected to have an organised set of geographical datasets for Çankaya.

These datasets will be used in QGIS and PostgreSQL/PostGIS for further spatial analysis and accessibility evaluation.

9. References

* OpenStreetMap: https://www.openstreetmap.org/
* OpenStreetMap Copyright and Licence: https://www.openstreetmap.org/copyright
* CBS Başkent Open Data: https://cbsbaskent.ankara.bel.tr/acik-veri
* Çankaya Municipality City Guide: https://kentrehberi.cankaya.bel.tr/
