The Reports component exports data from the DataTable in various formats. Functionality will be continually built out on Lil' Shrugger, but for now, you can export the data listed in the table as a CSV file and also export a text file of site contact emails. 

## Report types:

### exportTable: 

This export only includes the visible columns set on the Settings page. Before you export your report, make sure you save the columns you want to export on the Settings page and that those columns appear in the DataTable on the Sites page. The export will only include rows that are listed in the "Result Count:", and you can filter the result set to only include the rows you need. 

### exportSiteContactEmail:

This export will generate a list of emails exported as a comma-separated .txt file. The Report Options input needs to be filled in with the user roles you wish to include: 
- all
- site_contact
- content_editor
- edit_my_content 

You can combine roles with commas, like `site_contact,content_editor`, to get combined role emails, but to get emails from all users you can only specify `all` in the input. 