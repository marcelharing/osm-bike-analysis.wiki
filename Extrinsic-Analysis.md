# Extrinsic Analysis

The second Jupyter Notebook focuses on performing extrinsic analyses on OpenStreetMap (OSM) data and comparing it with official bicycle network data from the Austrian GIP data. The goal of these evaluations is to compare the two datasets and to evaluate their quality. All evaluations are inspired by previous studies on quality assessment of Volunteered Geographic Information (VGI). Like the first notebook, this notebook classifies OSM and GIP line features into three infrastructure classes.

The notebook is divided into two main sections. P1 - P4 is for data preparation and setting up the environment. E1 - E7 represent several quality analysis sections.

## P1: Import Libraries

P1 imports all needed libraries. It also sets up the environment file paths and checks if the notebook is executed local or on Google Colab. Also variables like certain basemap providers and colors for the folium web map are defined.

## P2: Study area and Parameters

In P2 the study area can be choosen. A function from OSMNX library converts the boundary of the study area into a GeoDataFrame. The area has to be on OSM with a relation geometry. From that area the center is calculated to have a starting point for the folium web maps.

Secondly, the Coordinate Reference System (CRS) is defined. By default automatically a UTM CRS (i.e. projected CRS) suitable for the study area is chosen. But you can also define your own Coordinate Reference System (CRS). Note that the CRS metrics has to be in meters.

Thirdly, you can choose how big the grid for evaluation E7 should be. The bigger the grid, the more fine grained the results are.

## P3: Load and Preprocess OSM Data

In this section the OSM data is loaded and preprocessed.

### Query Data and Classify Data

Data is loaded with Overpass directly from the OSM servers. Overpass has its own query language. So the queries in the notebook are passed built with [Overpass Query Language](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL). OSM data can be retrieved with additional metadata using Overpass. This metadata shows for each feature when it was last edited and how many times it has been edited.

The Overpass queries for the three infrastructure classes are classified in such a way that the classes are the same as the classes from the GIP data. The classes consist of OSM features with the following attributes:

**Cyle Tracks (Radweg bzw. Geh- und Radweg)**
```
highway=cycleway 

OR (highway=path OR highway= footway) AND (bicycle=designated OR bicycle=yes OR bicycle=permissive)

OR (cycleway=track OR cycleway=opposite_track) 
OR (cycleway:right=track OR cycleway:right=opposite_track) 
OR (cycleway:left=track OR cycleway:left=opposite_track) 
OR (cycleway:both=track OR cycleway:both=opposite_track) 
```

**Cycle Lanes (Radfahrstreifen bzw. Mehrzweckstreifen)**
```
(cycleway=lane OR cycleway=opposite_lane) 
OR (cycleway:right=lane OR cycleway:right=opposite_lane)
OR (cycleway:left=lane OR cycleway:left=opposite_lane)
OR (cycleway:both=lane OR cycleway:both=opposite_lane)
```

**Calm Traffic Ways (Verkehrsberuhigter Bereich bzw. Weg)**
```
/* Motorized vehicles with access attribute explicitly limited/prohibited, wheel implicitly allowed (no own access attribute, but default value is assumed as permission) */
( 
(highway=track OR highway=service OR highway=unclassified OR highway=residential)
AND bicycle!=*
AND (motor_vehicle=private OR motor_vehicle=no OR motor_vehicle=customers OR motor_vehicle=agricultural OR motor_vehicle=forestry OR motor_vehicle=destination OR motor_vehicle=delivery)
)
OR
/* Motorized vehicles with access attribute explicitly limited/forbidden, bike with access attribute explicitly allowed */
( 
(highway=track OR highway=service OR highway=unclassified OR highway=residential)
AND ( (motor_vehicle=private OR motor_vehicle=no OR motor_vehicle=customers OR motor_vehicle=agricultural OR motor_vehicle=forestry OR motor_vehicle=destination OR motor_vehicle=delivery) OR (access=private OR access=no OR access=customers OR access=agricultural OR access=forestry OR access=destination OR access=delivery) OR (vehicle=private OR vehicle=no OR vehicle=customers OR vehicle=agricultural OR vehicle=forestry OR vehicle=destination OR vehicle=delivery) )
AND (bicycle=designated OR bicycle=yes OR bicycle=permissive)
)
OR
/* Motorized vehicle implicitly limited/prohibited (no separate access attribute, but dirt tracks/forest tracks are assumed to limit motorized vehicles), bike explicitly allowed with access attribute */
(
highway=track 
AND (bicycle=designated OR bicycle=yes OR bicycle=permissive) AND (motor_vehicle!=* AND access!=* AND vehicle!=*) )
OR
/* Residential street / Meeting zone (Wohnstraße / Begegnungszone) */
(
highway=living_street
)
OR
/* Bicycle road (Fahrradstraße) */
(
bicycle_road=yes
)
OR
/* Pedestrian zone and bike explicitly allowed with access attribute */
(
highway=pedestrian 
AND (bicycle=designated OR bicycle=yes OR bicycle=permissive)
)
```

