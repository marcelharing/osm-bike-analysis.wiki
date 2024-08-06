# Feature Matching and Conflation

The third and last Notebook is about feature matching. Feature matching and data conflation is the process of finding matching features and merging two different datasets. This can be done based on criteria such as the geometry, distribution, topology, or attributes of the features. The purpose of data intersection can be to increase and harmonize data coverage, detect errors, or update geodata.

In this Notebook, features from both datasets are matched. On the one hand, the matching results can be used to make statements about the quality of the data, and on the other hand, both datasets can be conflated. The user can flexibly decide for himself/herself how this conflation is carried out in order to ultimately generate a new, qualitatively better and more complete dataset.

## P1 - P4: Data Preparation

Data preparation is the same like in second Notebook Extrinsic Analysis. The only difference is that for GIP data only one data model is available, the Node Edge Model. It demonstrates the most optimal results.

## P5: Feature Matching
The feature matching process checks which bicycle infrastructure is present in both datasets. 
This allows statements to be made about the completeness of the datasets and provides a subset of features that have been confirmed by the other dataset. It should be noted that the feature matching process only evaluates the geometry, not the thematic accuracy or completeness of the attributes of the features in the datasets.

The feature matching of disparate datasets represents a distinct area of research in its own right. The matching algorithm in this notebook was taken from:
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471

And the authors of the matching algorithm were inspired by:
* Will, J. (2014). Development of an automated matching algorithm to assess the quality of the OpenStreetMap road network : a case study in Göteborg, Sweden. Student thesis series Ines. https://lup.lub.lu.se/luur/download?fileOId=4466312&func=downloadFile&recordOId=4464336
* Koukoletsos T. , Haklay M.,  Ellu C. (2011). An automated method to assess Data Completeness and Positional Accuracy of OpenStreetMap. GeoComputation 2011. https://www.geog.leeds.ac.uk/groups/geocomp/2011/papers/koukoletsos.pdf

In fact, the matching algorithm works as follows. It starts by dividing the features into segments of the desired segment length. Potentially matching segments are then identified using a buffer. If the above matching criteria are met, a corresponding counterpart is selected from the potentially matching segments in the opposite dataset. Finally, the segments are reassembled back into features. 

### Define Matching Parameters
The feature matching process is based on four parameters that you can define. These parameters influence the results of the matching process.

* Segment length: Before matching, all features are divided into segments. These segments are compared and for each segment the best matching segment in the other dataset is found. The smaller the segments, the longer the matching process.
* Buffer distance: Maximum distance that corresponding matches can be from each other.
* Maximum Hausdorff distance: The Hausdorff distance is a geometric measurement that measures the maximum deviation between two  mathematical subsets. In this case the subsets are LineString features. In contrast to a simple euclidean distance, with Hausdorff distance it's possible to take also the shape of features into account when measuring the distance to each other. The higher the threshold, the more segments are matched. For more background information, see the related [Wikipedia article](https://en.wikipedia.org/wiki/Hausdorff_distance).
* Angular Threshold: The maximum angle between two potential segments. Segments above this threshold are excluded from the matching process. The higher the threshold, the longer the process takes.

> [!NOTE]
> The default settings take into account the potential width of multi-lane roads (to match also segments modeled in different ways), bicycle networks with more fragmented parts (hence a rather low segment length) and segments, especially GIP segments, which have a wide orientation at intersections compared to the actual road (hence a rather high angular threshold).

> [!TIP]
> It is important to approach feature matching as an iterative process, as the matching process is not perfect when comparing two different datasets.
So try using the default settings first, check the results, and then revise the settings if necessary.

## E1: Feature Matching Results
The matching results allow statements to be made about the completeness of the datasets. The following diagrams illustrate the proportion of matching segments, indicating the percentage of total segments that were matched.
However, since it must be assumed that both datasets contain errors and do not fully reflect reality, the best statements can be made in combination with each other.

If the first dataset shows a high degree of agreement with the second, but the second does not agree with the first, this may be due to either a lack of infrastructure in dataset one or an excess of infrastructure in dataset two. Either would be an error in completeness (i.e. errors of omission and commission). On the other hand, too many features (errors of commission) are perhaps better to proof and less common like errors of omission.

