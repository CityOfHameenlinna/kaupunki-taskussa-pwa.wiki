# Lipas API module settings

Lipas API - Finnish sports places/Outdoor activities as open data.

With this module PWA can show places in a map (MapBox) or a listview (Listview is not fully implemented and has restrictions)

Read more about Lipas API https://www.lipas.fi/etusivu

If map is used, mapbox account and map style is needed!
Read MapBox https://www.mapbox.com/

Keep in mind that program only checks if answer is Y or y and if user type something else program will automatically assume that user means n (no). Note that typos can be fixed afterwards on settings.json when program ends, so no need for panic if something goes wrong.


## Step by step
When Setup.js ask "include module: LipasAPI (y/n)" answer y and program will start preparing LipasAPI module to project.

"Give the module a name, this will be displayed in the left menu/drawer:" Give a name for module, this name will be shown on left navigation drawer and when user clicks the name LipasAPI will open.

**Step:1** With this step user can load default settings, default settings will show 4 different categories of places on map or a listview. If you answer no setup will continue to configure which places will show on map, note that it is easy to modify default settings at settings.json.
* y -> will generate default settings to settings.json and setup for this module is closed
* n -> will continue setup

**Step:2** Write LipasApi request url:

In this step you must use lipas.cc.jyu.fi/api/sports-places url and add proxy if needed

**Step:3** Set page title:

Title for page, not visible at site when map is used.

**Step:4** Add city code (https://fi.wikipedia.org/wiki/Luettelo_Suomen_kuntanumeroista):

City code for showing only selected city places

**Step:5** Add data expire value in minutes (new data from API will be fetched after expire, else data will be fetched from database. This ensures that the API is not overloaded)

Add time in minutes when data expires, after expire, data is loaded again from Lipas API and stored to DB for later usage.

**Step:6** Add notification text if place does not have a info (e.g. Sorry, no information available.) :

There might be places without information in LipasAPI, you can add notification which is shown if information is empty.

**Step:7.1** Add name for category/collection (e.g. Outdoor activities)

This name will shown below button where to select category/places

**Step:7.2** Add icon (see material icons https://material-ui.com/components/material-icons/ e.g. hiking)

Select an icon which will show on category button.

**Step:7.3** Add typeCode (download typeCodes xlsx file from : https://www.jyu.fi/sport/fi/yhteistyo/lipas-liikuntapaikat.fi/rajapinnat-ja-ladattavat-aineistot):

Add typecode which mean placeID, example: 103 is a Outdoor area, you can add more typecodes at category in next step.

**Step:7.4** Add more typecodes? (y/n)
* y -> goes back to step 7.3
* n -> stop adding typecodes to category

**Step 7.5** Add more categories/collections? (y/n)
* y -> goes back to step 7.1
* n -> stops adding categories

**Step 8** Use MapBox map? (Places will be shown on list if map is not shown) (y/n)
* y -> Show mapbox map in a site and show places on map, setup will ask mapbox settings in next steps
* n -> Will show list view (Note that list view is not fully configured, example, category will only shows 50 places and page is not visually finished)

**Step 8.1** give a MapBox AccessToken

Mapbox needs a Access token to work

**Step 8.2** give a MapBox StyleUrl:

Mapbox needs a Style url to work

**Step 8.3** give a starting longitude (e.g. 24.482)

Starting longitude is where map are located when user opens map

**Step 8.4** give a starting latitude (e.g. 60.9967)

Starting latitude is where map are located when user opens map

**Step 8.5** give a starting Zoom (e.g. 7.5)

How far away zoom is when user opens map. (1 world,6 half Finland, 22 a bench)

END OF MODULE SETUP. Setup goes back to main setup...