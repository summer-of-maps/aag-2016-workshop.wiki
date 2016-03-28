## 1. Importing Data

In your CartoDB account, click on Your Datasets to view your data. To import data, drag and dropped a folder with zipped files. You can also click on the New Dataset button and manually select the files you want to import. If you are importing a shapefile, it has to be in a zipped folder.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_import_data.png)

Once the files are imported, you will see the two tables in Your Datasets:
* listings
* sanfrancisco_supervisor_districts

### View Data

Click on the listings table and you will automatically be taken to the Data view. Note that the listings table has a Latitude and Longitude field. Click on the Map view and CartoDB will automatically identify these fields and display the data on the map!

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_view_listings.png)

## 2. Data Editing

There're two ways of editing data in CartoDB -- through SQL or the UI. In the final map, we want to give users the ability to click on a URL for the Airbnb listing. But, there's no URL field in the listings table, so we'll have to create one.

### Add URL to listings

```
ALTER TABLE listings    
ADD COLUMN url text;
```

```
UPDATE listings SET url = CONCAT('https://www.airbnb.com/rooms/', id)
```

### Explore the data
Click on the filters button to open the Filters tab and choose a field to explore. Click on the SQL button to open the SQL tab, notice that it populates SQL code based on your filter.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_filter.png)

## 3. Spatial Analysis
Next up, we'll do a simple spatial analysis process you are probably familiar with in desktop GIS -- a spatial join. We're going to calculate the number of airbnb listings per supervisor districts then calculate the average listing price.

### Spatial Join
Create new fields in the sanfrancisco_supervisor_districts table called "airbnb_listings" and "avg_airbnb_price". Make sure the data is of type "number" for each field.

**Set the number of airbnb listings in each supervisor district**
```
UPDATE sanfrancisco_supervisor_districts
SET airbnb_listings =  (
  SELECT COUNT(*)
  FROM listings
  WHERE ST_Intersects(the_geom, sanfrancisco_supervisor_districts.the_geom)
)
```

**Set the average airbnb listing price for each supervisor district**
```
UPDATE sanfrancisco_supervisor_districts
SET avg_airbnb_price =  (
  SELECT AVG(price)
  FROM listings
  WHERE ST_Intersects(the_geom, sanfrancisco_supervisor_districts.the_geom)
)
```

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_view_supervisor_table.png)

## 4. Styling Data
Create a map! Go to your account and click Maps in the dropdown, then select New Map. Select the two datasets in this workshop, sanfrancisco_supervisor_districts and listings. Click Create Map.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_create_map.png)

You'll be taken to a view with both layers and some simple styling. Give your map a name in the upper left corner.

With the attribute data we calculated for supervisor districts and the rich attribute data of the airbnb listings, we've got plenty of interesting things we can map. Feel free to explore and create an interesting map. We'll go over the basics of styling different types of data and the options available in CartoDB.

### Basemaps

There are several pre-styled basemaps you can use for your map. In the lower left corner, click Change basemap to explore the different options. Positron and Positron (lite) are good options if you want the background to be more contextual and have multiple datasets you are layering on top.

### Styling supervisor districts

Let's take a look at the number of airbnb listings per council district to get a sense of the landscape of the airbnb community. Click the toggle to turn off the listings layer. Open up the Map layer wizard and select the Choropleth tab. Select the airbnb_listings field and choose a nice color ramp.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_listings_per_supervisor_district.png)

We can see the most airbnb listings are in the supervisor district centered around the Castro and Noe Valley. Now switch the Column to avg_airbnb_price, and notice that the highest price airbnbs are in the Marina district and through downtown San Francisco.

We'll use this information later on, but for now let's just use the supervisor districts as boundaries. Click on Simple in the Map layer wizard, turn off the Polygon Fill and add a black Polygon stroke.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_view_supervisor_districts.png)

### Styling airbnb listings