If the match between the two datasets is low, then both datasets can be considered as bad quality. However, a lower level of agreement in both datasets also increases the potential for conflation in the next chapter, as different features are then combined into one dataset.

The following table is from [Koukoletsos et al.](https://www.geog.leeds.ac.uk/groups/geocomp/2011/papers/koukoletsos.pdf) which can also help interpreting the results:

| Percentage OSM Matching | Percentage GIP Matching | Percentage Matching mixed | Meaning                            |
|-------------------------|-------------------------|---------------------------|------------------------------------|
| High                    | High                    | High                      | Datasets agree with each other     |
| High                    | Low                     | Low                       | GIP dataset denser                 |
| Low                     | High                    | Low                       | OSM dataset denser                 |
| Low                     | Low                     | Low                       | Datasets contain different data    |

## E2: Conflation

In this last section a new dataset is created based on conflation. Conflating the two different datasets from OSM and GIP offers the advantage of creating a qualitatively better and more complete dataset.

The conflation works in such a way that all infrastructure that occur in both datasets, as confirmed by feature matching, are  conflated into the new dataset in advance without further checks or processes, because this segments have been proved by the two datasets. <br>However "doubtful" segments, i.e. segments representing infrastructure that only occur in one dataset, are less trustworthy. In the following chapter you can decide what to do with this doubtful segments from both GIP and OSM dateset.

You now have the following options as to what to do with these “dubious” features:
* Firstly, you can decide what the base data model should be. If you choose the GIP model, the GIP features which are already matched are taken. And vice versa for the OSM option. 
* You can then decide whether the "doubtful" segments should be manually checked at all. If you don't want to check the "doubtful" segments manually, all "doubtful" segments are considered to be conflated. If you want, you can check and validate each segment. 
* The next option allows you to specify whether the "doubtful" segments should be automatically checked and partially proofed based on their attributes. If so, the "doubtful" segments will be automatically checked and divided into a subset that has passed the automatic attribute check and a subset that hasn't. The passed subset is conflated for sure. The failed subset will only pass if you have chosen to check them manually and they pass the manual check.
* The final fields allow you to select the specific attributes for which the segments should be automatically checked and conflated. The minimum date, the minimum version and the minimum number of attributes can be specified here. If an attribute meets all the minimum requirements, it is likely to be trustworthy and will be conflated automatically without manual checking. The idea behind this is that the more attributes a segment has, the more up-to-date a segment is, and the higher the version of a segment, the higher the data quality of that segment tends to be. These high quality segments don't need to be checked manually and can be used immediately.

The decision tree can give you a better overview of the process.

<img src="https://i.imgur.com/alJ3HgC.png" alt="decisiontree" width="600"/>


So in a more practical context that means:
* If you know the study area very well, the most accurate option is to check all segments manually (without automatic attribute checks) and decide if you want to conflate them and transfer them to the new dataset, but this is also the most time consuming one.
* The simplest option is to conflate every segment without any automatic attribute check or manual check. However, there is also the risk of having errors of commission, meaning that segments are transferred that may not exist.
* The most pragmatic option is to check the "doubtful" segments manually, but automatically conflate and transfer a subset of segments. With this option you reduce the amount of segments to check and conflate segments with a minimum of quality (based on their attributes) automatically and unchecked. 

> [!TIP]
> If you really want to have a new dataset which is significantly better than the two input datasets, you have to check every "doubtful" segments carefully.

> [!NOTE]
> Due to limitations in Google Colab, it is not possible to perform the manual check there. As a solution, you can install the notebook on your desktop computer with Visual Studio Code as editor, or you can manually check all "doubtful" segments in a desktop GIS like QGIS.

## Results
This [HTML page](https://marcelharing.github.io/osm-bike-analysis/final_osm_checked.html) shows a sample result for the city of Innsbruck. OSM was chosen as the base model. All segments were conflated, but the "doubtful" ones were manually checked on the spot. This approach is more time-consuming, but you will get a much more complete and accurate dataset for any place in Austria.
