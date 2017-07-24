

## Troubleshooting

- **I can't see sites or code in the tables** - It is possible that the environment indicator, located in the top right of the screen, has not sent a value to other parts of the app trying to make calls to Atlas based on the environment. If you toggle between environments, e.g. local => dev => local, you should see sites/code coming up, if this was the issue. It is also possible that you need to visit "https://inventory.local/" in order to accept the self-signed SSL cert. After a certain timeframe, Chrome will forget that you've approved it and block the application's requests to Atlas. 

- **I made an update to a site/code asset and nothing happened** - There could be many reasons that your update failed, but one of the most common is that one part of your update is not allowed, e.g. you entered the wrong commit hash or code already exists with the same repo and commit hash. Also, the etag could have changed. If you refresh the page, you should get an up-to-date etag for the code/site asset and be able to send your update successfully. 

## Reading List

- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [Vue](https://vuejs.org/)
- [Bootstrap](http://getbootstrap.com/css/)
- [HTML Imports](https://www.html5rocks.com/en/tutorials/webcomponents/imports/)
- [ES6 Arrow Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [A Vue.js Autocomplete Component](http://taha-sh.com/blog/building-an-awesome-reusable-autocomplete-input-component-in-vue-21-part-one)