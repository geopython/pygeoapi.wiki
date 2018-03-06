# pygeoapi Design

## Introduction
## Scope
 * Envisage this library as a generic umbrella for WFS3 and STAC python objects
 * Address validation of entities against the specs
 * It is a core library without a specific backend model
 * Serialize and deserialize entities
## Related Work/Linkages
 * [pystac](https://github.com/raster-foundry/pystac)
## Requirements
	- python 3
	- python 2?
## Design
### Configuration
### Pluggable Backends
* Django ORM
* SQLAlchemy
* Elasticsearch
* OGR
### Pluggable HTTP APIs
* Flask and its derivatives
  * Vanilla
  * [Sanic](https://github.com/channelcat/sanic)
  * [Connexion](https://github.com/zalando/connexion)
* [Django Rest Framework](https://github.com/encode/django-rest-framework)
* [Api Star](https://github.com/encode/apistar)
* [Falcon](https://github.com/falconry/falcon)