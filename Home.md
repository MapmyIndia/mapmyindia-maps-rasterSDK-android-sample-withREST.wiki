
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
## Add a MapmyIndiaMap to your application

Follow these steps to load a MapmyIndiaMap in your project –

-   Layout  
    Create **main.xml layout** as **res/layout/main.xml** so it has **com.mmi.MapmyIndiaMapView** element:

~~~xml
<?xml version="1.0" encoding="utf-8"?>  
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"  
	android:layout_width="match_parent"  
	android:layout_height="match_parent"  
    android:orientation="vertical">  
  
	 <com.mmi.MapmyIndiaMapView
		 android:id="@+id/map"  
		 android:layout_width="match_parent"  
		 android:layout_height="match_parent" />  
  </LinearLayout>
  ~~~
 - Create the main activity (MainActivity.java):

#### Java
~~~java
public class MainActivity extends Activity {  
  
    @Override  
  public void onCreate(Bundle savedInstanceState) {  
		super.onCreate(savedInstanceState);  
		setContentView(R.layout.main);  
		//Add a Map View to your XML layout  
        MapmyIndiaMapView mapMyIndiaMapView = (MapmyIndiaMapView) findViewById(R.id.map);  
        MapView mMapView = mapMyIndiaMapView.getMapView();  
  
        //if you want to create map view Instance D dynamically  
        MapmyIndiaMapView mapMyIndiaMapView = new MapmyIndiaMapView(this);  
        MapView mMapView = mapMyIndiaMapView.getMapView();  
        setContentView(mapMyIndiaMapView);  
  }  
}
~~~

#### Kotlin
~~~kotlin
class MainActivity : AppCompatActivity() {  
  
    override fun onCreate(savedInstanceState: Bundle?) {  
        super.onCreate(savedInstanceState) 
        setContentView(R.layout.main) 
        //Add a Map View to your XML layout  
        val mapmyIndiaMapView: MapmyIndiaMapView = findViewById(R.id.mapview)  
        val mapView: MapView = mapmyIndiaMapView.mapView 

		//if you want to create map view Instance dynamically
		val mapmyIndiaMapView = MapmyIndiaMapView(this)  
        val mapView: MapView = mapmyIndiaMapView.mapView 
        setContentView(mapmyIndiaMapView) 
  }  
}
~~~
If you want to use MapView with Fragment, use the following
#### Java
~~~java
@Override  
public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {  
		//Dynamically  
		MapmyIndiaMapView mapmyIndiaMapView = new MapmyIndiaMapView(inflater.getContext());  
		MapView mMapView = mapmyIndiaMapView.getMapView(); 
		return mapmyIndiaMapView;  
  
        //from layout  
		View view = inflater.inflate(R.layout.mapview, container, false);  
		MapView mMapView = ((MapmyIndiaMapView) view.findViewById(R.id.mapview)).getMapView();  
		return view;  
}
~~~

#### Kotlin
~~~kotlin
  
override fun onCreateView(inflater: LayoutInflater?, container: ViewGroup?, savedInstanceState: Bundle?): View? {  
   //Dynamically
    val mapmyIndiaMapView = MapmyIndiaMapView(inflater!!.context)  
    val mMapView = mapmyIndiaMapView.mapView  
    return mapmyIndiaMapView  
  
   //from layout  
    val view: View = inflater.inflate(R.layout.mapview, container, false)  
    val mMapView = (view.findViewById<View>(R.id.mapview) as MapmyIndiaMapView).mapView  
    return view  
}
~~~
- Set Map Center

#### Java
~~~java
 GeoPoint geoPoint= new GeoPoint(48.8583, 22.944);
 mMapView.setCenter(geoPoint);
~~~

#### Kotlin
~~~kotlin
val geoPoint = GeoPoint(48.8583, 22.944);  
mMapView.setCenter(geoPoint)
~~~
## Map Interactions
The MapmyIndia Maps Android SDK allows you to define interactions that you can activate on the map to enable gestures and click events. The following interactions are supported –

###   Zoom Controls 
The map supports the familiar two-finger pinch and zoom to change zoom level as well as double tap to zoom in.  
You can disable zoom gestures by calling mMapView.setMultiTouchControls(false). This is independent of calling mMapView.setZoomLevel(int) to zoom in or out.

