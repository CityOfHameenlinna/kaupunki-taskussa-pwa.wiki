**Settings parameters for external urls.**
_Note that user can add external link without running Setup.js program by just adding new setting section with necessary parameters._


**Example of external url settings section:**

      {
        "url": "https://waltti.fi/kaupungit/hameenlinna/",
        "navBarName": "Bussin mobiililippu",
        "key": 2,
        "market_links": {
          "ios_link": "itms-apps://apps.apple.com/fi/app/waltti-mobiili/id1467878273?l=fi",
          "android_link": "market://details?id=waltti.com.mobiili"
        },
        "useIframe": false
      },

**Parameter**: 

`url` define where user will be redirected - **mandatory**

`navBarName` define display name for navigation bar - **mandatory**

`key` is a unique key for module/external-url. (In Setup.js this is a sequential number, key++) - **mandatory**

`market_links` if external url has a mobile app, user can determinate market links to redirect user to download mobile app instead going to website - **optional**

`useIframe` user can determinate should external url open in Iframe - **optional**

