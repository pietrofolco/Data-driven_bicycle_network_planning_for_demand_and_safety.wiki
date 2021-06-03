# Update: 2021-05-26

_This is the first update, it contains what I have done to date_

## APIs
In order to obtain the flow of bikes and e-scooters in the city of Turin, we can use the variation over time of the position of bike sharing and e-scooter sharing vehicles as a proxy for the entire flow.
Some bike sharing and e-scooter sharing companies provide free access to their API.
I created a list of all bike and e-scooter sharing companies available in Turin.
For each company I checked if an API exists. [Here](https://drive.google.com/file/d/1BwFfUozYU1X6-x9_uccsgFuI-B3OPZ9u/view?usp=sharing) there is a table with all these informations.
To summarize:
* There is only 1 company (MoBike) for bike sharing in Turin. There is an API for MoBike but it seems to be inactive: anytime I make a request for a certain location, the data returned is always the same (there are no updates). For this reason, this API is useless.
* **Bird**'s API works. Bird is a e-scooter sharing company. I made a first data set by sending 1 request each 50 minutes for 8 hours in 5 locations in Turin (Comune - Ufficio dell'Anagrafe, Stazione di Torino Porta Nuova,  Stazione di Torino Porta Susa, Piazza Vittorio Veneto, Stazione di Torino Lingotto).

### Operations on this first BIRD data set
Each sample in this data set contains:
1. the coordinates (lat-lon) of a e-scooter,
2. the e-scooter ID,
3. the time,
4. other variables.

When I make a request, I must specify the _radius_, however it seems to be a dummy variable because changing it, the number of detected e-scooters does not change. Hence, the radius is fixed but it is large enough for our purposes (_> 1500 m_).
Each request returns _< 250_ e-scooters positions: if there are more than 250 e-scooters in the radius, the request returns only the first 250.

With these data I can...
* Start to look at the e-scooter flow in the city centre. In order to do that, I downloaded the street network of Turin from _OSMnx_ and I made a grid on it. Using this grid I can compute the e-scooters flow computing the number of e-scooter for each polygon over time.
* From _aperTO_ I can download the shapefile [Quartieri](http://aperto.comune.torino.it/dataset/quartieri): using it I obtain the polygons of the neighborhoods of Turin, so I can compute the flow from/to the neighborhoods.
* Identify 1 (or more) e-scooter present in all the requests and track its movements in the city.

I will work on this in the next few days.

### Build a new (bigger) BIRD data set
The dataset that we will use to reconstruct the flow must cover all the areas where users can park e-scooters (the city center and next to it) and must have data covering several days. In order to do that I used a grid that divides in 88 boxes (8 rows x 11 columns) the entire area, then I used as location of the requests the coordinates of the centroid of each box. There are some boxes at the border of the grid that are out of the e-scooter parking area, so I removed them from the dict of the location's requests since it would be useless to make a request where we know that there are not e-scooters. So the total number of locations decrease from 88 to 71.
For each of the 71 locations 1 request each 50 minutes for 8 days is made. Requests between the 71 are done 25 seconds apart.
The data are saved in .csv files named _'TimeSlot0_Start2021-05-24_End2021-06-03.csv'_

![Locations for the queries]![grid for queries](https://user-images.githubusercontent.com/84075868/120630302-fd481500-c466-11eb-86b6-09829d7ba8e8.png)

The code is available in the following notebooks:
* **Bird_API**: to make the requests and save the data;
* **e-scooters_TurinMap**: to plot the data on the map, make the grid and create the 71 locations for the requests (saved in _request_location.csv_) 

### Bike sharing in Milan
We have the problem that in Turin is available only 1 company of bike sharing and its API does not work. In order to obtain data on bike flow in a big city, we can try to collect data in another city (e.g. Milan) where other bike sharing companies are available. In the next days I will look for bike-sharing companies in Milan and check their API.

## Population data - Turin
From [aperTO](http://aperto.comune.torino.it/) we can download the 2020 population density divided by neighborhoods at this [link](http://aperto.comune.torino.it/dataset/popolazione-registrata-in-anagrafe-al-31122020-suddivisa-per-quartiere-e-fasce-eta). The shapefile of the neighborhoods is available [here](http://aperto.comune.torino.it/dataset/quartieri).

Other datasets that could be useful for our purposes available in the _aperTO_ website:
* [Bicycle racks](http://aperto.comune.torino.it/dataset/rastrelliere)
* [Pedestrian areas](http://aperto.comune.torino.it/dataset/aree-pedonali)
* [Cycling infrastructure](http://aperto.comune.torino.it/dataset/infrastrutture-ciclabili)
* [Cycling routes](http://aperto.comune.torino.it/dataset/percorsi-ciclabili)
* [Bike sharing stations (ToBike)](http://aperto.comune.torino.it/dataset/stazioni-bike-sharing)
* [Cycle paths by neighborhood](http://aperto.comune.torino.it/dataset/piste-ciclabili-per-quartiere)


