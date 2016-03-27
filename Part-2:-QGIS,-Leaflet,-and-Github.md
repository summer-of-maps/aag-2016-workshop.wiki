![bitmoji](https://render.bitstrips.com/v2/cpanel/9725192-119557717_3-s1-v1.png?palette=1&width=246)

# Overview
This section of the workshop will cover a workflow that moves from desktop GIS to self-hosted web maps.

     1. Tour of [QGIS](https://www.qgis.org)
     2. Explore QGIS web mapping plugins
     3. Compose a map
     4. Export map to [Leaflet.js](http://leafletjs.com/)
     5. Customize map code
     6. Host on [GitHub](https://www.github.com)

# QGIS 
![Splash page of QGIS](/Users/tylerdahlberg/Desktop/qgisscreenshot.png) 

QGIS is an open source desktop GIS platform alternative to ArcGIS. Here are some key features
 * Benefits
   * *Free*
   * Faster than ArcGIS for basic operations
   * Cross-platform
   * Large plug-in library
   * Very lightweight
 
 * Drawbacks
   * QGIS map composer more difficult to use than ArcMap
   * Familiar, but alien interface
   * Less professional help than ArcMap

## Exploring QGIS Plugins for Web Maps
QGIS has an active community of contributors who create plugins that extend the software's functionality in all sorts of ways, from adding new file compatibilities, new analysis tools, and web mapping technologies. To explore the available QGIS plugins, click top menu bar "Plugins" > "Manage and Install Plugins..."
### [CartoDB Official Plugin](http://blog.cartodb.com/qgis-plugin/) 
Let's explore the CartoDB plugin first. This plugin allows you to connect directly to and interact with your CartoDB account. You can download and upload data, as well as perform [PostGIS](http://postgis.net/) SQL queries.
 * #### Plugin Setup:
    1. After installing the plugin, check the newly created **"Web"** menu on the top of QGIS, and look for a newly created row of CartoDB icons. You'll need to enter in your **account name**, and your **API key**
    2. Log into your CartoDB account to find your API Key
![CartoDB Account Page](4cartodbpluginacct)
    3. Click in the top right on your account icon, select the "API Keys" option
    4. Copy the API Key, and paste into the CartoDB plugin back in QGIS. If everything works, you should be logged in.
![CartoDB API Key Screen](5apikeyscreen)
 * #### Downloading data to QGIS through CartoDB
   * Click on **Web > CartoDB Plugin > Add CartoDB Layer**
   * Highlight both layers: **"listings"** and **"sanfrancisco_supervisor_districts"**
   * Press "OK"
   * If all goes well you should now see two layers of files in QGIS ![Both layers](layersdown)
 * #### Querying data with the CartoDB plugin
   * Query data when you first download to QGIS by pressing the **SQL button** on the left
   * Add a new query based layer by selecting **Web > CartoDB Plugin > Add SQL Query Layer**
   * Test out a query by typing in:
     * ```sql SELECT * FROM listings WHERE price < 100```
     * You can press **"Test Query"** to see if the result is valid. 
     * Hit ready to pass the query to CartoDB, and the layer will add to QGIS!
 * #### Uploading data to CartoDB from QGIS
   * Just like you can pull data from CartoDB you can also upload back. Sometimes it's easier to use built-in geoprocessing tools in a desktop GIS than to figure out the equivalent in PostGIS.
   * Try performing your own analysis, like buffering, and then uploading the result to CartoDB by using the **"Upload Layers to CartoDB"** button.
### Exploring basemaps with OpenLayers
A major component of a well-designed map is the basemap. While basemaps can be desgined attractively, one of their most important functions is to provide context. We've all seen maps where the study area is floating in white space. It's jarring. The OpenLayers plugin for QGIS allows users to add a number of free base layers from open source and commercial providers. 
  * Under the Web menu click **"OpenLayers Plugin"**
  * From there, simply select a map provider, a specific basemap, and then wait for the map tiles to load. Voila! Instant context!
### Use QGIS2Web to Publish web map applications
One of the chief advantages of the advances in web mapping technology is the ability to quickly and easily share you creations with colleagues and the public. While there are a number of very strong "web map in a box" solutions ([ArcGIS Online](http://www.arcgisonline.com), [CartoDB](http://www.cartodb.com), and [Mapbox](http://www.mapbox.com)), sometimes it's nice to have total ownership and control over the product. 

In that case, you'll want to use an open source web mapping library. Two major open source libraries exist that are functionally similar:
  * Leaflet
  * OpenLayers
  * 


# Mapbox
 * Styling openstreetmap data
 * Using map id in cartodb and qgis2leaf

# Hosting on Github
# Miscellaneous tools
 * Import.io
 * Census Reporter