### Scroll Events
The map can be panned by simply dragging it around with a finger.
#### Java
~~~java
mMapView.setMapListener(new MapListener() {  
    @Override  
    public boolean onScroll (ScrollEvent event){  
        return false;  
    }  
  
    @Override  
    public boolean onZoom (ZoomEvent event){  
        //this method captures the zoom event by the user.  
        return false;  
    }  
});
~~~

#### Kotlin
~~~kotlin
mMapView.setMapListener(object : MapListener {  
    override fun onScroll(event: ScrollEvent?): Boolean {  
        return false  
    }  
  
    override fun onZoom(event: ZoomEvent?): Boolean {  
        //this method captures the zoom event by the user.  
        return false  
    }  
})
~~~

### Current Location
Get the current user location using the GpsLocationProvider class.
#### Java
~~~java
  UserLocationOverlay mLocationOverlay;
  this.mLocationOverlay = new UserLocationOverlay(new GpsLocationProvider(getActivity()), mMapView); 
  mLocationOverlay.setCurrentLocationResId(R.drawable.ic_launcher);
  mLocationOverlay.enableMyLocation(); 
  mMapView.getOverlays().add(this.mLocationOverlay);
  mMapView.invalidate();
~~~

#### Kotlin
~~~kotlin
var mLocationOverlay: UserLocationOverlay? = null
mLocationOverlay = UserLocationOverlay(GpsLocationProvider(activity), mMapView)  
mLocationOverlay?.setCurrentLocationResId(R.drawable.ic_launcher)
mLocationOverlay?.enableMyLocation()
mMapView?.overlays?.add(mLocationOverlay)
mMapView?.invalidate()
~~~

## Map Events
The SDK allows you to listen to certain events on the map. For example-

### Map Click/Long Press
If you want to respond to a user tapping on a point on the map, you can use a MapEventsOverlay which you need to add on the map as an Overlay –
#### Java
~~~java
MapEventsOverlay mapEventsOverlay = new MapEventsOverlay(getActivity(), new MapEventsReceiver() {  
    @Override  
    public boolean singleTapConfirmedHelper(GeoPoint p) {  
        return true;  
    }  
  
    @Override  
    public boolean longPressHelper(GeoPoint p) {  
        return true;  
    }  
});  
mMapView.getOverlays().add(mapEventsOverlay);  
mMapView.invalidate();
~~~

#### Kotlin
~~~kotlin
  
val mapEventsOverlay = MapEventsOverlay(activity, object : MapEventsReceiver {  
    override fun singleTapConfirmedHelper(p: GeoPoint): Boolean {  
        return true  
    }  
  
    override fun longPressHelper(p: GeoPoint): Boolean {  
        return true  
    }  
})  
mMapView!!.overlays.add(mapEventsOverlay)  
mMapView!!.invalidate()
~~~

## Map Overlays
The code samples that are part of the SDK detail out the usage of all the following features. It.s recommended that you browse the samples before integrating the SDK with your project. Feel free to reuse the code in the samples for your application.
### Markers
***Add a Marker***
Add markers to the map by following these steps –
#### Java
~~~java
 Marker marker= new Marker(mMapView); 
 marker.setPosition(geoPoint); 
 marker.setAnchor(Marker.ANCHOR_CENTER, Marker.ANCHOR_BOTTOM); 
 mMapView.getOverlays().add(marker);
 mMapView.invalidate();
~~~
#### Kotlin
~~~kotlin
val marker = Marker(mMapView)  
marker.position = geoPoint
marker.setAnchor(Marker.ANCHOR_CENTER, Marker.ANCHOR_BOTTOM)  
mMapView.overlays.add(marker)
mMapView.invalidate()
~~~
***Remove a Marker***
#### Java
~~~java
 marker.remove(mMapView);
~~~

#### Kotlin
~~~kotlin
marker.remove(mMapView)
~~~
***Customize a Marker***
#### Java
~~~java
BasicInfoWindow infoWindow = new BasicInfoWindow(R.layout.tooltip, mMapView); 
//infowindow gets displayed when you click on the marker. 
infoWindow.setTipColor(getResources().getColor(R.color.base_color)); 
Marker marker = new Marker(mMapView); 
marker.setTitle("Title(if any)"); 
marker.setDescription("Description(if any)"); 
marker.setSubDescription("Sub-Description(if any)");
~~~

