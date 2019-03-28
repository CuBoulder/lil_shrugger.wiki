The Settings page lists all of the configurations you change in the Lil' Shrugger application. Depending on your permissions, you may see a section for entering your credentials for Atlas and GitHub.

These settings are stored via `localStorage` so that they persist across user sessions. The vuex store refreshes at each reload and some settings, like credentials, need to be preserved somewhere. In the future, these settings would be best stored in the cloud somewhere, but `localStorage` works for now. You can clear your variables with an option at the bottom of the form in addition to saving the form values.

## Atlas Credentials

The Atlas credentials are part of "developer mode" and only relate to sending CUD operations to Atlas. Any GET request will still work if connected to the internal network physically or via VPN. You can still create reports and search stats without these credentials but you won't be able to add or edit any records.

## GitHub Credentials

These credentials allow you to query the CU Boulder GitHub account when adding and editing code assets. 

## Sites and Code Queries

These are what get added to the default Atlas query when loading the Sites and Code pages. You could default to only show launched sites or whatever else properties on the site object you'd like to query. The query has to go to the sites endpoint so stats properties cannot be queried here.

## Sites Destination Link

When you click on a path in the DataTable, this string gets added to the destination parameter after logging in. It defaults to "admin/people/invite" so that users automatically go to the user invite page once logged in.

## Reports Delimiter

When exporting a report like emails or Identikeys, the items in the report are separated by a comma as a default. You can use other characters as separators. For example, if you save `\n` in the field, then the report will put a newline return making each item appear on its own line in the export.

## Repositories Listing

I think it can be useful to list the repositories in the order they were updated when adding new code. That way you don't have to scroll down the list if you've just updated the repo. Other people find that confusing and like the default of listing the repositories alphabetically.

## Sites, Stats, and Code Keys

These checkboxes allow you to choose what goes into the DataTable columns and what gets exported in the full report.

## Developer Mode

This is a historic artifact mainly used on the hosted Pantheon versions of lil_shrugger, but it removes restrictions and allows for CUD operations as well as choosing the dynamic environment while on certain hosts or in certain situations.