# Theory Basics
## Quality Analysis at Geodata and VGI

Volunteered Geographic Information (VGI) and OpenStreetMap (OSM) data is becoming more and more popular. Therefore the quality of VGI and OSM data is a topic that has become a discipline in its own right within geography. VGI data are collected and shared by non-professionals and therefore quality issues arise, although studies have shown that OSM data are quite good and demonstrate the potential of OSM as a data source. In addition to the classical quality characteristics defined by ISO standards, new characteristics such as trustworthiness, credibility or data history have been considered. These characteristics are specific to VGI and address the community or individual users. 

Another trend is the increasing use of bicycles as a sustainable means of transport. Appropriate apps and applications are used for this, but they also require corresponding geodata. OSM data is generally used in this case then. More studies have been conducted recently, but there are still relatively few studies that have focused on the topic of data quality and bicycle networks. 

A study and corresponding evaluation tool for bicycle networks worth mentioning is that of [Vierø A. R., Vybornova A., Szell M. (2023)](https://doi.org/10.1177/239980832311844719). Inspired by this work, the present work is also based on it, extends the quality analysis by further quality features, carries out a data fusion and focuses on the Open Government Data available in Austria.

## Technical Overview
The notebooks makes use of many different libraries. The most important are the [GeoPandas](https://geopandas.org) and [OSMNX](https://osmnx.readthedocs.io/en/stable/) libraries. GeoPandas stores data in tables, each row one feature object. For the data representation are different types of geometry available. In the notebooks, all feature objects are stored as LineStrings. This is a sequence of points that form a line, represented by a list of coordinates. MultiLineStrings are a special form of LineStrings and consists of a collection of LineStrings.

The second library, OSMNX, can be used to generate graphs. Graphs are a mathematical model and are structured as a node-edge model. Roads and paths represent the edges, intersections the nodes. This model can be used to perform many topological analyses.
The datasets to be analysed also use a (different) data model. This will be explained in the following chapters.

The notebook also uses two web APIs. The most important is [Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API), a web API that allows users to retrieve and filter specific OSM object features and download them directly from the OSM servers. Using Overpass and defining queries requires some background information about OSM attributes and the Web API. If you don't want to spend time on this, you don't have to, as three cycling infrastructure classes are predefined already. But if you do, you can edit the type of infrastructure you want to analyse to suit your needs.

## OSM Data Model

The [OSM data model](https://wiki.openstreetmap.org/wiki/Elements) consists of three primary elements: nodes, ways, and relations. Nodes represent points, with a unique identifier, latitude, and longitude. Ways are ordered lists of nodes that represent lines or polygons.
The data is made of feature objects (just called feature in this documentation), representing one geometry with random attributes. The attributes describes the feature and what it is representing in real world. All attributes can be choosen arbitrarly. 

## GIP Data Model

The GIP data model is more complex than the OSM data model. It consists of several file types, but for notebooks the GIS dataset in GeoPackage format is used. It contains, among other things, a layer with turn use relations (link relations to all edges at nodes, i.e. junctions) and a layer with individual lanes (called LinearUse). Another layer contains only cycling infrastructure and is derived from the LinearUse layer (called Radvis).

The Radvis LineStrings are edges representing the cycling infrastructure. They are segmented and not directly connected and therefore not routable. The TurnUse LineStrings connect the Radvis LineStrings at intersections. However, if you use them to connect the Radvis LineStrings, you don't get a classic Node Edge Model, because the TurnUse Lines connect at intersections with all multiple possibilities, resulting in no intersecting node point. Therefore, you can create your own Node Edge Model in this notebook.

<img src="https://i.imgur.com/BsPna5b.png" alt="drawing" width="600"/>

The image above shows the data model based on the GIS dataset. As you can see, the red (Radvis layer) and blue (TurnUse layer) layers alone are not routable and form no classical Node Edge Model. The green lines form a classical Node Edge Model.

See also:
* GIP on [German Wikipedia](https://de.wikipedia.org/wiki/Graphenintegrations-Plattform_GIP)
* GIP [Benutzerhandbuch](https://www.gip.gv.at/en/index.html)