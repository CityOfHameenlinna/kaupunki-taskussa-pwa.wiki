**Settings parameters for RSS Feed module.**
_Note that user can not add RSS Feed settings section without modifying PathRouter.js file, parameters can be changes if PathRouter.js has a route for RSSFeed.js module. Read more about how to modify PathRoute.js https://github.com/hamk-uas/kaupunki-taskussa-pwa/wiki/PathRouter.js-URL-router_



**Example of RSS Feed settings section:**

      {
        "key": 11,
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
          },
          {
            "id": "url-2",
            "name": "Häiriötiedotteet",
            "url": "www.hameenlinna.fi/hairiotiedotteet/feed/",
            "absoluteUrl": "https://www.hameenlinna.fi/hairiotiedotteet/feed/",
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
        },
        "https://kt-cors.azurewebsites.net/www.hameenlinna.fi/hairiotiedotteet/feed/": {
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
                "tagName": "Häiriötiedotteet",
                "icon": "warning",
                "color": "#f77952"
              }
            ],
            "showDefaultIcon": true,
            "iconDefault": "warning",
            "iconColorDefault": "#f77952",
            "iconSizePx": "24px",
            "iconMargin": "0",
            "iconDisplayType": "inline-table",
            "iconPosition": "relative",
            "iconTextAlign": "left",
            "iconWidth": "auto"
          }
        }
      },

**Parameter**: 

`navBarName` define display name for navigation bar - **mandatory**

`key` is a unique key for module/external-url. (In Setup.js this is a sequential number, key++) - **mandatory**

`originalName` original name of the module, this is used to import module for PathRouter.js - **mandatory**

`nameForVariable` is used to define PathRouter.js route variable name - **mandatory**

`path` URL route path, used in PathRoute.js - **mandatory**

`name` used inside module for fetching settings - **mandatory**

`pageTitle` Used in page title, appears on top of the header image - **Optional**

`showFeedsCount` how many feeds/post is showing on a list, note that RSS may return only certain amount of feed items. - **mandatory**

`combineFeeds` defines is RSS feeds from different urls  combined to one list, if this is defined as false, module will create separate buttons for each RSS urls - **mandatory**

`feedUrls[]` feedUrls is a list which contains RSS urls where module fetch feed items  - **mandatory**
> `id` unique id for url object

> `name` name for feed, this will appear on button if combineFeeds is false

> `url` url where rss feed items is fetched 

> `absoluteUrl` url in absolute format (https/http)

> `proxy` proxy if it is configured (can be empty if not used)

`ID that constructs from feedUrls proxy+url` (example: https://kt-cors.azurewebsites.net/www.hameenlinna.fi/hairiotiedotteet/feed/) this contains settings for current ID

> `feedContentContainer` in this param user needs to find RSS feeds key value pair which contains wanted content, content will appear on feed/post dropdown when user clicks the item title. Usually key is `description` or `content`

> `isContentHtmlFormat` if content of RSS feed is in a html format, this option will parse html to readable format (options true/false)

> `feedTitleContainer` in this param user needs to find RSS feeds key value pair which contains wanted title, title will appear on feed/post list, title is clickable and when clicked dropdown will show content (feedContentContainer). Usually key is a `title`

> `linkContainer` if user wants to add link to orginal feed/post, module needs link container key from RSS feed. Link container can be array or key value pair. Usually key is `id` or `links`. Note if key points to a list, module will pick first item from list and show it after feed/post content text.

> `linkDescription` is for text before link, example "link to original post: "

> `showLink` true/false, false will not show link after each feed/post

> `modifyContent` true/false, if true params `replaceWords[]` `splitTextAfter` `splitTextBefore` `splitTextAfterCount` `addEndTag` will affect the module

> `replaceWords[]` User can modify feed/post content with replaceWords list, note that several objects can be determined

>> `replace` replace this word in content text

>> `with` replace with this word

> `iconSettings` object contains settings for feed/post item icon

> `showIcons` do icon appear on feed/post (true/false)

> `showOnlyOneIcon` show only one icon per feed/post (true/false)

> `iconTagContainerName` Rss feed key value pair for icon tags if RSS feed has any. Key might be categories or tags etc. RSS feed can be opened in browser, this might help to find right key for this parameter.

> `iconTagName` iconTagContainer key determinate list of objects that has key value pairs, in this param user has to determinate key for name, usually key is `name` (e.g. from key value pair list: [ { name: 'News' }, { name: 'Errors' }, { name: 'Notes' } ]=

> `iconDefinedTags[]` is a list of defined icons for certain tag (e.g. "iconDefinedTags": [ { "tagName": "News", "icon": "info_outline", "color": "#007bff" }, { "tagName": "Error", "icon": "Warning", "color": "red" }, ] )

>> `tagName` tag name example news or warning

>> `icon` icon for tag name (module uses material-ui icons), search icons from from https://material-ui.com/components/material-icons/ example `info_outline`

>> `color` icon color example `red` or `#007bff`

> `showDefaultIcon` true/false if true default icon will appear on feed/post

> `iconDefault` default icon name from material-ui icons, example Announcement

> `iconColorDefault` default icon color, example: #007bff

> `iconSizePx` icon size in pixels, example: 14px

> `iconMargin` margin for icon container, example: -22px 0px 0px -22px or auto or 0

> `iconDisplayType` html display, example: inline-table, block etc. 

> `iconPosition` html position, example: relative, absolute etc.

> `iconTextAlign` html text-align, example: left right etc.

> `iconWidth` html width, example: auto 10% 50px etc.

for more icon placement choices, user can modify icon container (.CollapsibleIconContainer) in css (src\css\rss\Rss.module.scss)

note that when project is running (npm start) and settings.json has been modified and saved, browser should view latest changes if there is no errors (browser refresh may be needed).