#### Kotlin
~~~kotlin
val infoWindow = BasicInfoWindow(R.layout.tooltip, mMapView)  
//infowindow gets displayed when you click on the marker. 
infoWindow.setTipColor(resources.getColor(R.color.base_color))
marker.title = "Title(if any)"
marker.description = "Description(if any)"
marker.subDescription = "Sub-Description(if any)"
~~~
***Change default marker icon***
#### Java
~~~java
marker.setIcon(R.drawable.yourIcon);
~~~

#### Kotlin
~~~kotlin
marker.icon = R.drawable.yourIcon
~~~
***Marker Opacity***
#### Java
~~~java
marker.setAlpha(0.2f);
~~~

#### Kotlin
~~~kotlin
marker.alpha = 0.2f
~~~
### Info Windows
Add an info window that opens after a marker tap with the following lines of code –
#### Java
~~~java
 BasicInfoWindow infoWindow = new BasicInfoWindow(R.layout.tooltip, mMapView);
 infoWindow.setTipColor(getResources().getColor(R.color.base_color)); 
 Marker marker = new Marker(mMapView); 
 marker.setTitle(title); 
 marker.setDescription(description); 
 marker.setSubDescription(subdescription); 
 marker.setPosition(geoPoint); 
 marker.setInfoWindow(infoWindow); 
 mMapView.getOverlays().add(marker); 
 mMapView.invalidate();
~~~

#### Kotlin
~~~kotlin
val infoWindow = BasicInfoWindow(R.layout.tooltip, mMapView)  
infoWindow.setTipColor(resources.getColor(R.color.base_color))  
val marker = Marker(mMapView)  
marker.title = title  
marker.description = description  
marker.subDescription = subDescription  
marker.position = geoPoint  
marker.infoWindow = infoWindow  
mMapView?.overlays?.add(marker)  
mMapView?.invalidate()
~~~
### Tooltips
You can customize the default tooltip by editing the tooltip.xml file in the layout folder of demo app or by copying the code snippet below. Do not change the ID values.

***tooltip.xml***

~~~xml
<?xml version="1.0" encoding="UTF-8"?> 

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" 
android:layout_width="wrap_content" 
android:layout_height="wrap_content" 
android:orientation="vertical"> 

<LinearLayout 
   android:layout_width="wrap_content" 
   android:layout_height="wrap_content" 
   android:background="@color/base_color" 
   android:orientation="vertical"
   android:padding="5dp"> 

   <TextView 
        android:id="@+id/tooltip_title" 
        android:layout_width="wrap_content" 
        android:layout_height="0dp" 
        android:layout_gravity="left" 
        android:layout_weight="1" 
        android:maxEms="17" 
        android:textColor="@android:color/white" 
        android:textSize="18sp" />

   <TextView 
        android:id="@+id/tooltip_description" 
        android:layout_width="wrap_content" 
        android:layout_height="wrap_content" 
        android:maxEms="17" 
        android:textColor="@android:color/white" 
        android:textSize="14sp" 
        android:visibility="gone" />
        
   <TextView 
        android:id="@+id/tooltip_sub_description" 
        android:layout_width="wrap_content" 
        android:layout_height="wrap_content" 
        android:maxEms="17" 
        android:textColor="@android:color/white" 
        android:textSize="12sp" 
        /> 

</LinearLayout> 


<com.mmi.view.TipView 
      android:id="@+id/tip_view" 
      android:layout_width="fill_parent" 
      android:layout_height="10dp" /> 
