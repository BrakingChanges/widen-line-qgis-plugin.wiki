# AerodromeUtilities Documentation
Welcome to the AerodromeUtilities documentation. This is to document all the features concisely and clearly

## Requirements
- [QuickOSM](https://plugins.qgis.org/plugins/QuickOSM/)
- [QGIS](https://www.qgis.org)

## Quickstart: Creating a Ground Layout

### Step 1: Importing OSM Data
To create a ground layout, you need to take all the real-life data of that airport and convert it into polygons, lines and points(to represent stand data and text). In order to do this, the plugin provides a processing algorithm to import data from OSM using the QuickOSM plugin, which can be found in the processing toolbox under the AerodromeUtilities group.  
![Processing Toolbox Fetch OSM Data](https://github.com/user-attachments/assets/97734c77-84f8-4d11-b7ca-ba39b7726c36)  

To use the algorithm, double-click the algorithm to open it's dialog which shows a form-like window to enter all the parameters for the algorithm with the most important being ICAO code and output directory, clicking `Advanced` opens the advanced options for that algorithm(useful for making other plugins that use this algorithm), `Run as Batch Process` allows you to run this algorithm in bulk easily eg over a wide ranger of data, `Run` for running the algorithm and `Close` to cancel out the prompt:
![Fetch OSM Data Dialog](https://github.com/user-attachments/assets/a56f6ef6-fdc0-4960-adf6-aa4f797ba9c0)

For this case, we will fetch the data for [OR Tambo International Airport](https://www.openstreetmap.org/way/27657491) so we will enter it's ICAO code, FAOR into the `ICAO` field. The algorithm will automatically filter all `aeroway` features by the ICAO code FAOR to first find the enclosing aerodrome feature as in OSM definitions for a feature each feature has a general category such as `aeroway` for all aviation-related structures, while a type that specifically defines it such as `aerodrome`. The enclosing aerodrome feature is then used to fetch for 22 features(see documentation for list of all features fetched) as necessary or available within the enclosed aerodrome boundary. These features are then assigned the correct CRS to rectify any errors and are given correct layer order.

The `Automatically Widen Taxiways`, `Automatically Dissolve Taxiways` and `Keep Original Line as Centerline` are all used when the taxiways are at constant width(reference AIP or other sources), which can facilitate the widening of the original taxiway centerline line in OSM(as no taxiway polygons are provided through OSM) to a specified with and defaults to round end caps. In this case, the taxiways at FAOR are at varying widths therefore it doesn't make sense to widen the taxiways only to have to readjust them at a later point.

The `Split Taxiways` and `Split Taxiways Output Directory` options all relate to splitting the different taxiway features in the OSM data by sorting them by the REF field provided in OSM. If the REF field is not available, the split taxiway name will be `TAXIWAY NULL`. The Split Taxiways Output Directory` is a required field specifiy where to save the geopackage files for the split taxiways. For this case, we will split taxiways at a later point due to the flexibility

Lastly, the `Output Directory` field is where all the geopackages from fetching(except split taxiways) will be saved. In this case, I recommend you save it to an easily accessible location such as `{Ground Layout Location}/FAOR`.

Just to note, all output directories cannot be set to temporary directories.

With all the parameters set, the algorithm will fetch the data for FAOR and automatically add them to the Layers section. At this point, you may wish to add an OSM map background or satellite background to confirm the general location is correct and the ICAO is correct and I recommend you grouping the layers together into one group called `FAOR`
![FAOR Loaded](https://github.com/user-attachments/assets/0306ce89-f1f4-452f-aae0-9f2ac434e7f7)

Note: In order to group items within QGIS, use the Group tool after selecting the layers to group:
![Group Layers](https://github.com/user-attachments/assets/cca752ee-985c-4b01-83da-e1c9ac36d502)

After loading and grouping the layers, I recommend you add a google satellite map to assist in more granular editing of polygons, lines and further creation of runway markings. To add google satellite maps, you need to go to the XYZ tiles in the Browser section, you may need to scroll through to get the the XYZ tiles section and, right-click, `New COnnection` which will bring up a form asking for options for XYZ tiles. In QGIS, XYZ tiles are used to render a backdrop easier than downloading a raster image by grabbing map tiles varying in resolution by area of interest drastically reducing load and increasing accuracy(similar method to Google Maps).
![image](https://github.com/user-attachments/assets/60aed9fc-ad45-4bc8-b73b-067efc3bfec3)

Firstly, the connection will ask you for a name, you can use any name to name the XYZ tile connection, it will be name that also shows up on the Layers menu. The second parameter that is the most important is the URL which specifies where to get the tiles, for Google Maps Satellite use (https://www.google.cn/maps/vt?lyrs=s@189&gl=cn&x={x}&y={y}&z={z}). Leave all other parameters as default.

After creating the XYZ tile connection item, drag it from the menu into the canvas and the google satellite map should show(you might need to reorder the map as it may be over the airport layers by dragging the layer beneath the enclosing aerodrome and outside the group), which will result in a map like this:
![FAOR with Google Map Sat](https://github.com/user-attachments/assets/f1b7c360-90f0-40e9-ba33-5a35def4afac)
Next, disable the enclosing aerodrome layer(by disabling the multopolygons and points layers) as it generally is only useful again during the export step plus it helps to be able to see the underlying satellite imagery for fine editing later on:
![FAOR Enclose Disabled](https://github.com/user-attachments/assets/b3ab7b52-6854-4d12-839f-9752d67fd3f6)
**NOTE: Remember to reenable the multipolygon layer as that will form part of the background of the airport during the export(the expoter will only export the actively selected layers)**

With that, the importation step is complete and the data is ready for editing.




