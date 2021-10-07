**Settings parameters for LipasAPI module.** Note that user can not add LipasAPI settings section without modifying PathRouter.js file, parameters can be changes if PathRouter.js has a route for LipasAPI.js module. Read more about how to modify PathRoute.js https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/PathRouter.js-URL-router

**Example of RSS Feed settings section:**


     {
       "originalName": "LipasAPI.js",
       "nameForVariable": "Luonto",
       "path": "/Ulkoilu-ja-liikunta",
       "module": "LipasAPI",
       "name": "LipasAPI",
       "navBarName": "Ulkoilu ja liikunta",
       "url": null,
       "useIframe": false,
       "key": 13,
       "useMapBox":true,
       "mapBoxSettings":{
        "accessToken":"AccesTokenHere",
        "styleURL":"mapbox://styles/StyleHERE",
        "startLng":24.482,
        "startLat":60.9967,
        "startZoom":7.5
      },
      "settings": {
        "cityCodes": [109],
        "categories": {
          "Ulkoilu ja retkeily": { 
            "typeCodes": [103, 301], 
            "icon": "hiking"
          },
          "Ulkoliikunta ja kentat": {
            "typeCodes": [1110,1120,1130,1140,1150,1160,1170,1180,1310,1320,1330,1340,1350,1360,1370,1380],
            "icon": "directions_run"
          },
          "Luonto ja virkistys": {
            "typeCodes": [101, 102, 104, 106, 107, 108, 109, 110, 111, 112],
            "icon": "park"
          },
          "Uimarannat ja vesiliikunta": {
            "typeCodes": [3110, 3120, 3130, 3210, 3220, 3230, 3240],
            "icon": "pool"
          }
        }
      },
      "requestUrl": "https://kt-cors.azurewebsites.net/lipas.cc.jyu.fi/api/sports-places",
      "pageTitle": "Liikuntapaikat ja virkistyskohteet",
      "dataExpireMinutes":1440,
      "popUpDataNotAvailable":"Valitettavasti paikasta ei ole tietoa saatavilla."
    }

## Parameters
`navBarName` define display name for navigation bar - **mandatory**

`key` is a unique key for module/external-url. (In Setup.js this is a sequential number, key++) - **mandatory**

`originalName` original name of the module, this is used to import module for PathRouter.js - **mandatory**

`nameForVariable` is used to define PathRouter.js route variable name - **mandatory**

`path` URL route path, used in PathRoute.js - **mandatory**

`name` used inside module for fetching settings - **mandatory**

`pageTitle` Used in page title, appears on top of the header image - **Optional**

`useMapBox` true will show map on page and false will show listview

`mapBoxSettings` includes mapbox AccessToken, styleUrl and map starting position (Lat Lang zoom).

`settings` includes

    `cityCodes` city code which is used to fetch places from specific city area. Now supports only one city Code. Find FIN city codes here https://fi.wikipedia.org/wiki/Luettelo_Suomen_kuntanumeroista

    `categories` includes list of categories with typecodes (load xlsx file https://www.jyu.fi/sport/fi/yhteistyo/lipas-liikuntapaikat.fi/rajapinnat-ja-ladattavat-aineistot) and icons.

`requestUrl` is lipasAPI url, add proxy before url if needed. (https://PROXYURL/lipas.cc.jyu.fi/api/sports-places)

`pageTitle` page title, not in use in mapbox view.

`dataExpireMinutes` downloaded lipasAPI data expires after this value. After expire, data is loaded again and stored to DB for later usage

`popUpDataNotAvailable` this is a notification text if lipas place has no information, shown on map popup and listview.