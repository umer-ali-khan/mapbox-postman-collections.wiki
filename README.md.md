# Mapbox-Postman-collections

Compiled and developed by Umar Ali Khan in cooperation with MapBox

This collection was produced in collaboration with Mapbox on 07-Aug-2018.

This repository holds a series of postman collections demonstrating a variety of use cases for all of the [MapBox Maps APIs](https://www.mapbox.com/api-documentation/).

These examples have been created for use with the Postman utility. Postman is a testing framework for REST APIs. The tool can be downloaded from www.getpostman.com.

To import the collection, first clone this repository, then open the Postman utility and select the Import option. Select the Folder tab from the dialog and drag and drop the cloned repository folder into the target.

The collections contained in this repository are organized under this scheme:

# [REST APIs](#rest-apis)
1. ## [Maps](#maps-1)
2. ## [Styles](#styles-1)
3. ## [Static](#static-1)
4. ## [Uploads](#uploads-1)
5. ## [Datasets]
6. ## [Tilequery]
7. ## [Tilesets]
8. ## [Geocoding]
9. ## [Directions]
10. ## [Map Matching]
11. ## [Matrix]
12. ## [Optimization]
13. ## [Tokens]
14. ## [Analytics]



# REST APIs
The Mapbox web services APIs allow for programmatic access to Mapbox tools and services. Use these APIs to retrieve information about your account, upload and change resources, and use core Mapbox tools, like geocoding and directions.

## Maps
The Mapbox Maps API supports reading raster tilesets, vector tilesets, and Mapbox Editor project features. Tilesets can be retrieved as images, TileJSON, or HTML slippy maps for embedding. Mapbox Editor project features can be retrieved as GeoJSON or KML.

1. ###  **Retrieve tiles** - Returns a image tile, vector tile, or UTFGrid in the specified format.
2. ###  **Retrieve an HTML slippy map** - Returns an HTML slippy map for sharing or embedding.
3. ###  **Retrieve features from Mapbox Editor projects** - Retrieve vector features from Mapbox Editor projects as GeoJSON or KML. GeoJSON returns a FeatureCollection with features that conform to the simplestyle-spec
4. ###  **Retrieve TileJSON metadata** - Returns TileJSON metadata for a tileset. This is an object that describes a map's resources, like tiles, markers, and UTFGrid, as well as its name, description, and centerpoint.
5. ### **Retrieve a standalone marker** - Request a single marker? image without any background map.

[MAPS End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJda)                      
[MAPS API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Maps.postman_collection.json)


## Styles
The Mapbox Styles API lets you read and change map styles, fonts, and images. This API is the basis for Mapbox Studio, our cartography software.

1. ###  **List Styles** - Retrieve a list of styles for an account. This endpoint does not return full styles, but returns style metadata.
2. ###  **Create a style** - Creates a style in your account.
3. ###  **Update a Style** - Updates an existing style in your account with new content.
4. ###  **Delete a Style** - Deletes a style. All sprites that belong to this style will also be deleted, and the style will no longer be available.
5. ### **Retrieve font glyph ranges** - Glyph ranges are usually not of interest unless you're building a map renderer, but this is the endpoint where you can access them.
6. ### **Retrieve a sprite image or JSON** - Retrieves a sprite image or JSON document.
7. ### **Add new image to sprite** - Adds a new image to an existing sprite.
8. ### **Delete image from sprite** - Deletes an image from an existing sprite.
9. ### **Embed a Style** - Request embeddable HTML suitable for fullscreen map displays or for inserting into blog posts and articles as <iframe> content.

[STYLES End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJhv)                      
[STYLES API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Styles.postman_collection.json)


## Static
The Mapbox Static API returns static maps and raster tiles from styles in the Mapbox Style Specification. See the Static (Classic) API documentation.

Static maps are standalone images that can be displayed on web and mobile devices without the aid of a mapping library or API. They look like an embedded map without interactivity or controls.

1. ###  **Retrieve a static map from a style** - In contrast to the legacy Static API, this API supports pitch, bearing, and decimal zoom levels.
2. ###  **Retrieve raster tiles from styles** - Retrieve 512x512 or 256x256 pixel raster tiles from a Mapbox Studio style.
3. ###  **Retrieve a map's WMTS document** - Mapbox supports access via the WMTS standard, which lets you use maps with desktop and online GIS software like ArcMap and QGIS.

[STATIC End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJhy)                      
[STATIC API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Static.postman_collection.json)

## Uploads
The Mapbox Uploads API transforms geographic data into tilesets that can be used with maps and geographic applications. Given a wide variety of geospatial formats, it normalizes projections and generates tiles at multiple zoom levels to make data viewable on the web.

The upload workflow begins with a file and ends with a tileset?, or if you have invalid data, an error.

1. ###  **Retrieve S3 credentials** - Mapbox provides an Amazon S3 bucket to stage your file while your upload is processed. Uploads must be staged in this bucket before being uploaded to your Mapbox account. You can retrieve temporary credentials from this endpoint.
2. ###  **Create an upload** - Once you've used the temporary S3 credentials to transfer your file to Mapbox's staging bucket, you can trigger the generation of a tileset given the file's URL and a destination tileset ID.
3. ###  **Retrieve upload status** - Upload processing is fast but not immediate. Once an upload is created, you can track its status. Uploads have a progress property that will start at 0 and end at 1 when an upload is complete. If there's an error processing an upload, the error property will include an error message.
4. ###  **Retrieve recent upload statuses** - You can retrieve multiple upload statuses at the same time, sorted by the most recently created. This request returns the same information as individual upload status, but for all recent uploads. The list is limited to 1MB of JSON.
5. ###  **Remove an upload** - Remove a completed upload status from the upload listing.

[UPLOADS End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJi1)                      
[UPLOADS API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Uploads.postman_collection.json)

## Datasets
A dataset is an editable collection of GeoJSON features. The Datasets API offers persistent storage for custom geographic data and supports reading, creating, updating, and removing features. The goal of this API is to let you manage your geodata using Mapbox. To serve this data at scale, convert your dataset? into a tileset? using the Uploads API.

1. ###  **List datasets** - List datasets
2. ###  **Create dataset** - Creates a new, empty dataset
3. ###  **Retrieve a dataset** - Retrieve a dataset
4. ###  **Update a dataset** - Update a dataset
5. ###  **Delete a dataset** - Deletes a dataset, including all features it contains.
6. ###  **List features** - List features in a dataset?. The response body will be a GeoJSON FeatureCollection.
7. ###  **Insert or update a feature** - Inserts or updates a feature in a dataset. If there's already a feature with the given ID in the dataset, it will be replaced. If there isn't a feature with that ID, a new feature is created.
8. ###  **Retrieve a feature** - Retrieves a feature in a dataset.
9. ###  **Delete a feature** - Removes a feature from a dataset.

[DATASET End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJnL)                      
[DATASET API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Datasets.postman_collection.json)

## Tilequery
The Mapbox Tilequery API allows you to retrieve data about specific features from a vector tileset?, based on a given latitude and longitude?. With the Tilequery API, you can:

. Query for features within a given radius
. Do point in polygon queries
. Query multiple composited layers

1. ###  **Retrieve features from vector tiles** - The URL parameters for a request to the Mapbox Tilequery API are the map_id being queried and the specified {longitude}, {latitude} pair.

[TILEQUERY End Points - RUN IN POSTMAN](https://documenter.getpostman.com/view/5039671/RWTmvJnM)                      
[TILEQUERY API Endpoints Collection - Download](https://github.com/umer-ali-khan/mapbox-postman-collections/blob/master/MapBox%20-%20Tilequery.postman_collection.json)