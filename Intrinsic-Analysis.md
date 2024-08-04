# Intrinsic Analysis

The first Jupyter Notebook focuses on performing intrinsic analysis on OpenStreetMap (OSM) data. This means that the quality evaluation is based solely on the data and its associated metadata. The goal of these evaluations is to get an overview of the data, make heuristic quality statements, compare different geographic areas and determine the suitability for specific purposes. This approach is in line with previous studies on quality assessment of Volunteered Geographic Information (VGI) data, which are referenced in each section. The notebook classifies OSM line features into three infrastructure classes. In addition, users can define and evaluate any other class they wish. For example, one-way streets where bicycles are allowed to ride against the one-way direction could be scored.

The notebook is divided into four main sections. In the first, the study area is selected (P1), the data is prepared and the data is downloaded using the Overpass API. The second section (E1) gives an overview of the data and calculates some network based metrics. The third section (E2) looks at the history of the OSM features and the final section (E3) looks at how often the features have been edited.

## P1: Data Preparation

OSM Data is loaded with Overpass directly from the OSM servers in this chapter. Overpass has its own query language. So queries in notebook must be passed in [Overpass Query Language](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL).  OSM data can be retrieved with additional metadata using Overpass. This metadata shows for each feature when it was last edited and how many times it has been edited. 

All queries are already defined and nothing needs to be done anymore. But you can also analyse your own set of OSM attributes (for example, all one-way streets where bicycles can also travel against the one-way traffic flow). In order to do so, you have also to define your own infrastructure class. The query output should be in XML format `[out:xml] ` and return also metadata `out meta;` so it should look like this:
```[out:xml][timeout:200];
area(id:{areaId})->.searchArea;
(
  FEATURES SETS HERE
);
(._;>;);
out meta;
```
> [!NOTE]
> Note that if you select attributes that are already in the other queries, there may be duplicates when summed up to total bicycle infrastructure.

