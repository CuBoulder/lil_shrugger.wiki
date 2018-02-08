The StatsSearch component sends a request to the Atlas servers asking for sites that match a query in their statistics objects. The search only incorporates the statistics endpoint in Atlas. It should be visible on page load, but if it is not, you can toggle visibility using the navbar action icon.

## Performing A Search

You will be able to enter a human-readable name in "Query Title", and an autocomplete field will pop up with the available queries you can use. Once you select a query, the "MongoDB Query" field will populate with some MongoDB syntax sent to Atlas as the actual query. You can change that query syntax and press "Search" to update your results, even if the query isn't saved to Atlas yet.

## Deep Linking A Search

Once you press the "Search" button, the search parameters will be appended to the URL for deep linking purposes. A sample URL might look like: 

`http://live-shrugger-8.pantheonsite.io/shrugger/?filter=launched&query=59c570da926f5b1441c6f494` 

The `filter=` parameter will automatically insert text into the "Filter Table" field while the `query=` parameter will automatically search stats using the query tied to that query ID. You should be able to share those URLs with anyone and have them see the same results you see when performing your search.

## Saving A Search

Some users will have the permissions to save the query to Atlas. If you have that permission, you'll see more than the two fields mentioned above. With those permissions, you will be able to add other query fields, like description and tags, and save your new query by either creating a whole new query or modifying an existing one. As long as the MongoDB query syntax is the same, the new query name, tags, etc. will be PATCHed to an existing entry. 