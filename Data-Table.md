The data table contains a site record per row. Each row is its own component that gets data passed in from the data table, but we will combine both components in this help article. Also included is a handy filter you can use to sort through the site data returning only the rows you need.

## Filter Table

Below the action icons section, you'll notice an input field above the data table called: "Filter Table". As you type in text to that field, the rows in the data table will be filtered removing rows that don't have any columns matching the text input. 

There are two types of filtering that you can perform:

### Fuzzy 

The fuzzy filter is the default filter when the app is booted up. As soon as you start entering text into the input field, Lil' Shrugger concatenates all the visible columns together and searches them for your string only returning the rows with a match.

### Expression 

**IMPORTANT: When using the expression filter, ALWAYS reset before applying the filter. Otherwise, you may end up with the matches within the previous query.**

The expression filter is much more powerful than the fuzzy filter since it evaluates your input as a JavaScript expression. The `row` object is passed into that search and rows are returned if they are "truthy" according to the JavaScript expression. To enter the expression search, you must click the icon that looks like a formula (superscript symbol) to the right of the filter input. 

While you could use the fuzzy filter to search for all "available" sites and get a reasonably close answer to what you're looking for, you can't assume that "available" is only being found in the site's status column. To be perfectly sure of your filter, you need to check the "Expression Search" box and enter your query. 

For example, to get a list of available sites would amount to `row.status === 'available'`. A list all launched sites in an update group would be `row.update_group === 2 && row.status === 'launched'`. To get a list of sites with certain bundles you can do `row.packages.some((val) => { if(val) { return val.match(/(cu_newsletter_bundle|cu_digital_campaign_bundle)/i); } return false;})` where the bundles are in `val.match` regex. 

**Currently broken :( but promising.** It can be a bit tricky to find the right syntax for your query, but the application will be updated with each release to add functions that help you query for common needs. For example, filtering by bundles as mentioned above can be simplified to `packages.or('cu_newsletter_bundle|cu_digital_campaign_bundle')` with a query helper object. 

You may encounter the following error messages:
- **"Cannot read property..."** - Not all rows in the data table have values for what you're searching. Your results are probably still accurate since the rows without values aren't included in the results, but to avoid the error message for an expression like `row.label.includes('Digital')` you can check for the value before the second comparison, e.g. `row.label && row.label.includes('Digital')`.

## Rows

The Data Table passes in each row's data to a child component called "Row". 
[https://github.com/CuBoulder/lil_shrugger/wiki/Row](https://github.com/CuBoulder/lil_shrugger/wiki/Row)