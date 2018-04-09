```
- src
|- components
|-- sub-components
|- js
|- pages
|- router
|- store
App.vue
main.js
```
## Src

This directory contains the assets needed to build the application. Other than the Webpack configuration and testing setup all files should be placed in the `src` directory. Components are grouped into distinct directories when it makes sense to do so. For example, there is a "Row" directory with all of the components relating to rows in the DataTable component.

- **Components** - Here you can find all of the components that are used to make up the Pages. Each `.vue` file has the CSS and JS contained alongside the template.
- **JS** - These files can be seen as services that the Vue components interact with. External requests, downloading of reports, formatting dates, and an event bus are some of the things you'll find in this directory.
- **Pages** - Each "page" corresponds to a route in the application. The page Vue instance should contain configuration and methods specific to each route that need to be passed down to child components. Truthfully, a lot of the configuration can go into the store.
- **Router** - This folder contains the logic needed to make the router work. It simply matches routes to components.
- **Store** - The store will be split up into several modules relating to each "Page", but it contains all state that needed to be shared across the application.
- **App.vue** - This file is the main top-level Vue component that is injected into the main Vue instance. You will see common components and plugins registered in this file.
- **main.js** - This file creates the main Vue instance and injects the component `App.vue` into that instance.

## Root-level Files

At the root of the application, we have folders for configuration, the build steps, the tests, and a bunch of dotfiles to help with linting and CI tools.

- **build** - Contains the necessary config to run the build commands and setup the Webpack server, e.g. `npm run build` and `npm run dev`
- **config** - Contains configuration needed for each environment, e.g. dev vs. prod.
- **dist** - This is the directory that accepts build files. It provides the `index.html` entry file used to start up the app when not using the Webpack server.
- **node_modules** - This directory will be created on `npm install` but is never checked into the repository.
- **static** - I'm not entirely sure what goes in here, but I assume it is static assets you'd want to be put into the "dist" folder.
- **test** - Contains configuration and tests run via Karma + Nightwatch.js.
- **dotfiles** - Files that need to exist at the root of the project.
- **other** There are files like "index.html" and "package.json" that also live at the root of the project. 
