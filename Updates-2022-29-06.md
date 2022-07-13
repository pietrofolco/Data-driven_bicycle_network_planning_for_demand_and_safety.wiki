## Our greedy triangulation process vs. Delaunay

We want to compare our greedy triangulation process with the Delaunay triangulation. Using another triangulation process could lead to another potential abstract network, so the resulting solution could be different. To perform the Delaunay triangulation I used the ScyPy function [scipy.spatial.Delaunay](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.Delaunay.html) and I incorporated it in our function `greedy_triangulation_routing()`.
We want to see if there are any difference in the final solution using the Delaunay triangulation. For this reason, I computed the network growth using Delaunay for _alpha = 0.0, 0.5, 1.0_ for _D = 5,10,...,295 km_ and I compared the solutions with the ones that I obtained using our greedy triangulation process.

I found that the % of overlapping km is always _> 50 %_, but we cannot say that there is no difference:

### alpha = 0.0

* % of overlapping km on average: 64 %
* % of overlapping km at D=80 km: 52 %

![ourTriang-vs-Delaunay_alpha0_80km]![ourTriang-vs-Delaunay_alpha0_80km](https://user-images.githubusercontent.com/84075868/176442257-5dba9422-bd74-47a2-8c80-457a7a6f8f96.jpg)

### alpha = 0.5

* % of overlapping km on average: 61 %
* % of overlapping km at D=80 km: 57 %

![ourTriang-vs-Delaunay_alpha50_80km]![ourTriang-vs-Delaunay_alpha50_80km](https://user-images.githubusercontent.com/84075868/176442514-1c36dee9-2356-4f53-b7e1-dc56cf4d2dba.jpg)

### alpha = 1.0

* % of overlapping km on average: 62 %
* % of overlapping km at D=80 km: 60 %

![ourTriang-vs-Delaunay_alpha1_80km]![ourTriang-vs-Delaunay_alpha1_80km](https://user-images.githubusercontent.com/84075868/176442697-c09fa10c-b622-4015-965a-d7c287d0fcd0.jpg)

### Metrics evaluation

Since the proposed solutions change using the Delaunay triangulation, I evaluated the resulting networks on the metrics: trip coverage, crash coverage, directness and number of components. As you can see from the graph below, the behavior is similar to the solution proposed using our triangulation process, but the performance is slightly worse for Delaunay in almost all cases.

![metrics_ourtriangVSdelaunay]![metrics_ourtriangVSdelaunay](https://user-images.githubusercontent.com/84075868/176443782-8302e85b-5f96-4934-adc5-173fc20a2016.jpg)

## Comparison of crashes per link using dataset of several years

To compare the spatial distribution of crashes in different years, I calculated the number of crashes per link in the city of Turin using the datasets of bike crashes of years: 2014, 2015, 2016, 2019, 2020.
Then, I computed the Pearson correlation of crashes per link between different years. You can see the results in the matrix below.

![crash_per_link_correlation]![crash_per_link_correlation](https://user-images.githubusercontent.com/84075868/176445148-ae8e4377-d6cb-4800-bfb8-1bff9b489743.jpg)

## Pearson correlation of e-scooter trips per link vs. bike trips per link in Milan and Rome

In the requests of the Lime API there are also the position of e-bikes in the cities where such vehicles are available (Rome and Milan). We are able to create an origin-destination matrix with e-bike movements until November 2021 because after that date the vehicle labels are no longer available. For these cities I have collected also the positions of Bird e-scooters. So, for each city, I created an OD matrix for Bird e-scooters and another OD matrix for the e-bikes (from: Jul 2021, to: Nov 2021).

To identify a movement::
* _distance(origin,destination) > 100 m_
* _time(origin,destination) < 90 min_

To remove the movements made by the companies to re-locate the vehicles I used the vehicle battery level (see Subsection "E-scooter real-time positions", pg. 4 in the [preprint](https://arxiv.org/abs/2203.14619#:~:text=Developing%20safe%20infrastructure%20for%20cycling,best%20informed%20by%20survey%20data.)).

### Milan
The number of OD samples of Bird vehicles is: 36831
The number of OD samples of e-bikes is: 98445

I created a 2 trip dataset using 30000 OD samples for each OD matrix. The 30000 OD samples are choosen randomly with randomseed = 10.

Then I calculated the number of e-scooters trips per link and the number of e-bikes trips per link and I calculated the correlation, obtaining a Pearson coefficient = 0.89
  
### Rome
The number of OD samples of Bird vehicles is: 171708
The number of OD samples of e-bikes is: 59553

I created a 2 trip dataset using 50000 OD samples for each OD matrix. The 50000 OD samples are choosen randomly with randomseed = 10.

Then I calculated the number of e-scooters trips per link and the number of e-bikes trips per link and I calculated the correlation, obtaining a Pearson coefficient = 0.68

## Crash per flow

In the following figure: (A) The number of crashes per flow (i.e. #crash/#trips). (B) The number of crashes per link. (C) The number of trips per link.
The zone of study is the area where the Bird e-scooters can be parked. Crashes are all the crashes involving at least one bike in Turin in 2019. Trips are calculated using the Bird's vehicles real time positions collected from 26/05/2021 to 28/10/2021.

![crashes-trips-crashperflow_datamaps]![crashes-trips-crashperflow_datamaps](https://user-images.githubusercontent.com/84075868/178692419-97b9a4d4-7733-4698-a14c-da01a80ace27.jpg)