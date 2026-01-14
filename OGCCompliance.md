# Overview

<img src="https://portal.ogc.org/public_ogc/compliance/OGC_Certified_Badge.png" width="200">

This page provides information on pygeoapi's CITE demo, setup and testing instructions
against the OGC Compliance Interoperability & Testing Evaluation (CITE) engine.

# OGC Compliance product certification

- 0.22.0 (2026-01-04): https://portal.ogc.org/public_ogc/compliance/product.php?pid=1872

# OGC CITE resources

- [Compliance Team Engine](http://cite.opengeospatial.org/teamengine)
- [Beta Team Engine](http://cite.opengeospatial.org/te2)
- [Wiki](https://github.com/opengeospatial/cite/wiki)
- [GitHub repositories of OGC API ETSs](https://github.com/opengeospatial?q=ets-ogcapi)

# pygeoapi public CITE demo

The pygeoapi CITE instance is always made available at:

https://demo.pygeoapi.io/cite

The CITE instance runs with a specific setup in order to be tested against CITE, which can be found in https://github.com/geopython/demo.pygeoapi.io/tree/master/services/pygeoapi_cite

## Running against CITE public services

### OGC API - Features

- go to https://cite.opengeospatial.org/teamengine/
- Click "Start Testing"
- You will be asked to login.  If you do not have a CITE username/password, you must register to continue                           
- Click "Create a new session"      
- Set the following:
  - Organization: OGC
  - Standard: Choose "OGC API - Features - 1.0 [ x.y ]"
- Click "Start a new test session"
- Under the "Implementation under test" section, in "Location of the landing page", enter the URL of your pygeoapi landing page (e.g. https://example.org)
- Keep all other options unchanged
- Click "Start"

### OGC API - Tiles

- go to https://cite.opengeospatial.org/teamengine/
- Click "Start Testing"
- You will be asked to login.  If you do not have a CITE username/password, you must register to continue                           
- Click "Create a new session"      
- Set the following:
  - Organization: OGC
  - Standard: Choose "OGC API - Processes - 1.0 [ x.y ]"
- Click "Start a new test session"
- Under the "Implementation under test" section
  - in "Tile Matrix Set Definition URI", enter `http://www.opengis.net/def/tilematrixset/OGC/1.0/WebMercatorQuad`
  - in "URL template", enter `https://example.org/collections/lakes/tiles/WebMercatorQuad/{tileMatrix}/{tileRow}/{tileCol}?f=mvt`
  - in "A valid tileMatrix numerical identifier", enter `0`
  - in "The minimum tile row number (minTileRow) for the tile matrix", enter `0`
  - in "The maximum tile row number (maxTileRow) for the tile matrix", enter `0`
  - in "The minimum tile column number (minTileCol) for the tile matrix", enter `0`
  - in "The maximum tile column number (maxTileCol) for the tile matrix", enter `0`
  - in "Location of the Landing Page", enter the URL of your pygeoapi landing page (e.g. https://example.org)
- Keep all other options unchanged 
- Click "Start"

### OGC API - Environmental Data Retrieval

- go to https://cite.opengeospatial.org/teamengine/
- Click "Start Testing"
- You will be asked to login.  If you do not have a CITE username/password, you must register to continue                           
- Click "Create a new session"      
- Set the following:
  - Organization: OGC
  - Standard: Choose "OGC API - Environmental Data Retrieval - 1.0 [ x.y ]"
- Click "Start a new test session"
- Under the "Implementation under test" section
  - in "Location of the landing page", enter the URL of your pygeoapi landing page (e.g. https://example.org)
  - in "Location of OpenAPI definition document", enter the URL of your pygeoapi OpenAPI endpoint (e.g. https://example.org/openapi)
- Keep all other options unchanged
- Click "Start"

### OGC API - Processes

- go to https://cite.opengeospatial.org/teamengine/
- Click "Start Testing"
- You will be asked to login.  If you do not have a CITE username/password, you must register to continue                           
- Click "Create a new session"      
- Set the following:
  - Organization: OGC
  - Standard: Choose "OGC API - Processes - 1.0 [ x.y ]"
- Click "Start a new test session"
- Under the "Implementation under test" section
  - in "Location of the landing page", enter the URL of your pygeoapi landing page (e.g. https://example.org)
  - in "Identifier of echo process", enter the `hello-world` process
- Keep all other options unchanged
- Click "Start"

At this point the OGC CITE tests will execute and results for the session will be returned.

## How to run your own CITE tests
- follow the instructions in https://github.com/geopython/pygeoapi/blob/master/tests/cite/README.md

At this point the OGC CITE tests will execute and results for the session will be returned.

### Running against locally deployed CITE

- Each [OGC API ETS GitHub repository](https://github.com/opengeospatial?q=ets-ogcapi) has a Docker based setup that can be deployed locally
- run your local CITE instance (http://localhost:8081/teamengine/) against your pygeoapi instance using the same steps as above