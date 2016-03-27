![bitmoji](https://render.bitstrips.com/v2/cpanel/9725192-119557717_3-s1-v1.png?palette=1&width=246)

# Overview
This section of the workshop will cover a workflow that moves from desktop GIS to self-hosted web maps.

 * Overview of [QGIS](https://www.qgis.org)
 * Explore QGIS web mapping plugins
 * Export a web map
 * Share application on [GitHub](https://www.github.com)

# QGIS 
![Splash page of QGIS](https://raw.githubusercontent.com/TDahlberg/images/master/qgisscreenshot.png) 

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
QGIS has an active community of contributors who create plugins that extend the software's functionality in all sorts of ways, from adding new file compatibilities, new analysis tools, and web mapping technologies. 

To explore the available QGIS plugins, click top menu bar "Plugins" > "Manage and Install Plugins..."

![How to get to CartoDB Plugins](https://raw.githubusercontent.com/TDahlberg/images/master/1plugins.png)

Next, select the plugins you'd like to install from the master list:

![Master list of plugins](https://raw.githubusercontent.com/TDahlberg/images/master/2allplugins.png)
### [CartoDB Official Plugin](http://blog.cartodb.com/qgis-plugin/) 
Let's explore the CartoDB plugin first. This plugin allows you to connect directly to and interact with your CartoDB account. You can download and upload data, as well as perform [PostGIS](http://postgis.net/) SQL queries.
#### Plugin Setup:
    
 1. After installing the plugin, check the newly created **"Web"** menu on the top of QGIS, and look for a newly created row of CartoDB icons. You'll need to enter in your **account name**, and your **API key**
 2. Log into your CartoDB account to find your API Key
![CartoDB Account Page](https://raw.githubusercontent.com/TDahlberg/images/master/4cartodbpluginacct.png)
 3. Click in the top right on your account icon, select the "API Keys" option
![CartoDB API Key Screen](https://raw.githubusercontent.com/TDahlberg/images/master/5apikeyscreen.png)
 4. Copy the API Key, and paste into the CartoDB plugin back in QGIS. If everything works, you should be logged in.

 #### Downloading data to QGIS through CartoDB
   * Click on **Web > CartoDB Plugin > Add CartoDB Layer**
![Adding data from CartoDB](https://raw.githubusercontent.com/TDahlberg/images/master/3cartodbdownload.png)

   * Highlight both layers: **"listings"** and **"sanfrancisco_supervisor_districts"**
   * Press "OK"
   * If all goes well you should now see two layers of files in QGIS ![Both layers](https://raw.githubusercontent.com/TDahlberg/images/master/layersdown.png)
 
#### Querying data with the CartoDB plugin
   * Query data when you first download to QGIS by pressing the **SQL button** on the left
   * Add a new query based layer by selecting **Web > CartoDB Plugin > Add SQL Query Layer**
   * Test out a query by typing in:
     * ```sql SELECT * FROM listings WHERE price < 100```
     * You can press **"Test Query"** to see if the result is valid. 

![CartoDB Plugin Query screen](https://raw.githubusercontent.com/TDahlberg/images/master/querytest.png)
     * Hit ready to pass the query to CartoDB, and the layer will add to QGIS!
#### Uploading data to CartoDB from QGIS
   * Just like you can pull data from CartoDB you can also upload back. Sometimes it's easier to use built-in geoprocessing tools in a desktop GIS than to figure out the equivalent in PostGIS.
   * Try performing your own analysis, like buffering, and then uploading the result to CartoDB by using the **"Upload Layers to CartoDB"** button.
### Exploring basemaps with OpenLayers
While basemaps can be desgined attractively, one of their most important functions is to provide context. We've all seen maps where the study area is floating in white space. It's jarring. The OpenLayers plugin for QGIS allows users to add a number of free base layers from open source and commercial providers.
  * Under the Web menu click **"OpenLayers Plugin"** ![OpenLayers basemap options](https://raw.githubusercontent.com/TDahlberg/images/master/openlayers.png)
  * From there, simply select a map provider, a specific basemap, and then wait for the map tiles to load. Voila! Instant context! ![Map with Stamen basemap](https://raw.githubusercontent.com/TDahlberg/images/master/basemap.png)

### Use QGIS2Web to Publish web map applications
One of the chief advantages of the advances in web mapping technology is the ability to quickly and easily share you creations with colleagues and the public. While there are a number of very strong "web map in a box" solutions ([ArcGIS Online](http://www.arcgisonline.com), [CartoDB](http://www.cartodb.com), and [Mapbox](http://www.mapbox.com)), sometimes it's nice to have total ownership and control over the product.

In that case, you'll want to use an open source web mapping library. Two major open source libraries exist that are functionally similar:
  * [Leaflet](http://www.leafletjs.org)
  * [OpenLayers](http://)

Leaflet is the more popular and user friendly of the two, but OpenLayers has a richer feature set for more complex or larger projects. Fortunately, **QGIS2Web** allows you to create webmaps using **both** libraries so you can tinker to your heart's content.

#### Preparing a map in QGIS for Export
All you need to begin creating a webmap is data. Since we've already created a very simple map of San Francisco's supervisor districts and AirBnB listings, this should be easy. Add any vector data you'd like to display in a web map to QGIS now.

#### Configuring QGIS2Web


 1. Click **Web** > **QGIS2Web** > **Create A Web Map**
 2. Select information popups fields 
 3. Pick an Export location you can actually find
 4. Click on visibility for layers you want to see
 5. Turn on or off tools you'd like users to interact with
 6. Select the library you'd like to use: OpenLayers or Leaflet
 7. Select a basemap
 8. Click **Update Preview** to see any changes you've made
 9. Press **Export**
 10. Open your export folder
 11. Double click the index.html file
![Export result](https://raw.githubusercontent.com/TDahlberg/images/master/qgis2webexport.png)
 

You'll notice that the finished project is just a collection of Javascript, CSS, and HTML. Which means you can really configure it however you want. QGIS2Web just took care of the hard part to create it all in the first place.
*Now play around with your finished webmap!*


# Hosting on Github
What good is a webmap if you still have to package it up into a zip file and send it to people? Let's explore using Github Pages to host and share content on the internet, for free. 
 1. Set up a Github account
 2. Click on repositories
 3. Click **new** repository
 4. Give your repository a memorable name, make it public, and click "initialize with a readme", then **click "Create"**
 5. You'll now see your empty repository page
 6. Now drag and drop the CONTENTS of the QGIS2Web Export folder onto the repository, but **NOT** the folder itself
 7. Add a commit description that describes to people what you just did and press Commit Changes
 8. Your repository should now look like this: ![Finished repository](https://raw.githubusercontent.com/TDahlberg/images/master/finalrepo.png)
 9. Click the **Branch** button at the top-left of the repository
 10. Type in **gh-pages**, click **Create**
 11. Click **settings** at the top right
 12. Click Branches on the left-hand menu
 13. Change the default branch to **gh-pages** and click Update

 14. Now visit your finished web map link with the following link syntax:
   - http://username.github.io/projectname
     - Note: It may take a few minutes for the page to become active

You'll know your page is live when the repo options show this: 
![Finished published repo](https://raw.githubusercontent.com/TDahlberg/images/master/published.png)

You've just created a fully functional, interactive webmap hosted on the internet for everyone to see, at no cost!

# Handy miscellaneous tools
 * [Import.io](http://import.io)
 * [Census Reporter](http://www.censusreporter.org)