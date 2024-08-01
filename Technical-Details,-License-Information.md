# OpenStreetMap Bicycle Quality Analysis

## Overview Data Usage at different Sections

All data is stored in dictionaries. This is a technical overview of which data is used in which section. If you are only using the notebook, this information is not important.

### Intrinsic Analysis

#### E1: First Overview of Study Area and Bicycle Infrastructure
* dict_cycle_tracks['gdf_xml']
* dict_cycle_lanes['gdf_xml']
* dict_calm_traffic_ways['gdf_xml']
* dict_own['gdf_xml']

* dict_total['graph']
* gs_edges dict_total['graph'] 

#### E2: History Analysis:
* gjson_area (study area in geojson) 
* oshome api

#### E3: Linus Law:
* dict_cycle_tracks['gdf_xml']
* dict_cycle_lanes['gdf_xml']
* dict_calm_traffic_ways['gdf_xml']
* dict_own['gdf_xml']

### Extrinsic Analysis

#### P3: Overview OSM:

* dict_osm_total['edges'], dict_osm_calm_traffic_ways['edges'], dict_osm_cycle_lanes['edges'], dict_osm_cycle_tracks['edges']

#### P4: Compare and Choose Model:

* dict_gip['radvis_turnuse']
* dict_gip['connected_radvise']

#### P4: Overview GIP:

* dict_gip['evaluate_model']

#### E1: Timestamp of last Edit (Uptodateness):

* OSM: dict_osm_total['gdf_xml_dt']
* GIP: dict_gip['radvis']

#### E2: Dangling Nodes:

* OSM: dict_osm_total['edges'] and dict_osm_total['nodes'] from dict_osm_total['graph'] (simplified, undirected)
* GIP: dict_gip['edges'] and dict_gip['nodes'] from dict_gip['graph'] (undirected)

#### E3: Component Analysis

* OSM: dict_osm_total['graph'] (undirected, simplification would dissolve original edges which are important for length)
* GIP: dict_gip['graph'] (undirected)

#### E4: Missing Links:  

* OSM: dict_osm_total['graph'] (undirected), edges from dict_total['graph']
* GIP: dict_gip['graph'] , edges from dict_gip['graph']

#### E5: Attribute Completness:

* OSM: dict_osm_total['gdf_xml']
* GIP: dict_gip['radvis']

#### E6: Length:

* OSM: dict_osm_total['gdf_xml'], dict_osm_calm_traffic_ways['gdf_xml'], dict_osm_cycle_lanes['gdf_xml'], dict_osm_cycle_tracks['gdf_xml']
* GIP: dict_gip['evaluate_model']

#### E7: Grid Based Length:

* OSM: dict_osm_total['gdf_xml']
* GIP: dict_gip['evaluate_model']

### Conflation

#### P5: Feature Matching:

* OSM: dict_osm_total['gdf_xml']
* GIP: dict_gip['connected_radvis']

#### E1: Feature Matching Results:

* OSM: osm_matched_segments, osm_unmatched_segments
* GIP: gip_matched_segments, gip_unmatched_segments

#### E1: Conflation:

* OSM: osm_matched_edges, osm_unmatched_edges
* GIP: gip_matched_edges, gip_unmatched_edges

## Licence Information
### Data Usage
* [OpenStreetMap Contributers, ODBL](https://www.openstreetmap.org/copyright)
* [Intermodales Verkehrsreferenzsystem Österreich (GIP.at) Österreich, CC-BY 4.0](https://www.data.gv.at/katalog/dataset/3fefc838-791d-4dde-975b-a4131a54e7c5#resources)

### Basemaps
* The basemaps on the images are based on© [Thunderforest](https://www.thunderforest.com/) and © [Basemap.at](https://www.basemap.at/).

### Software
* This software and documentation is available under AGPL 3.0 license.
* Contains software from [Vierø A. R., Vybornova A., Szell M.: BIKEDNA](https://github.com/anerv/BikeDNA/tree/main); AGPL 3.0; 