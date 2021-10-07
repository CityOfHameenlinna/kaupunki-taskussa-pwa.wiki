**Settings parameters for LinkedEvents module.**
_Note that user can not add LinkedEvents settings section without modifying PathRouter.js file, parameters can be changes if PathRouter.js has a route for LinkedEvents.js module. Read more about how to modify PathRoute.js https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/PathRouter.js-URL-router_



**Example of LinkedEvents settings section:**

      {
      "key": 9,
      "originalName": "LinkedEvents.js",
      "nameForVariable": "LinkedEvents",
      "path": "/LinkedEvents",
      "module": "linkedevents",
      "name": "LinkedEvents",
      "navBarName": "Tapahtumat",
      "url": null,
      "useIframe": false,
      "showEventsCount": "20",
      "filters": {
        "includeAddressLocality": true,
        "includeFilterBar": true,
        "includePostalCodeFilter": true,
        "includeKeywordFilter": true,
        "includeTextFilter": true,
        "includeTimeFilter": true,
        "locality": "Hämeenlinna"
      },
      "apiURL": "https://api.hameevents.fi/v1/event/"
    },

**Parameter**: 

`navBarName` define display name for navigation bar - **mandatory**

`key` is a unique key for module/external-url. (In Setup.js this is a sequential number, key++) - **mandatory**

`originalName` original name of the module, this is used to import module for PathRouter.js - **mandatory**

`nameForVariable` is used to define PathRouter.js route variable name - **mandatory**

`path` URL route path, used in PathRoute.js - **mandatory**

`name` used inside module for fetching settings - **mandatory**

`pageTitle` Used in page title, appears on top of the header image - **Optional**

`showEventsCount` how many events is shown on a list, note that API may return only certain amount of event items. - **mandatory**

`apiURL` defines the URL from where the event data is fetched. - **mandatory**

`filters{}` filters object contains definitions for which filters to use  - **mandatory**
> `includeAddressLocality` set to true if your LinkedEvents installation has address_locality_fi filter param. Default LinkedEvents does not include this. - **mandatory**

> `includeFilterBar` set to true if you want to include a filter bar for user - **mandatory**

> `includePostalCodeFilter` set to true if your LinkedEvents installation has postal_code filter param. Default LinkedEvents does not include this. - **mandatory**

> `includeKeywordFilter` set to true if you want to include keyword filter available for user. Set the used keywords in LinkedEvents module constructor method. - **mandatory**

> `includeTextFilter` set to true if you want to include a text filter available for user. - **mandatory**

> `includeTimeFilter` set to true if you want to include a start/end time filter available for user. - **mandatory**

> `locality` set the value to the locality from which you want to limit the event locations. E.g. "Hämeenlinna". Use together with includeAddressLocality.


note that when project is running (npm start) and settings.json has been modified and saved, browser should view latest changes if there is no errors (browser refresh may be needed).

