# LinkedEvents module settings
If user wants to use LinkedEvents module, this guide will help understand what settings module has and how to use them.

Keep in mind that program only checks if answer is Y or y and if user type something else program will automatically assume that user means n (no).
_Note that typos can be fixed afterwards on settings.json when program ends, so no need for panic if something goes wrong._


## Step by step

When Setup.js ask "include module: LinkedEvents (y/n)" answer **y** and program will start preparing events module to project.

"Give the module a name, this will be displayed in the left menu/drawer:" Give a name for module, this name will be shown on left navigation drawer and when user clicks the name, events module will open.

**Step:1** 
With this step user can load default settings, default settings is based on the default LinkedEvents installation. **Remember to add your API url to the settings**. If you answer no setup will continue to configure paths where to fetch events.

**Step:2** 
How many event items are fetched with a single query. Default is 20.

**Step:3** 
Include a filter bar for the user? (y/n) 

**Step:4**
Include a address_locality filter? Used value in queries is address_locality_fi. Not included in default LinkedEvents installation (y/n) 

**Step:5**
If address_locality is used, add the locality to use. E.g. Hämeenlinna

**Step:6**

Include a postal_code filter? Not included in default LinkedEvents installation (y/n) 

**Step:7** 

Include a keyword filter? (y/n)

**Step:8**

Include a text filter? (y/n) 

**Step:9**

Include a start/end time filter? (y/n) 