</LinearLayout>
~~~
### Marker Clustering
Add a cluster of markers that automatically expands and collapses using the following code –
#### Java
~~~java
MarkerClusterer markerClusterer = new MarkerClusterer(getActivity()); 
markerClusterer.setColor(getResources().getColor(R.color.green_color)); 
markerClusterer.mAnchorV = Marker.ANCHOR_CENTER; 
markerClusterer.mTextAnchorV = Marker.ANCHOR_CENTER; 
markerClusterer.setTextSize(12); 
ArrayList<GeoPoint> points = new ArrayList<>(); 
for (MarkerModel markerModel : markerModels) {//for MarkerModel please refer demo application 
    Marker marker = new Marker(mMapView); 
    marker.setTitle(markerModel.getTitle()); 
    marker.setDescription(markerModel.getDescription()); 
    marker.setIcon(getResources().getDrawable(R.drawable.marker_selected)); 
    marker.setPosition(markerModel.getGeoPoint()); 

    marker.setInfoWindow(null);// in case you dont want anything to get displayed when marker tapped 
    marker.setRelatedObject(markerModel); 
    markerClusterer.add(marker); 
    points.add(markerModel.getGeoPoint()); 
  } 
  mMapView.setBounds(points); 
  mMapView.getOverlays().add(markerClusterer); 
  mMapView.invalidate(); 
~~~

#### Kotlin
~~~kotlin
val markerClusterer = MarkerClusterer(context)  
markerClusterer.setColor(resources.getColor(R.color.green_color))  
markerClusterer.mAnchorV = Marker.ANCHOR_CENTER  
markerClusterer.mTextAnchorV = Marker.ANCHOR_CENTER   
markerClusterer.setTextSize(12)    
val points: ArrayList<GeoPoint> = ArrayList()  
markerModels.forEach {  
    val marker = Marker(mMapView)  
    marker.title = it.title  
    marker.description = it.description  
    marker.subDescription = it.subDescription  
    marker.position = it.geoPoint  
    marker.icon = resources.getDrawable(R.drawable.marker_selected)  
    marker.infoWindow = null  
    marker.relatedObject = it  
    markerClusterer.add(marker)  
    points.add(it.geoPoint)  
}  
mMapView?.setBounds(points)  
mMapView?.overlays?.add(markerClusterer)
mMapView.invalidate()
~~~
### Polylines
***Add a Polyline***
You can draw polylines to represent routes and other contiguous straight lines on the map
#### Java
~~~java
ArrayList geoPoints = new ArrayList<>(); 
PathOverlay pathOverlay = new PathOverlay(getActivity()); 
pathOverlay.setColor(getResources().getColor(R.color.base_color)); 
pathOverlay.setWidth(10); 
pathOverlay.setPoints(geoPoints); 
mMapView.getOverlays().add(pathOverlay); 
mMapView.invalidate();
~~~

#### Kotlin
~~~kotlin
val geoPoints: ArrayList<GeoPoint> = ArrayList()
val pathOverlay: PathOverlay = PathOverlay(activity)  
pathOverlay.color = resources.getColor(R.color.base_color)  
pathOverlay.width = 10.0f  
pathOverlay.points = geoPoints  
mMapView?.overlays?.add(pathOverlay)  
mMapView?.postInvalidate()
~~~

***Remove a Polyline***
#### Java
~~~java
mMapView.getOverlays().remove(pathOverlay);
~~~

#### Kotlin
~~~kotlin
mMapView?.overlays?.remove(pathOverlay)
~~~
***Customize a Polyline***
#### Java
~~~java
pathOverlay.setDescription("hi polyline"); 
pathOverlay.setTitle("set_title"); 
pathOverlay.setSubDescription("set_subDescription"); 
pathOverlay.setInfoWindow(yourInfoWindow); 
pathOverlay.setImageUrl("Urlstring");
~~~
#### Kotlin
~~~kotlin
pathOverlay.description = "hi polyline"  
pathOverlay.title = "set_title"  
pathOverlay.subDescription = "set_subDescription"  
pathOverlay.infoWindow = yourInfoWindow  
pathOverlay.imageUrl = "Urlstring"
~~~
### Polygons
***Add a Polygon***
#### Java
~~~java
 Polygon polygon = new Polygon(getActivity());
 polygon.setPoints(geoPoints); 
 polygon.setFillColor(Color.BLUE); 
 mMapView.getOverlays().add(polygon); 
 mMapView.invalidate();
~~~

#### Kotlin
~~~kotlin
val polygon = Polygon(activity)  
polygon.fillColor = Color.BLUE  
polygon.points = geoPoints
mMapView.overlays.add(polygon)  
mMapView.setBounds(points)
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

