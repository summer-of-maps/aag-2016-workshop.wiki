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

There's always two ways of editing data in CartoDB -- through SQL or the UI. In the final map, we want to give users the ability to click on a URL for the Airbnb listing. But, there's no URL field in the listings table, so we'll have to create one.

### Add URL to listings

`ALTER TABLE airbnb_listings    
ADD COLUMN url text;`