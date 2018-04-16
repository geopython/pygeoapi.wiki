# Title

PyGeoAPI - Python API Towards a WFS3.0 (and SpatialTemporal Asset Catalog)
 

# Abstract

OGC (Open Geospatial Consortium) has been the incubator platform for multiple web services standards like Web Map Service (WMS), Web Feature Service (WFS), Sensor Observation Service (SOS) and standards like Geographic Markup Language (GML),  those standards have taken considerable time for development, revision and approval, raising criticism by the geospatial community.  

Currently WFS3.0[1] is being being developed using a more agile approach based on REST services [2] and openAPI 3.0 specification [3].  The standards is first structured as  API/ REST endpoints using openAPI notifications, later developers can used the openAPI structure to create servers and or clients for WFS3.0. PyGeoAPI [4] is one of the current pre-WFS3.0 implementations, where all the REST is programmed using the Flask web framework and fully integrated swagger/openAPI structure. Its structure allows for deployment of dataset from multiple sources into a WFS3.0   

PyGeoAPI follows a clear separation structure with a view, provider/plugin and entrance module. The view approach allows easy integration with other frameworks like Django. The provider module assures connectivity between PyGeoAPI and data sources like CSV, Sqlite  and ElasticSearch, its modularity and simplicity is key for new developments  


# Authors affiliation

Jorge Samuel Mendes de Jesus (Geocat B.V. jorge.dejesus@geocat.net)
Tom Kralidis ()
Matthew Perry (MapBox)
Angelos Tzotsos ()
Norman Barker