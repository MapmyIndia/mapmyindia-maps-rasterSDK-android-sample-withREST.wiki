
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Search API's
The following search services are available as part of the SDK bundled by default –

## Auto Suggest
The Autosuggest API helps users to complete queries faster by adding intelligent search capabilities to your web or mobile app. This API returns a list of results as well as suggested queries as the user types in the search field.
#### Java
~~~java
MapmyIndiaAutoSuggest.builder()  
        .query(searchText)  
        .build()  
        .enqueueCall(new Callback<AutoSuggestAtlasResponse>() {  
            @Override  
            public void onResponse(@NonNull Call<AutoSuggestAtlasResponse> call, @NonNull Response<AutoSuggestAtlasResponse> response) {  
                //handle response   
            }  
  
            @Override  
            public void onFailure(@NonNull Call<AutoSuggestAtlasResponse> call, @NonNull Throwable t) {  
                t.printStackTrace();  
            }  
        });
~~~
#### Kotlin
  ~~~kotlin
MapmyIndiaAutoSuggest.builder()  
        .query(searchText)  
        .build()  
        .enqueueCall(object : Callback<AutoSuggestAtlasResponse> {  
            override fun onResponse(call: Call<AutoSuggestAtlasResponse>, response: Response<AutoSuggestAtlasResponse>) {  
                //handle response  
            }  
            override fun onFailure(call: Call<AutoSuggestAtlasResponse>, t: Throwable) {  
                t.printStackTrace()  
            }  
        })
~~~
### Request Parameters
#### Mandatory Parameter
 1. ``query(String)`` : e.g. Shoes, Coffee, Versace, Gucci, H&M, Adidas, Starbucks, B130 {POI, House Number, keyword, tag}.
#### Optional Parameters
 1.  ``setLocation(latitude, longitude)``: e.g. setLocation(28.454,77.435).
 2. `zoom (double)` : takes the zoom level of the current scope of the map (min: 4, max: 18).
3. ``tokenizeAddress(boolean)``: provides the different address attributes in a structured object.
4. `pod`  (string) = it takes in the place type code which helps in restricting the results to certain chosen type.**Below mentioned are the codes for the pod**
    -   AutoSuggestCriteria.POD_SUB_LOCALITY
    -   AutoSuggestCriteria.POD_LOCALITY
    -   AutoSuggestCriteria.POD_CITY
    -   AutoSuggestCriteria.POD_VILLAGE
    -   AutoSuggestCriteria.POD_SUB_DISTRICT
    -   AutoSuggestCriteria.POD_DISTRICT
    -   AutoSuggestCriteria.POD_STATE
    -   AutoSuggestCriteria.POD_SUB_SUB_LOCALITY
