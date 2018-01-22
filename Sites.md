The Sites page contains all the Lil' Shrugger functionality related to the site's record in Atlas. We also include the stats and code records associated with each site for easier querying functionality. 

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

The Commands component may not be visible on page load, but you can toggle its visibility via the commands action icon.

You will see two sections listed in the Commands component:

### Commands

You need special permissions to see the commands select list. All commands are currently entered using a different application, but you can select from the list of available commands and run them on sites selected via the checkbox next to their row. Clicking the checkbox in the headers section of the data table will select all rows out of the current filtered results set. 

### Reports 

The reports functionality will be continually built out on Lil' Shrugger, but for now, you can export the data listed in the table to a CSV file and export an email list. 

Report types include:
- **exportTable:** This export only includes the visible columns set on the Settings page. The Report Options input currently has no effect on the "exportTable" report. 
- **exportSiteContactEmail:** This export will generate a list of emails exported as a comma-separated .txt file. The Report Options input needs to be filled in with the user roles you wish to include: all, site_contact, content_editor, and/or edit_my_content. You can combine roles with commas, like "site_contact,content_editor", to get combined role emails, but to get emails from all users you can only specify "all" in the input.  

## Data Table

The data table contains a site record per row. Each row is its own component that gets data passed in from the data table, but we will combine both components in this help article. Also included is a handy filter you can use to sort through the site data returning only the rows you need.

### Filter Table

Below the action icons section, you'll notice an input field above the data table called: "Filter Table". As you type in text to that field, the rows in the data table will be filtered removing rows that don't have any columns matching the text input. 

There are two types of filtering that you can perform:

#### Fuzzy 

The fuzzy filter is the default filter when the app is booted up. As soon as you start entering text into the input field, Lil' Shrugger concatenates all the visible columns together and searches them for your string only returning the rows with a match.

#### Expression 

The expression filter is much more powerful than the fuzzy filter since it evaluates your input as a JavaScript expression. The `row` object is passed into that search and rows are returned if they are "truthy" according to the JavaScript expression. 

While you could use the fuzzy filter to search for all "available" sites and get a reasonably close answer to what you're looking for, you can't assume that "available" is only being found in the site's status column. To be perfectly sure of your filter, you need to check the "Expression Search" box and enter your query. 

For example, to get a list of available sites would amount to `row.status === 'available'`, and to get a list of sites with certain bundles you can do `row.packages.some((val) => { if(val) { return val.match(/(cu_newsletter_bundle|cu_digital_campaign_bundlel)/i); } return false;})` where the bundles are in `val.match` regex. It can be a bit tricky to find the right syntax for your query, but this wiki will include a list of common filter expressions you can use.

You may encounter the following error messages:
- **"Cannot read property..."** - Not all rows in the data table have values for what you're searching. Your results are probably still accurate since the rows without values aren't included in the results, but to avoid the error message for an expression like `row.label.includes('Digital')` you can check for the value before the second comparison, e.g. `row.label && row.label.includes('Digital')`.

### Rows

The columns in the data table can be set on the Settings page, but some columns are included by default. Since the list of columns to include is stored on your browser client, don't worry that you will change column options for everyone. Only you will see the different columns update.   

#### Edit Row

#### View Row

