The Sites page contains all the Lil' Shrugger functionality related to the site's record in Atlas. We also include the stats and code records associated with each site for easier querying functionality. 

## Navbar Icons

There are four action icons in the navbar on the Sites page.
- **Search:** The search icon toggles the visibility of the Stats Search component.
- **Commands:** The commands icon toggles the visibility of the Commands component.
- **Refresh:** The refresh icon sends a request to Atlas to update the table with fresh data.
- **Help:** The help icon will take you to this help page. 

## Stats Search

The Stats Search component allows you to filter site records based on queries stored in Atlas. [https://github.com/CuBoulder/lil_shrugger/wiki/Stats-Search](https://github.com/CuBoulder/lil_shrugger/wiki/Stats-Search) 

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

The Data Table component allows you to filter through site records. [https://github.com/CuBoulder/lil_shrugger/wiki/Data-Table](https://github.com/CuBoulder/lil_shrugger/wiki/Data-Table)

### Rows

The columns in the data table can be set on the Settings page, but some columns are included by default. Since the list of columns to include is stored on your browser client, don't worry that you will change column options for everyone. Only you will see the different columns update.   

#### Edit Row

#### View Row

