The Reports component exports data from the DataTable in various formats. Functionality will be continually built out on Lil' Shrugger, but for now, you can export the data listed in the table as a CSV file and also export a text file of site contact emails. 

## Report types:

### exportTable: 

This export only includes the visible columns set on the Settings page. Before you export your report, make sure you save the columns you want to export on the Settings page and that those columns appear in the DataTable on the Sites page. The export will only include rows that are listed in the "Result Count:", and you can filter the result set to only include the rows you need. 

### exportSiteEmails and exportSiteIdentikeys:

These exports will generate a list of emails or Identikeys as a comma-separated .txt file. All user roles listed in the stats reports are exported by default. The Report Options input can be used to filter the user roles you wish to include: 
- all
- site_contact
- content_editor
- edit_my_content 

You can combine roles with commas, like `site_contact,content_editor`, to get specific roles included in the export.

### exportBundleStats:

This report creates a .csv file with all the bundles on the Atlas environment and which sites are using them. You can get a quick idea of the most popular bundles used and also how many versions of the bundle are in any environment.