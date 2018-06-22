Running automated functional and unit tests on each code change is a great way to catch bugs and sleep well at night. However, sometimes manual testing can catch something that isn't in any current tests, or a test becomes broken and there is no easy, quick fix.

For these reasons, it is a good idea to manually test a Shrugger release since some operations can delete sites, code assets, etc...things that can really screw up the production environment. The best parts of the app to test are the Create, Update, and Delete (CUD) operations. Having broken statistics searching or reports is certainly a bad thing, but deleting or updating the wrong asset record is far worse.

To test Site Record functionality:

1. **Add a site via "Add Row" in the Data Table**. Make sure you add some packages to see that adding packages works as well as picking the core and profile. You should see a success message of "Successfully created a site." once you send the request by clicking "Fire!".

2. **Edit a site**. Click the "magic eyeball" to view the site record you just created. You will see four tabs with one being the "Edit" tab. Once you are on the edit screen, remove one or more of the packages you just added by clicking the red "X" next to the listed package. Once you send that request, you should see a message like "You have sent a PATCH request to a site record. Site ID:". Use the refresh icon and if you have the default sort to updated, you should see the package changes reflected...you would see the changes right away, but the aggregated information that pairs code IDs to code names is lost somehow...maybe you can figure it out and fix it?

3. **Delete a site**. To not disturb the other sites on the dev environment, you can delete the site you just created. It might still be in a pending state, but I don't think deleting/editing a site in that state makes any difference. You can also look for a downed site and delete that. Edit the site again, but click on "Delete" and then "Fire!"

To test the Code Page:

1.

To test the Settings Page:

1.