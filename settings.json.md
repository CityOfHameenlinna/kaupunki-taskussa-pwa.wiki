**settings.json is responsible for project and module settings.** 
When Setup program has initialize settings.json user can manually change settings in settings.json file.

settings.json includes key value pairs for all modules and external urls.

Example for settings.json

    "settings": [
       //*External url settings->
       {
        "url": "https://waltti.fi/kaupungit/hameenlinna/",
        "navBarName": "Bussin mobiililippu",
        "key": 1,
        "market_links": {
          "ios_link": "itms-apps://apps.apple.com/fi/app/waltti-mobiili/id1467878273?l=fi",
          "android_link": "market://details?id=waltti.com.mobiili"
        }
      },
      //*Basic Module settings ->
      {
        "key": 2,
        "originalName": "Kirjastokortti_module.js",
        "nameForVariable": "Kirjastokorttimodule",
        "path": "/Kirjastokortti",
        "module": "kirjastokorttimodule",
        "name": "Kirjastokortti",
        "navBarName": "Kirjastokortti",
        "url": null,
        "useIframe": false
      },
      //*LinkedEvents module settings ->
      {
        "key": 3,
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
      //*RSS Feed module settings ->
      {
        "key": 4,
        "originalName": "RSSFeed.js",
        "nameForVariable": "RSSFeed",
        "path": "/RSSFeed",
        "module": "rssfeed",
        "name": "RSSFeed",
        "navBarName": "Tiedotteet",
        "url": null,
        "useIframe": false,
        "pageTitle": "Tiedotteet",
        "showFeedsCount": 15,
        "combineFeeds": true,
        "feedUrls": [
          {
            "id": "url-1",
            "name": "Tiedotteet",
            "url": "www.hameenlinna.fi/tiedotteet/feed/",
            "absoluteUrl": "https://www.hameenlinna.fi/tiedotteet/feed/",
            "proxy": "https://kt-cors.azurewebsites.net/"
          }
        ],
        "https://kt-cors.azurewebsites.net/www.hameenlinna.fi/tiedotteet/feed/": {
          "feedContentContainer": "description",
          "isContentHtmlFormat": true,
          "feedPublishedDateContainer": "published",
          "feedTitleContainer": "title",
          "linkDescription": "Lue lisää: ",
          "linkContainer": "id",
          "showLink": false,
          "modifyContent": true,
          "replaceWords": [
            {
              "replace": "The post",
              "with": "Lue lisää: "
            }
          ],
          "splitTextAfter": "",
          "splitTextBefore": "appeared first on",
          "splitTextAfterCount": 0,
          "addEndTag": "</p>",
          "showMoreLink": {
            "href": "https://www.hameenlinna.fi/tiedotteet/",
            "name": "Kaikki tiedotteet",
            "isShowing": true
          },
          "iconSettings": {
            "showIcons": true,
            "showOnlyOneIcon": true,
            "iconTagContainerName": "categories",
            "iconTagName": "name",
            "iconDefinedTags": [
              {
                "tagName": "Tiedotteet",
                "icon": "info_outline",
                "color": "#007bff"
              }
            ],
            "showDefaultIcon": true,
            "iconDefault": "info_outline",
            "iconColorDefault": "#007bff",
            "iconSizePx": "24px",
            "iconMargin": "0",
            "iconDisplayType": "inline-table",
            "iconPosition": "relative",
            "iconTextAlign": "left",
            "iconWidth": "auto"
          }
        }
      }
     ]


Every setting section has a `navBarName` parameter which determinate display name for navigation bar.

External urls has a `url` parameter which determinate where url should be redirected.


Modules has a `originalName` `nameForVariable` `path` `name` parameters which is used to make PathRoute.js configuration.


External urls settings can be found here:
https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/settings.json---External-URLs

RSS feed settings can be found here:
https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/settings.json-RSSFeed

LinkedEvents settings can be found here:
https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/settings.json-LinkedEvents
