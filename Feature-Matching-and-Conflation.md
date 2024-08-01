# OpenStreetMap Bicycle Quality Analysis

## Feature Matching and Conflation

The first and last Notebook is about feature matching. Feature matching and data conflation is the process of finding matching features and merging two different data sets. This can be done based on criteria such as the geometry, distribution, topology, or attributes of the features. The purpose of data intersection can be to increase and harmonize data coverage, detect errors, or update geodata.

In this Notebook, features from both datasets are matched. On the one hand, the matching results can be used to make statements about the quality of the data, and on the other hand, both data sets can be conflated. The user can flexibly decide for himself/herself how this conflation is carried out in order to ultimately generate a new, qualitatively better and more complete data set.

### P1 - P4: Data Preparation

Datapreparation is the same like in second Notebook Extrinsic Analysis. The only difference is that with GIP data only data model is available, the node-edge model. It demonstrates the most optimal results.

### P5: Feature Matching
The feature matching process checks which bicycle infrastructure occurs in both data sets. 
This makes it possible to make statements about the completeness of the data sets and to obtain a subgroup of features that have been confirmed by the other data set. It should be noted that the feature matching process only evaluates the geometry, not the thematic accuracy or completeness of the attributes of the features in the data sets.

The feature matching of disparate data sets represents a distinct area of research in its own right. The matching algorithm in this notebook was taken from:
* Vierø A. R., Vybornova A., Szell M. (2023). BikeDNA: A tool for bicycle infrastructure data and network assessment. Environment and Planning B: Urban Analytics and City Science. https://doi.org/10.1177/23998083231184471

And the authors of the matching algorithm were inspired by:
* Will, J. (2014). Development of an automated matching algorithm to assess the quality of the OpenStreetMap road network : a case study in Göteborg, Sweden. Student thesis series Ines. https://lup.lub.lu.se/luur/download?fileOId=4466312&func=downloadFile&recordOId=4464336
* Koukoletsos T. , Haklay M.,  Ellu C. (2011). An automated method to assess Data Completeness and Positional Accuracy of OpenStreetMap. GeoComputation 2011. https://www.geog.leeds.ac.uk/groups/geocomp/2011/papers/koukoletsos.pdf

In fact, the matching algorithm works as follows. It starts by dividing the features into segments of the desired segment length. Potentially matching segments are then identified using a buffer. If the above matching criteria are met, a corresponding counterpart is selected from the potentially matching segments in the opposite data set. Finally, the segments are reassembled back into features. 

#### Define Matching Parameters
The feature matching process is based on four parameters that you can define and which influence the results of the matching process.

* Segment length: Before matching, all features are divided into segments. These segments are compared and for each segment the best matching segment in the other dataset is found. The smaller the segments, the longer the matching process.
* Buffer distance: Maximum distance that corresponding matches can be from each other.
* Maximum Hausdorff distance: The Hausdorff distance is a geometric measurement that measures the maximum deviation between two  mathematical subsets. In this case the subsets are LineString features. In contrast to a simple euclidian distance, with Hausdorff distance it's possible to take also the shape of features into account when meassuring the distance to each other. The higher the threshold, the more segments are matched. For more background information, see the related [Wikipedia article](https://en.wikipedia.org/wiki/Hausdorff_distance).
* Angular Threshold: The maximum angle between two potential segments. Segments above this threshold are excluded from the matching process. The higher the threshold, the longer the process takes.

The default settings take into account the width of multi-lane roads (to match also segments modelled in different ways), bicycle networks with more fragmented parts (hence a rather low segment length) and segments, especially GIP segments, which have a wide orientation at intersections compared to the actual road (hence a rather high angular threshold).

At the same time, it is important to approach feature matching as an iterative process, as the matching process is not perfect when comparing two different datasets,
So try using the default settings first, check the results, and then revise the settings if necessary.

