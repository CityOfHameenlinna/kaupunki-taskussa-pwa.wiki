# RSS Feed module settings
If user wants to use RSS Feed module, this guide will help understand what settings module has and how to use them.

Keep in mind that program only checks if answer is Y or y and if user type something else program will automatically assume that user means n (no).
_Note that typos can be fixed afterwards on settings.json when program ends, so no need for panic if something goes wrong._


## Step by step

When Setup.js ask "include module: RSSFeed (y/n)" answer **y** and program will start preparing Rss feed module to project.

"Give the module a name, this will be displayed in the left menu/drawer:" Give a name for module, this name will be shown on left navigation drawer and when user clicks the name Rss feed module will open.

**Step:1** 
With this step user can load default settings, default settings will show two different Hämeenlinna city news feed. If you answer no setup will continue to configure paths where to fetch RSS feeds.

**Step:2** 
Title for RSS Feed, This will show on top of the RSS feed page. RSS feed items list will appear below this title.

**Step:3** 
Generate separate tabs/buttons for each feeds? (y/n) 

In this step user can determinate should RSS feed page only show one list of all fetched RSS feed items or generate separated buttons for each feed.
* y -> will generate separate buttons
* n -> will combine all feeds to one list

**Step:4**
How many RSS feed items are displayed on page

In this step user can determinate how many posts/items is in list. List will shown on RSS feed page under the Step 2 determined title.

**Step:5**
Use proxy? 

Proxy is for CORS errors, in dev testing user can use https://cors-anywhere.herokuapp.com/ but it might get slow or block access if too many request in time period. If proxy is not used make sure that RSS Feed source allows PWA domain requests.
* y ->  Write proxy address. URL needs to be absolute url e.g. https://cors-anywhere.herokuapp.com/ (last / character might be needed)
* n -> ignores proxy

**Step:6**

* Type absolute URL where to fetch RSS Feed e.g. http://news.yahoo.com/rss/
* Type name for the feeds e.g. Yahoo news (This name will appear on feed select button/tab)

**Step:7** Do you want to load default settings for this RSS feed? (You can modify settings after this program at settings.json file) (y/n)

This step saves default settings on RSS feed determined before if user answer y

* y -> program will save default settings and jump to **Step:25**
* n -> program continues to advanced feed settings

**Step:8**

In this step terminal will print first item/post from RSS feed and user has to determinate which key user wants to show on Post Header/title. Usually key is title. User can determinate keys only with text content, lists or objects are not allowed. Write key name for terminal.

**Step:9**

Look at the RSS feed on terminal and find key for post/item content (This will be shown when user clicks post title and collapsible item opens). Usually key is description. User can determinate keys only with text content, lists or objects are not allowed. If there is no description you can leave this empty.

**Step:10**

Look at the RSS feed on terminal and find key for post/item published date (This will be shown next to post title). Usually key is 'published'. User can determinate keys only with valid js datetime object. If there is no datetime key, RSS Feed module cannot work properly.

**Step:11** Define external url from post and show link after post content text? (usually link redirects to the original post) (y/n)

User can add link to original post, link will be added after post content (e.g. Read more LINK)

* y -> 
1. Look at the RSS feed on terminal and find key for link, write key to terminal
2. Write link text/description (e.g. Read more)
* n -> Will not add link after post content

**Step:12** Show button after list of RSS feeds (this will redirect to external page) (y/n)

Add button after post list which will redirect to site where user can read all RSS posts

* y -> Add URL to external page
1. Write button text (e.g Read all news)
* n -> do not create button

**Step:13** Is feed content html format? (y/n) 

If content is in HTML format parse it for human readable format

* y-> parse HTML to human readable format
* n-> do not parse

**Step:14** Do you want to modify content, remove or replace certain words? Spit text after? (y/n) 

Answer y if need for content manipulation
* y -> continue to step 15
* n -> jump to step 19

**Step:15** Do you want to replace certain sentences, words or characters? (y/n)

Note that sentences or characters are replaceable also.

* y -> Replace
1. Replace this word
2. With this word
3. Replace more word? (y/n)
* n -> skip this

