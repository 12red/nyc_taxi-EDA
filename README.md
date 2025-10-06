# NYC Taxi Trips Data Cleaning and Analysis 
## Project Overview 
This project analyzes a large dataset of the NYC taxi trips. The dataset has over 12  million records and it has both categorical and numerical fields that will help us make visualization and different analytical caluculations that will help us understand this large dataset better

## Goals:
- Clean Dataset to remove invalid or extreme outliers
- Create summary and analysis 
- Create visualizations
- Create downsampled dataset for experimentation 

## Dataset
Source: [download here][https://clarksonmsda.org/datafiles/taxi_trips/trip_data_8.csv.zip]<br>
File Used: Trip_data_8.csv<br>
Total records: 12,597,109


## Data Cleaning 
While working on the dataset there were some values that were giving me unrealistic output and decided to cleanup my data before doing analysis. The following cleaning were applied: 
- Remove rows with empty or invalid pickup/dropoff coordinates
- Remove rows with missing or invalid pickup/dropoff datetimes
- Remove rows with missing or unrealistic trip times, distances, or passenger counts:
    - Passenger count: 1–6: since a taxi service can not carry more than 6 passengers at a time<br>
    - Trip distance: 0.1–50 miles: this is the maximum trip distance a taxi might take from the heart of the city to nearby boroughs
    - Trip time: 30–10,000 seconds: given the traffic and unusual routes,  10,000 seconds is a trip time that is realistic 
- Remove trips where dropoff occurs before pickup
- Remove trips with zero distance or time


## Number of Records and Time Range 
Total records before cleaning: 12,597,109<br>
Total records after cleaning: 12,266,650<br>
For all the analysis that will be done, we will be using the cleaned data

## Time Range
Earliest pickup: 2013-08-01 00:00:00<br>
Latest dropoff: 2013-09-04 14:34:04


## Field Names & Descriptions
| Field              | Description                                                                                                    |
| ------------------ | ---------------------------------------------------                                                            |
| medallion          | Is a Hashed Unique taxi identifier(Plate number)                                                               |
| hack_license       | Is a hashed Driver's licence identifier                                                                        |
| vendor_id          | The provider that collected the trip record                                                                    |
| rate_code          | New York City Taxi and Limousine Commission codes, the number specifies the type of fare a passenger took      |
| store_and_fwd_flag | Whether trip record was stored before sending to the server                                                    |
| pickup_datetime    | Is the date and time a driver picked up a passenger                                                            |
| dropoff_datetime   | Is the date and time a driver has dropped off a passenger                                                      |
| passenger_count    | Number of passengers in a single fare                                                                          |
| trip_time_in_secs  | The trip duration in seconds                                                                                   |
| trip_distance      | The Trip distance in miles                                                                                     |
| pickup_longitude   | The Pickup longitude                                                                                           |
| pickup_latitude    | The Pickup latitude                                                                                            |
| dropoff_longitude  | The Dropoff longitude                                                                                          |
| dropoff_latitude   | The Dropoff latitude                                                                                           |


## Sample Data
medallion: 3418135604CD3F357DD9577AF978C5C0<br>
hack_license: B25386A1F259C87449430593E904FDBC<br>
vendor_id: VTS<br>
rate_code: 1<br>
store_and_fwd_flag: <br>
pickup_datetime: 2013-08-30 07:57:00<br>
dropoff_datetime: 2013-08-30 08:30:00<br>
passenger_count: 5<br>
trip_time_in_secs: 1980<br>
trip_distance: 14.58<br>
pickup_longitude: -73.791359<br>
pickup_latitude: 40.645657<br>
dropoff_longitude: -73.922501<br>
dropoff_latitude: 40.758766<br>

## MySQL Data Types

| Field              | MySQL Type    |
| ------------------ | ------------- |
| medallion          | VARCHAR(32)   |
| hack_license       | VARCHAR(64)   |
| vendor_id          | VARCHAR(10)   |
| rate_code          | INT           |
| store_and_fwd_flag | CHAR(1)       |
| pickup_datetime    | DATETIME      |
| dropoff_datetime   | DATETIME      |
| passenger_count    | INT           |
| trip_time_in_secs  | INT           |
| trip_distance      | DECIMAL(6,3)  |
| pickup_longitude   | DECIMAL(9,6)  |
| pickup_latitude    | DECIMAL(8,6)  |
| dropoff_longitude  | DECIMAL(10,6) |
| dropoff_latitude   | DECIMAL(10,6) |

## Analysis and Visualization
### Geographic Range 
Latitude range: 40.302345 -> 41.09988<br>
Longitude range: -74.5 -> -73.300255

[![Alt text](ny_taxi.png)]


### Trip Distance Using Haversine 
Calculated Haversine distance between each trip using the longitude and lattitude of the pickup and dropoff values and stored it in a separate list. Then calculated the total average distance.<br>
The average trip distance is approximately: 2.19 miles 

### Trip Distances Histogram 

[![Alt text](number_of_trips_hist.png)]

The histogram shows that there is a sharp peak near 0-2 miles. This can also be related to the calculated average trip distance using the haversine. A steep decline is observed as the disctance increased and few trips go beyond 10-15 miles. The maximum observed on the x-axis
### Distinct Values & Numeric Ranges
Total distinct medallion = 13292<br>
Total distinct hack licencse = 32204<br>
Total distinct vendor = 2<br>
Total distinct rate code = 11<br>
Total distinct flag = 3<br>
Total distinct pickup date and time = 2205787<br>
Total distinct dropoff date and time = 2207170<br>
Total distinct passenger = 6<br>
Total distinct trip time = 7197<br>
Total distinct trip distance = 3893<br>
Total distinct pickup longitude = 33835<br>
Total distinct pickup latitude = 59605<br>
Total distinct dropoff longitude =  53246<br>
Total distinct dropoff latitude = 86564<br>

### Max and Min Range for numeric values
passenger count: min = 1.0, max = 6.0<br>
trip time in seconds: min = 30.0, max = 9999.0<br>
trip distance: min = 0.1, max = 50.0<br>
Based on the cleaned data, the max and min values here are in the expected range<br>


### Average Passengers per Hour

[![Alt text](avg_pass.png)]<br>

Decided to use a line graph to show a time series visualization. We can see that in the late night ( midnight to 2am) there is a consistently high average, and this could be due to night life and transportation need. We can also see that fare need drops early morning before the morning rush hour, the lowest being 6am in the morning. Then the graph shows a gradual increase from (6am to 1pm). It starts to peak in upward trend from (5pm to 8pm).

### Downsampled data visualization
[![Alt text](avg_pass_1000.png)]<br>

Compared to the previous graph this shows high variability and noise. There are multiple peaks through out the day and doesn't show any smooth trend. It hits the lowest on 4am. It does show higher passenger average and this could be because of the sampling. It shows low activity in the late night(midnight to 4am). It shows a gradual increase after morning from around(6am to 9am). This shows the morning comutes. There is a mid day stability. Then there is a clear upward trend from (5pm to 9pm) highlighting evening comutes. 


### Comparison 

There is a very smooth curve and consistent progression in the first graph, making it easier to draw conclusion unlike the second graph which has a lots of ups and downs<br>
In the first graph, there is a dip in the morning but a peak in the evening which also makes sense given the rush hour in the evening and day commutes to get to places and get through the day. There is trend but it is hidden under noise and it might not be accurate in the second one.<br>
Eventhough the lowest peak is different in both graphs, both graphs show that there is still a low passenger average in early morning (3am to 6am)<br>
Both also show that there is a gradual rise during the daytime and a clean peak in the evening around (8pm to 9pm). 


## Usage

1. Clone the repository:
git clone https://github.com/Clarkson-Applied-Data-Science/nyc_taxi_8_RedietAyele.git

2. Run trip.ipynb to:
- Clean the dataset
- Generate histograms and geographic plots
- Calculate average passengers per hour
- Create downsampled CSV

## Libraries Used
csv – for reading and writing CSV files<br>
re – for string processing<br>
math – for Haversine distance calculations<br>
datetime – for timestamp handling<br>
matplotlib.pyplot – for plotting histograms and charts<br>



[https://clarksonmsda.org/datafiles/taxi_trips/trip_data_8.csv.zip]: https://clarksonmsda.org/datafiles/taxi_trips/trip_data_8.csv.zip