If you want to analyse your own set of OSM attributes (for example, all one-way streets where bicycles can also travel against the one-way traffic flow), you can define and analyse your own infrastructure class. The query output should be in XML format `[out:xml]` and return also metadata `out meta;` so it should look like this:

```
[out:xml][timeout:200];
area(id:{areaId})->.searchArea;
(
  FEATURES SETS HERE
);
(._;>;);
out meta;
```
> [!NOTE]
> Note that you can only analyse LineStrings (in OSM these are all way geometries).
> [!TIP]
> The Overpass [Turbo Wizard](https://overpass-turbo.eu/) is used as a helpful tool to create the Overpass queries for the three infrastructure classes. You can also use it for your own queries. 
### Load Data

The raw OSM data is saved in three (due to three infrastructure classes) OSM-XML files. From this files, in a first step OSMNX graphs for all infrastructure classes are made. In a next step GeoDataFrames are made for all three infrastructure classes from the OSM-XML files. Altough OSM-Data can also be fetched from OSM servers directly with OSMNX library, GeoDataFrames have to be directly compiled from the raw OSM-XML files because than more complex queries are possible. Also metadata output is not possible with OSMNX.

All data is then saved in three dictionaries, one for each infrastructure class. Each dictionary, contains this keys and values:

* _query_: The query statement to retrieve the data from OSM servers.
* _name_: The name of the infrastructure class.
* _graph_: Routable directed OSMNX graph. This graph is routable and represents the infrastructure in both directions (i.e. edges are bidirectional). It is projected and clipped to the study area (i.e. all nodes except the first one outside the study area of an edge are removed). Note that the bidirectional graphs edge directions are based on regular vehicle traffic (e.g. one way streets for cars are only represented as one edge instead of two). To analyse bicycle traffic, it is important to convert and use an undirected graph.
* _gdf_xml_: A separate GeoDataFrame directly from the XML file.
This GeoDataFrame includes 'version' and 'timestamp' columns, which are part of the Overpass API's meta output. Note that OSMNX does not provide this metadata. However, the XML-derived GeoDataFrame is not routable and contains the original number of OSM features. If there are no features, an empty GDF is created. It is projected and clipped to the study area directly where the study area polygon intersects the features with a buffer tolerance of 1.5m.

Additionally a dictionary for all infrastructure classes together (total amount of features) is created. It is concatenated/composed from the three GeoDataFrames and graphs before. It contains the following keys and values:

* _name_: The name of the infrastructure class.
* _graph_: Routable directed OSMNX graph. This graph is routable and represents the infrastructure in both directions (i.e. edges are bidirectional). It is projected and clipped to the study area (i.e. all nodes except the first one outside the study area of an edge are removed). Note that the bidirectional graphs edge directions are based on regular vehicle traffic (e.g. one way streets for cars are only represented as one edge instead of two). To analyse bicycle traffic, it is important to convert and use an undirected graph.
* _gdf_xml_: A separate GeoDataFrame directly from the XML file. This GeoDataFrame includes 'version' and 'timestamp' columns, which are part of the Overpass API's meta output. Note that OSMNX does not provide this metadata. However, the XML-derived GeoDataFrame is not routable and contains the original number of OSM features. To prevent errors, if there are no features an empty GDF is created. Like the other GDFs, it is projected and clipped to the study area directly where the study area polygon intersects the features with a buffer tolerance of 1.5m.
* _gdf_xml_dt_: Same as gdf_xml but with datetime objects; folium can't handle datetime objects so there is a own GDF

The graph is used for topological evaluations. In this notebook these are the Dangling Nodes Analysis (E2), Components Analysis (E3) and Missing Links Analysis. The graphs are in some ways a little bit different than the GeoDataFrames. The graph is directed (so the edges are bidirectional) and it is not directly clipped at the study area (it is clipped at the next edge outside the study area). Therefore for all other analyses, a GeoPandas GeoDataFrame is used.

### Process Data

In this section, also possible MultiLineStrings and Polygons are converted into LineStrings. To prevent some issues in edge cases, all  geometries other than LineStrings are dropped. MultiPolygons often appear when LineStrings are connected and interpreted as ring, MultilineStrings appear when LineStrings are not directly connected as a line.
In some rare cases there can also be duplicates. This is the case when a LineString is classified in more than one infrastructure class (for example because a street is a calm traffic way and has in addition cycle lanes).
This data procession is only made with the GeoDataFrames, because OSMNX loads all features automatically.

### Infrastructure Length

After all, the actual infrastructure length is calculated. In OSM, bicycle infrastructure can be mapped with its own geometry or with attributes on main roads. In the CycleOSM image underneath, the cycle track in the park has its own geometry, and the cycle track on the road from west to east is attached to the road geometry.

<img src="https://i.imgur.com/kxSkubZ.png" alt="drawing" width="400"/>

If a main street has two cycle lanes or cycle tracks (one per direction), both uses the same geometry. This means that based on the attributes, the actual cycle infrastructure length can be twice as long than the geometry length. For more information see [cycle lanes](https://wiki.openstreetmap.org/wiki/Tag:cycleway%3Dlane) and [cycle tracks](https://wiki.openstreetmap.org/wiki/Tag:cycleway%3Dtrack) on the OSM wiki.

## P4: Load and Preprocess GIP Data

In this section the GIP data is loaded and preprocessed.

### Download Data

The GIP data is directly downloaded from the official source.

### Clip and Reclassification of GIP Data

The GIP data is clipped to your defined area and filtered so that only certain pre-defined values of cycling infrastructure are retained. Classes such as bus lanes or one-way cycle lanes open for bikes are excluded because they are difficult to analyse and cannot be considered as infrastructure primarily for cycling. Also, cases when a feature has different values in the straight ahead and opposite direction are handled. The three infrastructure classes are classified in such a way that the classes are the same as the classes from the OSM data. The classes consist of GIP features with the following attributes:

**Calm Traffic Ways**

* BGZ - Begegnungszone
* FRS - Fahrradstraße
* FUZO - Radfahren in Fußgängerzonen
* FUZO_N - Radfahren in Fußgängerzonen (Nebenfahrbahn)
* VK_BE - Verkehrsberuhigte Bereiche
* WSTR - Radfahren in Wohnstraßen
* WSTR_N - Radfahren in Wohnstraßen (Nebenfahrbahn)
* RVW - Radfahren auf verkehrsarmen Wegen (unbefestigter Weg)

**Cycle tracks**

* GRW_M - Gemischter Geh- und Radweg
* GRW_MO - Gemischter Geh- und Radweg ohne Benützungspflicht
* GRW_T - Getrennter Geh- und Radweg
* GRW_TO - Getrennter Geh- und Radweg ohne Benützungspflicht
* GRW_MV - Gemischter Geh- und Radweg verordnet (nur Visualisierung)
* GRW_MOV - Gemischter Geh- und Radweg ohne Benützungspflicht verordnet (nur Visualisierung)
* RW - Baulicher Radweg
* RWO - Radweg ohne Benützungspflicht
* RFUE - Radfahrerüberfahrt
* SCHUTZWEG_RFUE - Querung Schutzweg und Radfahrüberfahrt
* TRR - Treppe auch für Radfahrer geeignet
* SGT - Singletrail
* MTB - Mountainbikestrecke (Radfahren im Wald)

**Cycle Lanes**

* MZSTR - Mehrzweckstreifen
* RF - Radfahrstreifen

All GIP data is stored in one dictionary. It is reprojected and clipped to the study area with a buffer tolerance of 1.5m and contains these keys and values:

* 'graph': routable undirected OSMNX graph. This graph is routable and represents the infrastructure like the geometrical representation (i.e. edges are not bidirectional). It is created by the selected model stored in 'evaluate_model'.
* 'turnuse': Stores only TurnUse Linestrings. TurnUse LineStrings are in the GIP model special LineStrings that connect the edges (in this case Radvis features) at intersections (nodes). For more information see the Basic Theory page.
* 'radvis': Stores only Radvis LineStrings. Radvis LineStrings are edges which represents the bicycle infrastructure. They are segmented and not directly connected. With TurnUse LineStrings you can connect them.
* 'radvise_turnuse': Stores the TurnUse Edge Model, where Radvis features connected with TurnUse features are stored. 
* 'connected_radvis': Stores the Node Edge Model, where Radvis features are connected with each other without original TurnUse Linestrings to get a classical Node Edge Model.


### Topological Models

The GIP data set of the cycling infrastructure is not available as a Node Edge Model. It must first be modeled as such.
In the notebook it's possible to model either the original model with edge LineStrings and TurnUse LineStrings. Or a classical Node Edge model, where each edge is connected to the node (and not via TurnUse LineStrings).

> [!NOTE]
> Note that the choice of model also affects the length of the cycle network. If you add the TurnUse LineStrings to the network, the length will be overestimated, if you don't add them, the length may be underestimated. So when comparing the length of the network in the following evaluations, be careful because the two different data models from OSM and GIP can't be compared one to one. In the picture underneath there is a comparison of the two models, in grey are the original and new constructed TurnUse LineStrings.

<img src="https://i.imgur.com/AGqxA3j.png" alt="drawing" width="600"/>

> [!TIP]
> The Node Edge model is newly created and doesn't match the original data model, but it better represents the real infrastructure.

### GIP Data to Graph

The GIP graph is also modeled using OSMNX. However, to create an OSMNX graph from a GeoDataFrame
* Nodes with an _id_ (called osmid) and coordinates
* Edges with _u_ (edge start point), _v_ (edge end point), _key_ properties (special network x key for parallel edges)

are required. This is done automatically. The graph is undirected and based on the model previously selected.


## E1: Timestamp of the last Edit (Uptodateness)

Uptodateness shows how up-to-date a feature is. Overpass can return the date a feature was last edited. The GIP data has also a column showing the date of last edit. In this evaluation the timestamp distribution is calculated. It shows how many features were edited at what time.

Note, that in this quality assessment, only the original Linkuse/Radvis data from GIP is assessed, but not the TurnUse Links. This is because Linkuse/Radvis features essentially represent the bicycle infrastructure.

For more infos and other case studies of uptodateness analysis of OSM data see:
* Minghini M., Frassinelli F. (2019). OpenStreetMap history for intrinsic quality assessment: Is OSM up-to-date?. Open geospatial data, softw. stand. 4, 9. https://doi.org/10.1186/s40965-019-0067-x
* Barron C., Neis P. and Zipf A. (2014). A Comprehensive Framework for Intrinsic OpenStreetMap Quality Analysis. Transactions in GIS, 18: 877-895. https://doi.org/10.1111/tgis.12073
* Neis P., Zielstra D., and Zipf A. (2013). "Comparison of Volunteered Geographic Information Data Contributions and Community Development for Selected World Regions" Future Internet 5, no. 2: 282-300. https://doi.org/10.3390/fi5020282
* Sehra S.S., Singh J., Rai H.S. (2017). Assessing OpenStreetMap Data Using Intrinsic Quality Indicators: An Extension to the QGIS Processing Toolbox. Future Internet 9, no. 2: 15. https://doi.org/10.3390/fi9020015

## E2: Dangling Nodes

Dangling nodes are nodes in the network that can only be reached from one edge. They therefore represent dead ends in comparison to intersections. Dangling nodes are not wrong per se, but if the number of dangling nodes in a dataset differs significantly from the other dataset (and they are also approximately the same length), this is an indication of topological errors. So this evaluation is a qualitative one, assessing the fitness for use of the data. 

For further use cases and studies see:
* Neis P., Zielstra D., Zipf A. (2012). The Street Network Evolution of Crowdsourced Maps: OpenStreetMap in Germany 2007–2011. Future Internet. 4(1):1-21. https://doi.org/10.3390/fi4010001
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471.

## E3: Components Analysis

Bicycle networks are often disconnected and fragmented, so they are made up of different components.  Analysing the components, their length and the distribution of a length can give a sense of the bicycle network and the completeness of the data.

For further use cases and studies see:
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471.
* Vierø A. R., Vybornova A., Szell M. (2023). How Good Is Open Bicycle Infrastructure Data? A Countrywide Case Study of Denmark. https://doi.org/10.48550/arXiv.2312.02632.

## E4: Missing Links

Missing Links are potential gaps in the network between two close edges. Either because the bicycle network is designed this way in reality or because there are topological errors in the dataset.<br>
With a low tolerance limit (about 1 meters or less), an error in the data can generally be assumed because two edges are very close to each other but are not connected.

So note that this evaluation only gives an indication of where missing links might be, but they do not necessarily have to be one (because the infrastructure is the same in real life, or because edges cross or are near other edges on different levels, such as bridges or tunnels). In the picture underneath is an example of a topological error. The LineStrings are not connected with each other and have only a very narrow gap (less than 10cm),

<img src="https://i.imgur.com/4X3ldKY.png" alt="drawing" width="500"/>


For more infos and further studies see:
* Neis P., Zielstra D., Zipf A. (2012). The Street Network Evolution of Crowdsourced Maps: OpenStreetMap in Germany 2007–2011. Future Internet. 4(1):1-21. https://doi.org/10.3390/fi4010001
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471.

## E5: Attribute Completeness

The evaluation of semantic attributes on geodata is a simple but effective way of determining the quality of geodata. 
The accuracy of the attributes can be evaluated or just the mere presence of attributes. In this case, the presence of the attributes is evaluated; different attributes can be preselected for both data sets. The more features a particular attribute has, the more complete the data set can be considered to be.

For further studies of attribute completness evaluations see:
* Girres J.F., Touya G. (2010). Quality assessment of the French OpenStreetMap dataset. Trans GIS; 14(4) :435–459. https://doi.org/10.1111/j.1467-9671.2010.01203.x
* Barron C., Neis P. and Zipf A. (2014). A Comprehensive Framework for Intrinsic OpenStreetMap Quality Analysis. Transactions in GIS, 18: 877-895. https://doi.org/10.1111/tgis.12073
* Ludwig I., Voss A., Krause-Traudes M. (2011). A Comparison of the Street Networks of Navteq and OSM in Germany. Advancing Geoinformation Science for a Changing World. Lecture Notes in Geoinformation and Cartography(), vol 1. Springer, Berlin, Heidelberg. https://doi.org/10.1007/978-3-642-19789-5_4

## E6: Length

This section compares the length of the two data sets. This is a quality measure with rather limited informative value because a data set can contain not only errors of omission but also errors of commission (i.e. an over-recording of infrastructure) and because it provides no information about where exactly the length of the data sets differs.

Nevertheless, it is a frequently and simply used quality measure that can provide an indication of the quality of the data set.

The first studies to analyse the quality of OSM data also evaluated the length. Important papers are:
* Hochmair H., Zielstra D., Neis P. (2015). Assessing the completeness of
bicycle trail and lane features in OpenStreetMap for the United States
Transactions in GIS, 19 , pp. 63-81.
* Haklay M. (2010). How Good is Volunteered Geographical Information? A Comparative Study of OpenStreetMap and Ordnance Survey Datasets. Environment and Planning B: Planning and Design, 37(4), 682-703. https://doi.org/10.1068/b35097

However, it should be noted that in these studies the OSM data was compared with a reference dataset and the length was compared on this basis.

## E7: Grid Based Length (Density of Features)

This evaluation compares the length of the two datasets on a grid basis. This quality measure allows a more in-depth and comprehensive examination of the length of the datasets. The study area is divided into grid cells and the length is calculated for each cell box. This allows you to find hot spots with a lot of cycling infrastructure and also hot spots with large differences in cycling infrastructure length between the two datasets. You can also examine the grid cell and look for cells with large differences or examine the overall difference.

The first studies which analyzed the length on grid base are:
* Haklay M. (2010). How Good is Volunteered Geographical Information? A Comparative Study of OpenStreetMap and Ordnance Survey Datasets. Environment and Planning B: Planning and Design, 37(4), 682-703. https://doi.org/10.1068/b35097
* Zielstra D., Zipf A. (2010). A Comparative Study of Proprietary Geodata and Volunteered Geographic Information for Germany. In: M. Painho, M.Y Santos, H. Pundt. AGILE 2010. Proceedings of the 13th international conference on geographic information science, Guimaraes, Portugal. https://agile-gi.eu/images/conferences/2010/documents/shortpapers_pdf/142_doc.pdf 

With regard to bicycle infrastructure, the study from Vierø should be mentioned again:
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471.