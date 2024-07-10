In addition to pygeoapi's [security](https://docs.pygeoapi.io/en/latest/security.html) documentation, brainstorming thoughts at the [July 2024 Open Standards Code Sprint](https://github.com/opengeospatial/developer-events/wiki/July-2024-Open-Standards-Code-Sprint) (@ricardogsilva / @tomkralidis).

## Vector data attribute level

- hide or show properties / columns
  - middleware resolver to update pygeoapi configuration in memory to set visible columns (`provider.properties`) based on authz
  - initialize pygeoapi with in-memory (Python `dict`) configuration