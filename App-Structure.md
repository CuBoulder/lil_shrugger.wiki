The app takes its structure from https://cli.vuejs.org/.

```
- src
|- assets
|- components
|- services
|- views
App.vue
main.ts
registerServiceWorker.ts
router.ts
store.ts
*.d.ts
```
## Src

This directory contains the assets needed to build the application. Other than configuration files, things placed in the `public` directory (favicon, robots.txt, index.html, etc), and tests all files should be placed in the `src` directory.

- **Assets** - Assets can be images you would use...yeah, nothing is used in there ATM and only the logo from the initial `vue-cli` setup is included.
- **Components** - Here you can find all of the components that are used to make up the Views. 
- **Services** - Services that the Vue components interact with. External requests, downloading of reports, formatting dates, and an event bus some of the things you'll find in this directory.
- **Views** - Each "page" corresponds to a route in the application. The page Vue instance should contain configuration and methods specific to each route that needs to be passed down to child components. Truthfully, a lot of the configuration can go into the store and will be moved there in the future.
- **App.vue** - This file is the main top-level Vue component that is injected into the main Vue instance. You will see the common components and plugins registered in this file.
- **main.js** - This file creates the main Vue instance and injects the component `App.vue` into that instance.
- **registerServiceWorker.ts** - The service worker is not used now, but it serves as an example of how one could be integrated by loading in `main.ts`.
- **router.ts** - This file contains the logic needed to make the router work. It simply matches routes to components.
- **store.ts** - The store will be split up into several modules relating to each "Page", but it contains all state that needed to be shared across the application.

## Root-level Files

At the root of the application, we have folders for configuration, the build steps, the tests, and a bunch of dotfiles to help with linting and CI tools.

- **dist** - This is the directory that accepts build files. It provides the `index.html` entry file used to start up the app when not using the Webpack server.
- **node_modules** - This directory will be created on `yarn install` but is never checked into the repository.
- **public** - I'm not entirely sure what goes in here, but I assume it is static assets you'd want to be put into the "dist" folder.
- **tests** - Contains configuration and tests run via Jest and Cypress.io.
- **dotfiles** - Files used for configurations that need to exist at the root of the project.
