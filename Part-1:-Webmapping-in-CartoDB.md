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
