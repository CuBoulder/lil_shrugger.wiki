```
- src
|- config
|- css
|- images
|- js
|- partials
index.html
```
## Src

This directory contains the assets needed to build the application. Other than the site config, routes, and page HTML files, every other file should be placed in this directory. 

- **Config** - Here you can find JS files you'll probably want to configure for your local environment. 
- **CSS** - Like you would think, you put CSS files in here. In the future SASS could be used to compile these into one file.
The CSS files should be semantic in that I can know what CSS they contain by reading the file name. For instance, the "env-dropdown.css" file corresponds to the environment selector located in the navbar. 
- **Images** - Here you would place any images that are needed for the application. 
- **JS** - This folder contains all of the JS that isn't related to site configuration. Each partial will have a corresponding JS file that contains the logic used to generate the partial. 
- **Partials** - These are HTML files that contain parts of a page, e.g. the navbar. Typically, the Vue components will have their templates as partials that are then used in root-level page HTML files. 

## Root-level Files

At the root of the application, we have the HTML files used for navigation. In the future, there will probably only be one HTML file, "index.html", that acts as a front controller and the body of the page would be loaded and swtiched via AJAX. For now, it is simpler just to have a separate HTML file per path/route. 

- **index.html** - Homepage of the app which currently maps to a listing of site records.
- **code.html** - A List of code assets with the ability to update, delete, or add new code assets. 
- **update-sites.html** - A way to query sites for code assets and add/remove packages to the query results. 
- **settings.html** - User credentials for talking to other applications or services. 

Not listed here, but inside "vue-examples.html" are several examples that come from the Vue documentation on how to create different types of components. It is left in the repo for reference, but it will be deleted later when we have a better grasp of how to use Vue. 