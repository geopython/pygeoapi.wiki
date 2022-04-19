# Overview
This is the pygeoapi code providence review, covering issues raised for each module in the project during the OSGeo Incubation process. The goal here is to check the file headers (fill them in if needed) and confirm that the information is correct. The associated ticket is https://github.com/geopython/pygeoapi/issues/790

# Code review

Code review is done as an automated process:

```bash
# find all code files
find . -type f -name "*.py"
# find all code files that do not have copyright assigned
find . -name "*.py" | xargs egrep -L -i -H '(.+)Copyright \(c\) 20.. (.+)'
# find all code files with code snippets which are lifted from elsewhere
find . -type f -name "*.py" | xargs egrep "\#.*http"
```

|**Key**           | Definition |
|--------------------|------------|
| :grey_question:    | not checked yet |
| :question:         |check in progress |
| :question: :heavy_exclamation_mark: | check is stuck, header or license requires developer attention |
| :white_check_mark: :heavy_check_mark: | checked, all clear |
| :white_check_mark: :heavy_exclamation_mark: | checked, warning (missing information) |
| :white_check_mark: :bangbang: | checked, fix me! requires developer attention |

A typical pygeoapi code header can be found in https://github.com/geopython/pygeoapi/blob/master/setup.py#L1-L28

# Documentation review

Documentation is expected to be under a license such as Creative Commons by Attribution:

- Docs are in https://github.com/geopython/pygeoapi/tree/master/docs
- under licensed under a Creative Commons Attribution 4.0 International (CC BY 4.0) License: https://github.com/geopython/pygeoapi/blob/master/docs/source/conf.py#L100

# Data

This is the data we distribute, we want to ensure we have obtained
permission.  The priority is the data bundled with our application.

# Copyright Holders

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

TODO