The Sites page contains all the Lil' Shrugger functionality related to the site's record in Atlas. We also include the stats record associated with each site for easier querying functionality. 

## Navbar Icons

There are four action icons in the navbar on the Sites page.
- **Search:** The search icon toggles the visibility of the Stats Search component.
- **Commands:** The commands icon toggles the visibility of the Commands component.
- **Refresh:** The refresh icon sends a request to Atlas to update the table with fresh data.
- **Help:** The help icon will take you to this help page. 

## Stats Search

The Stats Search component should be visible on page load, but if it is not, you can toggle visibility using the action icon. 

You will be able to enter a human-readable name in "Query Name", and an autocomplete field will pop up with the available queries you can use. Once you select a query, the "Query" field will populate with some MongoDB syntax that is sent to Atlas as the actual query. You can change that query syntax and press "Search" to update your results, even if the query isn't saved to Atlas yet. 

Some users will have the permissions to save the query to Atlas. If you have that permission, you'll see more than the two fields mentioned above. With those permissions, you will be able to add other query fields, like description and tags, and save your new query by either creating a whole new query or modifying an existing query. As long as the MongoDB query syntax is the same, the new query name, tags, etc. will be PATCHed to an existing entry. 

Once you press the "Search" button, the search parameters will be appended to the URL for deep linking purposes. A sample URL might look like `http://live-shrugger-8.pantheonsite.io/shrugger/?filter=launched&query=59c570da926f5b1441c6f494`. The `filter=` parameter will automatically insert text into the "Filter Table" field while the `query=` parameter will automatically search stats using the query tied to that query ID. You should be able to share those URLs with anyone and have them see the same results you see when performing your search. 

## Commands

The Commands component may not be visible on page load, but you can toggle its visibility via the action icons.

You will see two sections listed in the Commands component:

### Commands


### Reports 

## Filter Table

Below the action icons section, you'll notice an input field above the data table called: "Filter Table". As you type in text to that field, the rows in the data table will be filtered removing rows that don't have any columns matching the text input. 

While the filtering needs to be improved to be certain you are searching the column you want, a search like `http://live-shrugger-8.pantheonsite.io/shrugger/?filter=available` should give you the list of available sites in the production environment based on the "Status" field. If a "Package" contained the word "available"; however, then your search wouldn't be only including sites with the available status. 

## Data Table

The data table contains a site record per row. Each row is its own component that gets data passed in from the data table, but we will combine both components in this help article. 

The columns in the data table can be set on the Settings page, but some columns are included by default. Since the list of columns to include is stored on your browser client, don't worry that you will change column options for everyone. Only you will see the different columns update.   

