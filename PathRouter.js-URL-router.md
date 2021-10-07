**PathRouter.js is responsible for keeping UI in sync with URL.** Pathing is important, because without it app does not know which module is currently visible on view.

PathRouter.js is created at Setup.js when all modules is configured. If user add modules manually at settings.json, importing modules and routes in PathRouter.js is needed.

**Example of PathRouter.js**

    //Generated from Setup.js - 2021-03-03T15:14:34.327Z (UTC) 
    import React from "react" ; 
    import { 
      Switch, 
        BrowserRouter as Router,
        Route,
        HashRouter,
      } from "react-router-dom";
    import App from "./App";
    import ErrorMsg from "./PathRouteErrorMsg";

    import Kirjastokorttimodule from "../modules/Kirjastokortti_module.js";
    import LinkedEvents from "../modules/LinkedEvents.js";
    import RSSFeed from "../modules/RSSFeed.js";
    import Tietoasovelluksestamodule from "../modules/Tietoa-sovelluksesta_module.js";
    export default function AppRouter() {
        return (
          <HashRouter>
            <Switch>
              <Route exact path="/" component={App} />
               <Route path="/Kirjastokortti" component ={Kirjastokorttimodule}/>
               <Route path="/LinkedEvents" component ={LinkedEvents}/>
               <Route path="/RSSFeed" component ={RSSFeed}/>
               <Route path="/Tietoasovelluksesta" component ={Tietoasovelluksestamodule}/>
              <Route path="/:id">
                <ErrorMsg errorCode = "404" msgTitle = "Error" msgContent="Hupsista. Jotain meni vikaan!" msgErrorTop="Osoitetta: " msgErrorBottom="ei 
    löydy"/>
              </Route>
            </Switch>
          </HashRouter>
        );
      }

**Importing module in PahtRouter**

First make sure that module is configured in settings.json, navigation bar will use settings for creating button to the page

Example of module settings:

       {
            "key": 12,
            "originalName": "Tietoa-sovelluksesta_module.js",
            "nameForVariable": "Tietoasovelluksestamodule",
            "path": "/Tietoasovelluksesta",
            "module": "tietoa-sovelluksestamodule",
            "name": "Tietoasovelluksesta",
            "navBarName": "Tietoa sovelluksesta",
            "url": null,
            "useIframe": false
       }, 

Then import module to PathRouter with `import (nameForVariable from settings.json example: Tietoasovelluksestamodule) from (module path, example: "../modules/Tietoa-sovelluksesta_module.js";)`

example: `import Tietoasovelluksestamodule from "../modules/Tietoa-sovelluksesta_module.js";`

Then add `<Route path>` to `<HasRouter>` with `<Route path=(path from settings.json example"/Tietoasovelluksesta") component =(has to be same as import name example {Tietoasovelluksestamodule}/>)`

example: `<Route path="/Tietoasovelluksesta" component ={Tietoasovelluksestamodule}/>`

When user clicks navBarName at navigation bar user is pointed to www.appdomain.com/#/*settings.path* (in this example case: /#/Tietoasovelluksesta)