**Step:16** Do you want to split text after character count? (y/n)
* y -> Wrote count, after this count content is cut off.
* n -> skip this step

**Step:17** Do you want to split text after or before certain word or character? (y/n)

1. Split text **after** a word/sentence/character  
* Wrote word/sentence/character
* leave empty to skip
2. Split text **before** a word/sentence/character
* Wrote word/sentence/character
* leave empty to skip

**Step:18** If you split text after certain character count you might want to add character to the end of content text (leave empty if end text is not needed, e.g. ... ):

In this step user can add text after post content.

**Step:19** Show icons on RSS feed view? (y/n)

User can use RSS Feed tags to determinate icons for each posts (e.g. if tag is 'warning' icon can be warning sign) or determine just a default icon for RSS Feed source.
* y -> continue to next step
* n -> jump to step 25

**Step:20** Do you want to show default icon for all post? this icon is displayed if tag does not match any defined tags (y/n)

Default icon will be added if any configured tags does not match, tags will be configured on step 23. This ensures that post has always some icon.
* y -> Define default icon, see material icons https://material-ui.com/components/material-icons/ and pickup item name for this step. 
1. Define color
* n -> skip to next step

**Step:21** Do you want to show only one icon per RSS feed? (this will only show first tag match or default icon if there 
is no match and default icon is set to true)
* y -> show only one icon per post
* n -> allow show multiple icons per post

**Step:22** (If you don't want to define this container, leave empty and press enter)
Look at the RSS feed above and locate container which define icon tags (e.g. categories)

In this step, user must search object that contains tags which define icons. Usually RSS feed has categories container with list of key value pairs. Wrote container name in terminal.
_If there is no tags container, you can skip this step by leaving input empty and pressing enter and then answering y to the next question_

**Step:23** Define which RSS feed tags has a icon?

* y -> See above RSS feed categories and locate key identifier (key value pair) which define icon image name (usually key is 
a 'name')
Write key name here:

When user answer y, program will print all tags from fetched feeds/posts and user needs to configure key from key value pair item, usually key is "name" and value is feeds/posts tag/identifier. 

e.g. from key value pair list: 
[
  { name: 'Häiriötiedotteet' },
  { name: 'Tiedotteet' },
  { name: 'ajanvaraus' }
]

* user input -> if key name is accessible, program will print all tags from feeds/posts. Then user can pick name from list and define icon for that tag.
1. Search https://material-ui.com/components/material-icons/ icons and define icon (e.g. warning or info_outline)
2. Set color for this icon (e.g.#f77952 or red blue etc.)
3. Define more icons (y/n) -> skip or start new icon definition


* n -> skip this step and user can configure tags on settings.json 

(e.g. 
"iconDefinedTags": [
  {
    "tagName": "News",
    "icon": "info_outline",
    "color": "#007bff"
  },
{
    "tagName": "Error",
    "icon": "Warning",
    "color": "red"
  },
]
)

**Step:24** Modify icons styles? (icon size, icon position etc.) (y/n)

In this step you can modify icon placement and style. Styles are Html styles.
* y -> 
1. Icon size in pixels (html font-size), (remember to define px, large or %)
2. Icon marigin (html margin Top Right Bottom Left) e.g. -22px 0px 0px -22px
3. html display e.g inline-table, block etc.
4. html position e.g relative, absolute etc.
5. html text-align e.g left right etc.
6. html width e.g. auto 10% 50px etc.
* n -> will load default values:
"iconSizePx": "24px",
"iconMargin": "0",
"iconDisplayType": "inline-table",
"iconPosition": "relative",
"iconTextAlign": "left",
"iconWidth": "auto"

**Step:25** add more urls? (y/n)
* y -> continues to next step
* n -> ends Rss settings and returns main program to configure more modules

**Step:26** Add rss feed absolute url
Write next rss feed url
1. Add name for feed tab/button e.g. News
2. Adding url, are you sure (y/n) 
* y -> continues 
* n-> goes back to step 25
3. Do you want to use previous settings for this feed source? (y/n) 
* y -> will load previous feed settings. 
* n-> will jump to step 7