There are quite a few ways to display point data in CartoDB. Open the Map layer wizard again and let's explore. Similar to how we displayed supervisor district by choropleth, we can do the same for listings. Click on Choropleth and choose the price Column, so we can map airbnb listings by price. By default, the points are rather large, so decrease the market width and remove the stroke.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_view_listings_on_districts.png)

Play around with the other visualization types like Heatmap and Intensity.

### CartoCSS

CartoCSS is the language of cartographic design in CartoDB, developed by Mapbox. See CartoCSS for CartoDB reference [here](http://docs.cartodb.com/cartodb-platform/cartocss/). Click the CSS tab to edit.

```
#listings{
  marker-fill-opacity: 0.8;
  marker-line-color: #FFF;
  marker-line-width: 0;
  marker-line-opacity: 1;
  marker-width: 3.5;
  marker-fill: #F1EEF6;
  marker-allow-overlap: true;
}
#listings [ price <= 12000] {
   marker-fill: #91003F;
}
#listings [ price <= 700] {
   marker-fill: #CE1256;
}
#listings [ price <= 450] {
   marker-fill: #E7298A;
}
#listings [ price <= 300] {
   marker-fill: #DF65B0;
}
#listings [ price <= 225] {
   marker-fill: #C994C7;
}
#listings [ price <= 150] {
   marker-fill: #D4B9DA;
}
#listings [ price <= 90] {
   marker-fill: #F1EEF6;
}
```

### Infowindows and hover effects

CartoDB lets you interactively select fields to display in an infowindow. There are two options -- Click and Hover. For the listings, copy and paste this code into the Custom HTML of the Click tab.

```
<div class="cartodb-popup v2">
  <a href="#close" class="cartodb-popup-close-button close">x</a>
  <div class="cartodb-popup-content-wrapper">
        <h4 style="margin-left: -15px; margin-right: -15px; width:auto; margin-top: -15px; padding: 14px; text-align:center; color:white;font-weight: normal; text-transform: none; background:rgb(255,90,95); font-size: 17px">{{name}}</h4></div>
    <div class="cartodb-popup-content">
      <p style="margin-left: 10px">{{room_type}} -- ${{price}}</p>
      <p style="margin-left: 10px"><a href="{{url}}">View Listing</a></p>
    </div>
  </div>
  <div class="cartodb-popup-tip-container"></div>
</div>
```

**Legends**

We can spruce up CartoDB's default legend as well with some custom HTML. Click the legends tab to customize the legend.

```
<div class='cartodb-legend choropleth'>
<div class="legend-title" style="color:#284a59">Listing Price</div>

<ul>

	<li class="graph leg" style="border-radius: 0; border:none">

<div class="colors">
<div class="quartile" style="background-color:#F1EEF6"></div>
<div class="quartile" style="background-color:#D4B9DA"></div>
<div class="quartile" style="background-color:#C994C7"></div>
<div class="quartile" style="background-color:#DF65B0"></div>
<div class="quartile" style="background-color:#E7298A"></div>
<div class="quartile" style="background-color:#CE1256"></div>
<div class="quartile" style="background-color:#91003F"></div>
	</li>
</ul>
<p style="padding-top:5px">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$150&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;300&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;700&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1200</p></div>
```
See this blog post for more information on customizing infowindows and legends: http://www.azavea.com/blogs/atlas/2015/09/making-custom-infowindows-and-legends-in-cartodb-editor/
## 4. Sharing Data
Let's set up the map for sharing with the public. Click the Options button on the lower left of the map to configure the options you want for your map. You can choose options like having a fixed title, description, search box, zoom controls and a layer selector.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_options.png)

At the top left of the page, there are also drop downs to add elements like titles, images and text. You can also preview how the map will be visible on desktop versus mobile and can export the map as an image.

![](https://s3.amazonaws.com/s3.azavea.com/images/conf/aag/cartodb_publish_map.png)