![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)


# Telematics
#### Live Location
This API returns accurate live location and related data of vehicles, assets & people with help of connected devices/sensors/mobiles to provide location awareness to users of your app. The API provides real-time visibility of your tracked objects, giving not just location information, but multiple additional fields which add value to your application. The API is capable of being used for multiple use cases: be it for transport - logistics or for personnel information services for all kinds of web or mobile development platforms.
 
 #### Trips & Drive
 This API is used to request the trip details of a vehicle in an account on our telematics platform. A vehicle can be a device/sensor connected to our telematics platform directly or via a third party data aggregator who utilises our telematics platform for tracking services. A trip or a drive is a list of reported geo-positions of any object (such as vehicles, assets or people) according to pre-defined conditions.
 
 #### Geofence
 The geofence and route APIs allow you to manage virtual geographical areas or geofences for your account on MapmyIndia's telematics platform. Geographic areas are defined as geometries in the form of geographic polygons, circles, or points that are relevant for any connected device/sensor: The presence or absence (entry or exit) of a vehicle to such geographic areas needs to be monitored and/or events generated on the basis of such transitions. The events might be alarms or reports of vehicles entering or exiting such geofences. These Geofence APIs allow you to create/edit/assign/delink/update geofences.

#### Historical Location
This API is used to get the historical location information as well as related additional information for a vehicle. This API can be used thus to create customized reports for users of your apps for different use cases, e.g.: plot the vehicle's past movements on map or get a historical graph of change in a vehicle's altitude.

# Proguard
Using proguard? You must include following lines in proguard configuration file if you are using search functions in SDK

~~~
-keepattributes Signature 
-keepattributes *Annotation* 
-keepattributes EnclosingMethod 
-keep class sun.misc.Unsafe { *; } 
-keep class com.google.gson.stream.** { *; } 
-keep class com.mmi.services.apis.distance.** { 
      <fields>; 
      <methods>; 
} 
-keep class com.mmi.services.apis.distance.models.** { 
      <fields>; 
      <methods>; 
}
-keep class com.mmi.services.apis.geocoding.** { 
      <fields>; 
      <methods>; 
} 
-keep class com.mmi.services.apis.reversegeocode.** { 
      <fields>; 
      <methods>; 
} 
-keep class com.mmi.services.apis.directions.** { 
       <fields>; 
       <methods>; 
}
-keep class com.mmi.services.apis.directions.models.** { 
       <fields>; 
       <methods>; 
}
-keep class com.mmi.services.apis.autosuggest.** { 
        <fields>; 
        <methods>; 
}
-keep class com.mmi.services.apis.autosuggest.model.** { 
        <fields>; 
        <methods>; 
}
-keep class com.mmi.services.api.distance.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.api.distance.models.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.api.nearby.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.api.nearby.model.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.api.eloc.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.account.** { 
         <fields>; 
         <methods>; 
} 
-keep class com.mmi.services.api.** { 
        <fields>; 
        <methods>; 
} 
-keep class com.mmi.services.api.textsearch.** { 
        <fields>; 
        <methods>;
}
-keep class com.mmi.services.utils.** { 
        <fields>; 
        <methods>;
}
~~~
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