> [!TIP]
> The Overpass [Turbo Wizard](https://overpass-turbo.eu/) is used as a helpful tool to create the Overpass queries for the three infrastructure classes. You can also use it for your own queries. 

## E1: First Overview of Study Area and Bicycle Infrastructure

The first chapter gives you an overview of the study area and bicycle infrastructure with basic maps. In addition the orientation of the infrastructure is calculated. It shows in which cardinal directions the bicycle infrastructure as a whole is oriented and gives a sense of where the main infrastructure is aligned. For more background information see:
* Boeing, G. (2019). Urban Spatial Order: Street Network Orientation, Configuration, and Entropy. Applied Network Science, 4 (1), 67. https://doi.org/10.1007/s41109-019-0189-1

In this chapter also a topological indicator is measured, the betwenness centrality.
Betweenness centrality can give a sense of how important each node or edge is in a network. It is a graph theory metric that measures the importance of a node or edge by counting how many shortest paths pass through every node or edge, indicating its role in connecting different parts of the network.

In the context of bicycle networks it helps to gain an overview of important edges where many others converge.  However, due to the often disconnected and fragmented nature of cycle networks, the validity of betweenness centrality may be limited.

For more theoretical background information see:
* Porta, S., Crucitti, P., & Latora, V. (2006). The Network Analysis of Urban Streets: A Primal Approach. Environment and Planning B: Planning and Design, 33(5), 705-725. https://doi.org/10.1068/b32045
* [Betweenness centrality on Wikipedia](https://en.wikipedia.org/wiki/Betweenness_centrality)
* [Betweenness centrality on the documentation of the python library](https://docs.momepy.org/en/stable/generated/momepy.betweenness_centrality.html) and the corresponding  paper: <br> Fleischmann, M. (2019) ‘momepy: Urban Morphology Measuring Toolkit’, Journal of Open Source Software, 4(43), p. 1807. https://doi.org/10.21105/joss.01807

For an example study using betweenness with bicycle networks see:
* Beck, B., Pettit, C., Winters, M., Nelson, T., Vu, H. L., Nice, K., Saberi, M. (2024). Association between network characteristics and bicycle ridership across a large metropolitan region. International Journal of Sustainable Transportation, 18(4), 344–355. https://doi.org/10.1080/15568318.2024.2308266

## E2: History Analysis

This evaluation shows the bicycle infrastructure in a time series with [OSHDB](https://github.com/GIScience/oshdb) and OSHOME API. OSHDB stands for OpenStreetMap History Database and allows you to analyse the history of OpenStreetMap feature objects since 2008 for every possible region and time. OSHDB is written in Java, but is accessible with the [OSHOME Web API](https://docs.ohsome.org/ohsome-api/v1/).


<center>
<img src='https://i.imgur.com/cJ1GLrv.png' alt='drawing' width='400'/><br>
<i>Scheme of OSHDB from Auer et. al (2018)</i>
</center>

<br> <!--  -->

Depending on the growth rates, you can estimate how complete the cycling infrastructure is in your study area. This qualitative indicator helps to get a first impression. It is particularly useful when comparing with other areas, different infrastructure classes and their growth rates. For more information on the relationship between time and OSM completeness, see
* Barron, C., Neis, P. and Zipf, A. (2014). A Comprehensive Framework for Intrinsic OpenStreetMap Quality Analysis. Transactions in GIS, 18: 877-895. https://doi.org/10.1111/tgis.12073
* Neis, P., Zielstra, D., and Zipf, A. (2013). "Comparison of Volunteered Geographic Information Data Contributions and Community Development for Selected World Regions" Future Internet 5, no. 2: 282-300. https://doi.org/10.3390/fi5020282

For more information on the OHSOME platform see:
* Auer, M., Eckle, M., Fendrich, S., Kowatsch, F., Loos, L., Marx, S., Raifer, M., Schott, M., Troilo, R., Zipf, A. (2018). Ohsome – eine Plattform zur Analyse raumzeitlicher Entwicklungen von OpenStreetMap-Daten für intrinsische Qualitätsbewertungen. AGIT ‒ Journal für Angewandte Geoinformatik, 4-2018: 162-167. https://doi.org/10.14627/537647020
* Raifer, M., Troilo, R., Kowatsch, F. et al. OSHDB: a framework for spatio-temporal analysis of OpenStreetMap history data. Open geospatial data, softw. stand. 4, 3 (2019). https://doi.org/10.1186/s40965-019-0061-3

If you want to analyse your own infrastructure, you need to define a query again, but this time in the Overpass Turbo Wizard language (because OSHDB only supports this). It's a different query language to the Overpass language, but much simpler. It is the query for Overpass Turbo [Overpass Turbo Wizard language](https://wiki.openstreetmap.org/wiki/Overpass_turbo/Wizard).

## E3: Linus Law: Version of OSM Features

Overpass can return the version of a feature. The version indicates **how many times a feature has been edited**. Features in OSM are marked as edited if the geometry or attributes have been edited. Linus Law points out that "given enough eyeballs, all errors are shallow". In this context, this means that if more people edit something, there is a **chance of higher correctness**.

The **distribution shows how many features have been edited and how often**. The 10% quantile shows that 10% of the features have at least the given version and 90% have a higher version. The distribution is finally shown in a histogram graphically.

> [!TIP]
> Try to compare the results with other places that are similar in size to better asses the contribution activity in one place. 

For more background information to the relation of OSM version and correctness see:
* Keßler, C., de Groot, R.T.A. (2013). Trust as a Proxy Measure for the Quality
of Volunteered Geographic Information in the Case of OpenStreetMap. In: Vandenbroucke, D., Bucher, B., Crompvoets, J. (eds) Geographic Information Science at the Heart of Europe. Lecture Notes in Geoinformation and Cartography. Springer, Cham. https://doi.org/10.1007/978-3-319-00615-4_2
* Haklay, M. (2010). How Good is Volunteered Geographical Information? A Comparative Study of OpenStreetMap and Ordnance Survey Datasets. Environment and Planning B: Planning and Design 37 (4), 682–703. https://doi.org/10.1068/b35097.