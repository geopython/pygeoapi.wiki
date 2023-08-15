# Overview

This page provides information on pygeoapi's CITE demo, setup and testing instructions
against the OGC Compliance Interoperability & Testing Evaluation (CITE) engine.

# OGC CITE wiki

https://github.com/opengeospatial/cite/wiki

# pygeoapi public CITE demo

https://demo.pygeoapi.io

- demo runs with specific test data on an Elasticsearch instance against master and built-in processes

## OGC API - Features

### Test data
- ogcapi-features: https://github.com/geopython/pygeoapi/tree/master/tests/cite/ogcapi-features

## OGC API - Processes

### Test process
- https://github.com/geopython/pygeoapi/blob/master/pygeoapi/process/echo.py

## How to run your own CITE tests
- follow the instructions in https://github.com/geopython/pygeoapi/blob/master/tests/cite/ogcapi-features/README.md

## Running against CITE public services

- go to https://cite.opengeospatial.org/teamengine/
- Click "Start Testing"
- You will be asked to login.  If you do not have a CITE username/password, you must register to continue                           
- Click "Create a new session"      
- Set the following:
  - Organization: OGC
  - Standard: OGC API - Features 1.0
- Click "Start a New Test Session"
- Enter the URL of your pygeoapi demo landing page
  - https://example.org/

At this point the OGC CITE tests will execute and results for the session will be returned.

### Running against locally deployed CITE

- follow the instructions at https://github.com/opengeospatial/ets-ogcapi-features10/blob/master/src/site/asciidoc/how-to-run-the-tests.adoc#3-docker
- run your local CITE instance (http://localhost:8081/teamengine/) against your pygeoapi instance using the same steps as above