### E1: Feature Matching Results
The matching results allow for the formulation of statements regarding the completeness of the datasets. The following diagrams illustrate the proportion of matching segments, indicating the percentage of total segments that were matched.
However, since it must be assumed that both data sets contain errors and do not fully reflect reality, the best statements can be made in combination with each other.

If the first dataset shows a high degree of agreement with the second, but the second does not agree with the first, this may be due to either a lack of infrastructure in dataset one or an excess of infrastructure in dataset two. Either would be an error in completeness (i.e. errors of emmission and commission). On the other side too much features (errors of commission) are perhaps better to proof and less common like errors of emmission.

If the match between the two datasets is low, then both datasets can be considered as bad quality. However, a lower level of agreement in both datsets also increases the potential for conflation in the next chapter, as different characteristics are then combined into one data set.

The following table is from [Koukoletsos et al.](https://www.geog.leeds.ac.uk/groups/geocomp/2011/papers/koukoletsos.pdf) which can also help intepreting the results:

| Percentage OSM Matching | Percentage GIP Matching | Percentage Matching mixed | Meaning                            |
|-------------------------|-------------------------|---------------------------|------------------------------------|
| High                    | High                    | High                      | Datasets agree with each other     |
| High                    | Low                     | Low                       | GIP dataset denser                 |
| Low                     | High                    | Low                       | OSM dataset denser                 |
| Low                     | Low                     | Low                       | Datasets contain different data    |

## E2: Conflation

In this last section a new data set is created based on conflation. Conflating the two different data sets from OSM and GIP offers the advantage of creating a qualitatively better and more complete data set.

The conflation works in such a way that all infrastructure that occur in both datasets, as confirmed by feature matching, are  conflated into the new dataset in advance without further checks or processes, because this segments have been proved by the two datasets. <br>However "doubtful" segments, i.e. segments representing infrastructure that only occur in one data set, are less trustworthy. In the following chapter you can decide what to do with this doubtful segments from both GIP and OSM datset.

You now have the following options as to what to do with these “dubious” features:
* Firstly, you can decide what the base data model should be. If you choose the GIP model, the GIP features which are already matched are taken. And vice versa for the OSM option. 
* You can then decide whether the "doubtful" segments should be manually checked at all. If you don't want to check the "doubtful" segments manually, all "doubtful" segments are considered to be conflated. iF you want, you can check and validate each segment. 
* The next option allows you to specify whether the 'Doubtful' segments should be automatically checked and partially proofed based on their attributes. If so, the 'doubtful' segments will be automatically checked and divided into a subset that has passed the automatic attribute check and a subset that hasn't. The passed subset is conflated for sure. The failed subset will only pass if you have chosen to check them manually and they pass the manual check.
* The final fields allow you to select the specific attributes for which the segments should be automatically checked and merged. The minimum date, the minimum version and the minimum number of attributes can be specified here. If an attribute meets all the minimum requirements, it is likely to be trustworthy and will be conflated automatically without manual checking. The idea behind this is that the more attributes a segment has, the more up-to-date a segment is, and the higher the version of a segment, the higher the data quality of that segment tends to be. These high quality segments don't need to be checked manually and can be used immediately.

The decision tree can give you a better overview of the process.

<img src="https://i.imgur.com/alJ3HgC.png" alt="decisiontree" width="600"/>


So in a more practical context that means:
* If you know the study area very well, the most accurate option is to check all segments manually (without automatic attribute checks) and decide if you want to conflate them and transfer them to the new dataset, but this is also the most time consuming one.
* The most straight forward option is to conflate every segment without any automatic attribute check or manual check. However, there is also the risk of having errors of commission, meaning that segments are transfered that may not exist.
* The most pragmatic and recommended option is to check the "doubtful" segments manually, but automatically conflate and transfer a subset of segments. With this option you reduce the amount of segments to check and conflate segments with a minimum of quality (based on their attributes) automatically and unchecked. 