2.  `filter`  = this parameter helps you restrict the result either by mentioning a bounded area or to certain eloc (6 digit code to any poi, locality, city, etc.), below mentioned are the both types:
    -   `filter`  = bounds: lat1, lng1; lat2, lng2 (latitude, longitude) {e.g. filter("bounds: 28.598882, 77.212407; 28.467375, 77.353513")
    -   `filter`  = cop: {eloc} (string) {e.g. filter("cop:YMCZ0J")
### Response Code (as HTTP response code)
#### Success:
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.
#### Client side issues:
1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
#### Server-Side Issues:
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.

###  Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.
3.  400: Something’s just not right with the request.
4.  401: Access Denied.
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.
6.  500: Something went wrong.
7.  503: Maintenance Break.
### Response parameters
1.  `suggestedLocations`(ArrayList`<ELocation>`): A List of the suggested location
2.  `userAddedLocations`(ArrayList`<ELocation>`): List of user added locations
3.  `suggestedSearches`(ArrayList`<SuggestedSearchAtlas>`): List of suggestion related to your search.

#### ELocation Response result parameters:
1.  `poiId`(String): Place Id of the location 6-char alphanumeric.
2.  `placeAddress`(String): Address of the location.
3.  `latitude`(String): Latitude of the location.
4.  `longitude`(String): longitude of the location.
5.  `type`(String): type of location POI or Country or City
6.  `placeName`(String): Name of the location.
7.  `user`(String): Name of the user who add the place
8.  `index`(Integer): the order where this result should be placed
9. `addressTokens`(AddressToken)
##### AddressToken parameters:
1. `houseNumber`(String): house number of the location.
2. `houseName`(String): house name of the location.
3. `poi`(String): name of the POI (if applicable)
4. `street`(String): name of the street. (if applicable)
5. `subSubLocality`(String): the sub-sub-locality to which the location belongs. (if applicable)
6. `subLocality`(String): the sub-locality to which the location belongs. (if applicable)
7. `locality`(String): the locality to which the location belongs. (if applicable) 
8. `village`(String): the village to which the location belongs. (if applicable)
9. `subDistrict`(String): the sub-district to which the location belongs. (if applicable)
10. `district`(String): the district to which the location belongs. (if applicable)
11. `city`(String): the city to which the location belongs. (if applicable)
12. `state`(String): the state to which the location belongs. (if applicable)
13. `pincode`(String): the PIN code to which the location belongs. (if applicable)
####  SuggestedSearchAtlas Response Result Parameters
1.  `keyword`  (string): what the user typed in.
2.  `identifier`  (string): what did the API use for it to qualify it as a suggested search request
3.  `location`  (string): the name of the location to which the nearby will run in context to.
4.  `hyperlink`  (string): the ready-made link for the nearby API pre-initialized with all default parameters and location with code to search for.

## Geocoding
Our Geocoding API converts real addresses into these geographic coordinates (latitude/longitude) to be placed on a map, be it for any street, area, postal code, POI or a house number etc.
#### Java
~~~java
MapmyIndiaGeoCoding.builder()  
        .setAddress("Delhi")  
        .build()  
        .enqueueCall(new Callback<GeoCodeResponse>() {  
            @Override  
            public void onResponse(Call<GeoCodeResponse> call, Response<GeoCodeResponse> response) {  
                //handle response   
            }     
  
            @Override  
            public void onFailure(Call<GeoCodeResponse> call, Throwable t) {  
                t.printStackTrace();  
            }  
        });
~~~

#### Kotlin
~~~kotlin
MapmyIndiaGeoCoding.builder()  
        .setAddress("Delhi")  
        .build()  
        .enqueueCall(object : Callback<GeoCodeResponse> {  
            override fun onResponse(call: Call<GeoCodeResponse>, response: Response<GeoCodeResponse>) {  
                //handle response  
            }  
            override fun onFailure(call: Call<GeoCodeResponse>, t: Throwable) {  
                t.printStackTrace()  
            }  
        })
~~~
### Request Parameters
#### Mandatory Parameter
 1. ``setAddress(String)`` : address to be geocoded e.g. 237 Okhla industrial estate phase 3 new delhi, delhi 110020.
#### Optional Parameters
 1.  ``itemCount(Integer)``: parameter can be set to get maximum number of result items from the API (default: 1).
 2. ``podFilter(String)``This parameter can be used to set admin level restriction. The result will be either the given admin level or equivalent admin or higher in the hierarchy.  **Below mentioned are the codes for the pod:**
	 - GeoCodingCriteria.POD_HOUSE_NUMBER
	 - GeoCodingCriteria.POD_HOUSE_NAME 
	 - GeoCodingCriteria.POD_POINT_OF_INTEREST 
	 - GeoCodingCriteria.POD_STREET 
	 - GeoCodingCriteria.POD_SUB_SUB_LOCALITY 
	 - GeoCodingCriteria.POD_VILLAGE 
	 - GeoCodingCriteria.POD_SUB_LOCALITY 
	 - GeoCodingCriteria.POD_SUB_DISTRICT 
	 - GeoCodingCriteria.POD_LOCALITY
	 - GeoCodingCriteria.POD_CITY
	 - GeoCodingCriteria.POD_DISTRICT
	 - GeoCodingCriteria.POD_PINCODE
	 - GeoCodingCriteria.POD_STATE
3. ``bias(String)``: This parameter can be used to set Urban or Rural bias. A positive value sets the Urban bias and a negative value sets Rural bias. **Below mentioned are the codes for the bias:**
	- GeoCodingCriteria.BIAS_DEFAULT (No bias)
	- GeoCodingCriteria.BIAS_RURAL
	- GeoCodingCriteria.BIAS_URBAN
4. ``bound(String)``: This parameter can be used to set admin boundary, which means geocoding will be done within the given admin. The allowed admin bounds are Sub-District, District, City, State and Pincode. The parameter accepts the admin eLoc as value.

**Note:** Please note that podFilter & bound parameters are mutually exclusive. They cannot be used together in an API call.
### Response Code {as HTTP response code}
#### Success:
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.
#### Client side issues:
1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
#### Server-Side Issues:
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.
###  Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.
3.  400: Something’s just not right with the request.
4.  401: Access Denied.
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.
6.  500: Something went wrong.
7.  503: Maintenance Break.
### Response Parameters
1. ``GeoCodeResponse``(List``<GeoCode>``): All the details regarding place.
#### GeoCode response Result parameters
1. ``houseNumber`` (String): the houseNumber of the address/location
2. ``houseName`` (String):  houseName of the address/location
3.  `poi`(string): the point of interest or famous landmark nearby the location
4.  `street`(string): the street or road of the location
5.  `subsubLocality`(string): the subSubLocality of the location
6.  `subLocality`(string): the subLocality of the location
7.  `locality`(string): the locality of the location
8.  `village`(string): the village of the location
9.  `subDistrict`(string): the subDistrict of the location
10.  `district`(string): the district of the location
11.  `city`(string): the city of the location
12.  ``state``(string): the state of the location
13.  `pincode`(string): the pincode of the location
14.  `formatted`Address(string): the general protocol following address
15.  `eloc`(string): eloc of the particular location
16.  `latitude`(double): the latitude for the location.
17.  `longitude`(double): the longitude for the location.
18.  `geocodeLevel`(string): the best matched address component.

## Reverse Geocoding
Reverse Geocoding is a process to give the closest matching address to a provided geographical coordinates (latitude/longitude). MapmyIndia reverse geocoding API provides real addresses along with nearest popular landmark for any such geo-positions on the map.

#### Java
~~~java
MapmyIndiaReverseGeoCode.builder()  
        .setLocation(28, 77)  
        .build()  
        .enqueueCall(new Callback<PlaceResponse>() {  
            @Override  
            public void onResponse(Call<PlaceResponse> call,Response<PlaceResponse> response) {  
                //handle response   
 }  
  
            @Override  
            public void onFailure(Call<PlaceResponse> call, Throwable t) {  
                t.printStackTrace();  
            }  
        });
~~~

#### Kotlin
~~~kotlin
MapmyIndiaReverseGeoCode.builder()  
        .setLocation(28.0, 77.0)  
        .build()  
        .enqueueCall(object : Callback<PlaceResponse> {  
  
            override fun onResponse(call: Call<PlaceResponse>, response: Response<PlaceResponse>) {  
                //handle response  
            }  
            override fun onFailure(call: Call<PlaceResponse>, t: Throwable) {  
                t.printStackTrace()  
            }  
        })
~~~
### Request Parameters
1. ``setLocation(latitude, longitude)``: the latitude and longitude of the location for which the address is required.
### Response Code (as HTTP response code)
#### Success:
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.
#### Client side issues:
1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
#### Server-Side Issues:
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.

###  Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.
3.  400: Something’s just not right with the request.
4.  401: Access Denied.
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.
6.  500: Something went wrong.
7.  503: Maintenance Break.


### Response parameters
1.  `responseCode`(Long): Response codes of the api.
2.  `version`(String): Version of the Api.
3.  `places`(List`<Places>`): All the details regarding place.
#### Place Response result parameters:
1.  `houseNumber`(String): the houseNumber of the address/location
2.  `houseName`(String): houseName of the address/location
3.  `poi`(String): the point of interest or famous landmark nearby the location
4. `poiDist`(String): distance from nearest POI in metres.
5.  `street`(String): the street or road of the location
6. `streetDist`(String): distance from nearest Street in metres.
7.  `subsubLocality`(String): the subSubLocality of the location
8.  `subLocality`(String): the subLocality of the location
9.  `locality`(String): the locality of the location
10.  `village`(String): the village of the location
11.  `subDistrict`(String): the subDistrict of the location
12.  `district`(String): the district of the location
13.  `city`(String): the city of the location
14.  `state`(String): the state of the location
15.  `pincode`(String): the pincode of the location
16.  `formatted`Address(String): the general protocol following address
17.  `lat`(Double): the latitude for the location.
18.  `lng`(Double): the longitude for the location.
19.  `area`(String): the area of the location.


## Nearby Places.
Nearby Places API, enables you to add discovery and search of nearby POIs by searching for a generic keyword used to describe a category of places or via the unique code assigned to that category.
#### Java
~~~java
MapmyIndiaNearby.builder()  
        .keyword("Parking")  
        .setLocation(28d, 77d)  
        .build()  
        .enqueueCall(new Callback<NearbyAtlasResponse>() {  
            @Override  
            public void onResponse(Call<NearbyAtlasResponse> call, Response<NearbyAtlasResponse> response) {  
                //handle response  
            }  
  
            @Override  
            public void onFailure(Call<NearbyAtlasResponse> call, Throwable t) {  
                t.printStackTrace();  
            }  
        });
~~~
#### Kotlin
~~~kotlin
MapmyIndiaNearby.builder()  
        .keyword("Parking")  
        .setLocation(28.0, 77.0)  
        .build()  
        .enqueueCall(object : Callback<NearbyAtlasResponse> {  
  
            override fun onResponse(call: Call<NearbyAtlasResponse>, response: Response<NearbyAtlasResponse>) {  
                //handle response  
            }  
            override fun onFailure(call: Call<NearbyAtlasResponse>, t: Throwable) {  
                t.printStackTrace()  
            }  
        })
~~~
### Request Parameters
#### Mandatory Parameter
1. ``keyword(String)``: performs search on the basis of provided key
 2. ``setLocation(latitude, longitude)``:Provide the location around which the search will be performed 

#### Optional Parameters
1. `sort(String)`` provides configured sorting operations for the client on cloud.**Below are the available sorts:**
-   **NearbyCriteria.DISTANCE_ASCENDING** **NearbyCriteria.DISTANCE_DESCENDING**  will sort data in order of distance from the passed location (default).
-   **NearbyCriteria.NAME_ASCENDING**  **NearbyCriteria.NAME_DESCENDING**  will sort the data on alphabetically bases.

2. ``page (integer)``: provides number of the page to provide results from.
3. ``radius(integer)``: provides the range of distance to search over(default: 1000, min: 500, max: 10000)
4.  ``bounds (x1,y1;x2,y2)``: Allows the developer to send in map bounds to provide a nearby search of the geobounds. where x1,y1 are the lat lng of.

### Response Code (as HTTP response code)
#### Success:
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.
#### Client side issues:
1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
#### Server-Side Issues:
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.

###  Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.
3.  400: Something’s just not right with the request.
4.  401: Access Denied.
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.
6.  500: Something went wrong.
7.  503: Maintenance Break.
###

### 	Response Parameter
1. `suggestedLocations`(ArrayList`<NearbyAtlasResult>`): List of nearby places
#### NearbyAtlasResult Response Result Parameters
1. ``distance`` (integer): provides the distance from the provided location bias in meters.
2.  ``eLoc`` (string): Place Id of the location 6-char alphanumeric.
3.  ``email`` (string): Email for contact.
4.  ``entryLatitude`` (double): latitude of the entrance of the location.
5.  ``entryLongitude`` (double): longitude of the entrance of the location.
6.  ``keywords`` ( [ string ] ): provides an array of matched keywords or codes.
7.  ``landlineNo`` (string): Email for contact.
8.  ``latitude`` (double): Latitude of the location.
9.  ``longitude`` (double): longitude of the location.
10.  ``mobileNo`` : Phone number for contact.
11.  ``orderIndex`` (integer): the order where this result should be placed
12.  ``placeAddress`` (string): Address of the location.
13.  ``placeName`` (string): Name of the location.
14.  ``type`` (string): Type of location POI or Country or City.

## eLoc / Place Details
MapmyIndia eloc is a simple, standardized and precise pan-India digital address system. Every location has been assigned a unique digital address or an eLoc. The eLoc API can be used to extract the details of a place with the help of its eLoc i.e. a 6 digit code or a place_id.
#### Java
~~~java
MapmyIndiaELoc.builder()  
        .setELoc("mmi000")  
        .build()  
        .enqueueCall(new Callback<PlaceResponse>() {  
            @Override  
            public void onResponse(Call<PlaceResponse> call, Response<PlaceResponse> response) {  
                //handle response   
            }  
  
            @Override  
            public void onFailure(Call<PlaceResponse> call, Throwable t) {  
                t.printStackTrace();  
            }  
        });
~~~
#### Kotlin
~~~kotlin
MapmyIndiaELoc.builder()  
        .setELoc("mmi000")  
        .build()  
        .enqueueCall(object : Callback<PlaceResponse> {  
  
            override fun onResponse(call: Call<PlaceResponse>, response: Response<PlaceResponse>) {  
                //handle response  
            }  
            override fun onFailure(call: Call<PlaceResponse>, t: Throwable) {  
                t.printStackTrace()  
            }  
        })
~~~
### Request Parameter
#### Mandatory Parameter
1. `setEloc(String)`: the id or eLoc of the place whose details are required. The 6-digit alphanumeric  
code for any location. (e.g. mmi000).

### Response Code (as HTTP response code)
#### Success:
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.
#### Client side issues:
1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
#### Server-Side Issues:
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.

###  Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.
3.  400: Something’s just not right with the request.
4.  401: Access Denied.
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.
6.  500: Something went wrong.
7.  503: Maintenance Break.


### Response Parameter
1. `places`(List`<Place>`): List of nearby places
#### Place result parameter
1.   `houseNumber` (string): The house number of the location.
2.   `houseName` (string): The name of the location.
3.   `poi` (string): The name of the POI if the location is a place of interest (POI).
4.    `street` (string): The name of the street of the location.
5.   `subSubLocality` (string): The name of the sub-sub-locality where the location exists.
6.   `subLocality` (string): The name of the sub-locality where the location exists.
7.   `locality` (string): The name of the locality where the location exists.
8.   `village` (string): The name of the village if the location exists in a village.
9.   `district` (string): The name of the district in which the location exists.
10.  ``subDistrict`` (string): The name of the sub-district in which the location exists.
11.  ``city`` (string): The name of the city in which the location exists.
12.  ``state``(string): The name of the state in which the location exists.
13.  ``pincode`` (string): The pin code of the location area.
14.  ``latitude`` (double): The latitude of the location.
15.   ``longitude`` (double): The longitude of the location.
16.  ``placeId`` (string): The eLoc or placeId assigned for a place in map database. An eLoc is the digital identity for an address or business to identify its unique location. For more information on eLoc, click [here](http://www.mapmyindia.com/eloc/).
17.   ``type ``(string): defines the type of location matched (HOUSE_NUMBER, HOUSE_NAME, POI, STREET, SUB_LOCALITY, LOCALITY, VILLAGE, DISTRICT, SUB_DISTRICT, CITY, STATE, SUBSUBLOCALITY, PINCODE)

For any queries and support, please contact: 

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite) 
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories


> © Copyright 2019. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions)
> mapbox-gl-native copyright (c) 2014-2019 Mapbox.
