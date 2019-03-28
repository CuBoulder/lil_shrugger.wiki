The Packages page allows you to search for sites via an Atlas query and then update the code assets in a batched fashion. Rather than try and update code assets one-by-one you can look for certain code assets across sites and update those sites to a new code version all in one place.

## Search For Sites

<img width="640" alt="Screen Shot 2019-03-27 at 4 52 23 PM" src="https://user-images.githubusercontent.com/3640707/55111464-d89aca80-50b0-11e9-891d-5b86ebd69e33.png">

You'll need to add a query to search for sites. The default is `?where={"type":"express","update_group":1}`. Getting the right query syntax can be hard, but you can go to the Sites page for examples and use the [StatsSearch component](https://github.com/CuBoulder/lil_shrugger/wiki/Stats-Search) to view the query syntax next to each human-readable search. There's also some documentation at: https://github.com/CuBoulder/express_documentation/blob/master/docs/atlas_statistics.md

<img width="1281" alt="Screen Shot 2019-03-28 at 10 05 57 AM" src="https://user-images.githubusercontent.com/3640707/55163968-265f1380-5141-11e9-8974-9ab6a7221be2.png">

You'll then see a warning message with the number of sites you are going to send a patch request to. If you see nothing, then check to see if you can access Atlas in your browser. There should be better error reporting here, but for now, you'll not see anything and have to look in the browser dev tools console for more details.

## Choose Which Code To Update

<img width="1172" alt="Screen Shot 2019-03-28 at 10 25 39 AM" src="https://user-images.githubusercontent.com/3640707/55165476-dcc3f800-5143-11e9-892d-507d160b7eed.png">

In that screenshot, I am choosing to add the "addressfield" package to the sites returned from the query as well as remove the "attachment_links" package from them. At this time, there is no good way to show which sites have which assets on them so the entire array of packages is compared when the command runs adding or removing the code asset in question. 

It is important to note that you need to check "package" to change packages. If you don't select one or more code asset types to update, then nothing will happen. 

## Updating the Code

By clicking on "Update Packages" at the bottom of the page and confirming your request, you will send an individual request to each site listed. There is a "you sent a request, good luck!" message for each site added to the message area. With large queries, this can be annoying. This feature definitely should be improved with better messages and easier ways to query sites, but you can update packages across sites using this page.

