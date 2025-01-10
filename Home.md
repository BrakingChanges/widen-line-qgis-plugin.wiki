# AerodromeUtilities Documentation
Welcome to the AerodromeUtilities documentation, this page includes a quickstart on how to get a basic ground layout made(using FAOR), more specific algorithm pages coming soon!


## Requirements
- [QuickOSM](https://plugins.qgis.org/plugins/QuickOSM/)
- [QGIS](https://www.qgis.org)

## Quickstart: Creating a Ground Layout

### Step 1: Importing OSM Data

#### OSM Fetch Algorithm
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

#### XYZ Tile Creation
After loading and grouping the layers, I recommend you add a google satellite map to assist in more granular editing of polygons, lines and further creation of runway markings. To add google satellite maps, you need to go to the XYZ tiles in the Browser section, you may need to scroll through to get the the XYZ tiles section and, right-click, `New COnnection` which will bring up a form asking for options for XYZ tiles. In QGIS, XYZ tiles are used to render a backdrop easier than downloading a raster image by grabbing map tiles varying in resolution by area of interest drastically reducing load and increasing accuracy(similar method to Google Maps).
![image](https://github.com/user-attachments/assets/60aed9fc-ad45-4bc8-b73b-067efc3bfec3)

Firstly, the connection will ask you for a name, you can use any name to name the XYZ tile connection, it will be name that also shows up on the Layers menu. The second parameter that is the most important is the URL which specifies where to get the tiles, for Google Maps Satellite use (https://www.google.cn/maps/vt?lyrs=s@189&gl=cn&x={x}&y={y}&z={z}). Leave all other parameters as default.

#### Layer Visibility
After creating the XYZ tile connection item, drag it from the menu into the canvas and the google satellite map should show(you might need to reorder the map as it may be over the airport layers by dragging the layer beneath the enclosing aerodrome and outside the group), which will result in a map like this:
![FAOR with Google Map Sat](https://github.com/user-attachments/assets/f1b7c360-90f0-40e9-ba33-5a35def4afac)
Next, disable the enclosing aerodrome layer(by disabling the multopolygons and points layers) as it generally is only useful again during the export step plus it helps to be able to see the underlying satellite imagery for fine editing later on:
![FAOR Enclose Disabled](https://github.com/user-attachments/assets/b3ab7b52-6854-4d12-839f-9752d67fd3f6)
**NOTE: Remember to reenable the multipolygon layer as that will form part of the background of the airport during the export(the expoter will only export the actively selected layers)**

With that, the importation step is complete and the data is ready for editing.

### Step 2: Processing OSM Data

Firstly, delete all point layers, as they are generally not useful because points are only used currently for stand data and text data for now. The only point layer that could be useful is the holding point layer as it can help as a reference for creating text points for the holding points for taxiways/runways as well as creating stopbars. Your QGIS should now look something similar to this:
![Points Removed](https://github.com/user-attachments/assets/1fd7eae9-075c-4ccb-8683-1243eba9f4b6)

As you can see in the image above, the decommissioned runway 09/27 of FAOR has been added to OSM as a polygon, meaning that later taxiways that are created and widened will have to be snapped to that preferably as it reduces chances of unwanted polygons appearing in EuroScope.

We will widen the runways first. In order to widen the runways, we will need a reference runway width that can be obtained from various sources such as the AIP, aerodrome charts etc. According to the [SACAA AIP Aerodromes](https://www.caa.co.za/industry-information/aeronautical-information-aip/)(valid 15th October 2024) `FAOR AD 2.12 Runway Physical Characteristics` all runways are 60 meters in width so there is no need to split the runways individually.

The second step is to open the `Widen Taxiway` algorithm which essentially uses the Buffer tool to widen the taxiways, but with adjustments to the CRS to prevent any glitches:
![Widen Taxiway Tool Selection](https://github.com/user-attachments/assets/56c5e2af-ace9-4f1b-a8d6-653261db6c6a)

Double-clicking this algorithm with the runway line selected(should be named `014_runway_LINE` at this point or similar) will open up the following window:
![Widen Taxiway Window](https://github.com/user-attachments/assets/1a5f1205-0b23-4e84-b43b-e1dd08d5b36f)

A simple description of this algorithm:
- `Input Layer`: The selected layer for widening
- `Buffer Distance`: Desired width of line layer
- `Buffer Cap Style`: The end/beginning of line cap style, for this case we will use square because it's a runway
- `Convert Result to Linestring`: Converts the polygon into an outline of it; only useful for the old exporting method
- `Dissolve Result`: Merge end caps together; Ensure this is enabled

The output file is a path where the algorithm will save the resulting layer, for this case I recommend that you save it to a GeoPackage file and if you haven't at this point I would also recommend that you save the project in the same folder you did the OSM Fetching.

After running the algorithm, you should now have two (almost) perfectly sized runways that will need to be adjusted and fine-tuned:
![FAOR Runways](https://github.com/user-attachments/assets/0d3ff47e-d5f0-49b8-b47f-55e7501a9351)

In order to fine tune the two runways, you can set the opacity in QGIS by right clicking on the layer, `Styles > Edit Symbol` and change the opacity using the opacity slider to any value you like(I recommend using 50% opacity for editing purposes)
![image](https://github.com/user-attachments/assets/bfaa78aa-49d9-46e3-9038-f5c736b2f6a3)

In terms of fine-tuning, we'll first start working on runway 03L/21R by extending the runway to include both paved RESAs by enabling edit mode for that layer by clicking the pencil icon in the toolbar:
![image](https://github.com/user-attachments/assets/57730c58-d12f-4a7b-82a7-d9165010a88a)

The vertices of the runway polygon will show as points which are on the edges(lines) in red. In order to move the vertex to a new location, click on it, drag it to a new location and click to confirm the position. With the vertices all extended click the pencil icon again to exit edit mode, which will prompt you on whether to save the layer. Click "Save" and all your changes will be saved. The runway polygon should now look like this:
![image](https://github.com/user-attachments/assets/87fadae5-2011-4fd7-aeb9-a483e091de2a)

If you see multiple polygons within the runway layer, that means that this layer has several features(for example the RUNWAY layer should have both 03L/21R and 03R/21L). In order to prevent any overlap conflicts that would prevent an export, you can either delete the unnecessary features or snap the vertices together.

#### Deleting Features

##### By Selection
In order to delete features, enable edit mode on the layer you want to delete the feature and use `Select Feature(s)` mode by going to `Edit > Select > Select Features`. If this selection mode is in use, the icon should be surrounded by a rounded square like this:  
![image](https://github.com/user-attachments/assets/1a0519c2-fbb4-423e-bf28-db024c964d14)

While this mode is active and edit mode enabled on the correct layer, drag over the area that contains the feature to be deleted which will be highlighted in yellow upon selection like this:
![image](https://github.com/user-attachments/assets/f8a7992b-071c-4ec3-a7ff-f461cf9ea45e)  

To delete the feature, press the `Delete` key on your keyboard which should give a prompt to confirm deletion to that which you press the `Enter` key or click on `Delete {x} Feature(s)` to delete the selected features. Alternatively, you can click the `Delete Selected` button in the toolbar which will bring up the same prompt.  
![image](https://github.com/user-attachments/assets/aa06de05-ae9c-41cb-9a15-660961156b00)

If you want to deselect all features, you can either press `Ctrl+Shift+A` or go to `Edit > Select > Deselect Features from the Current Active Layer`
After this you can return to the Pan Map tool, by clicking the hand icon in the toolbar:
![image](https://github.com/user-attachments/assets/c59fc356-8a8f-4e74-9f81-5e132739ab0f)

