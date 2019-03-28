The Commands component sends commands to Atlas that are run on a certain set of sites. This feature may not appear if you have insufficient permissions, but it can be toggled into view if you see the "Commands" icon in the navbar.

## Select A Command

You need special permissions to see the commands select list. All commands are currently entered using a different application, but you can select from the list of available commands and run them on sites selected via the checkbox next to their row. 

<img width="847" alt="Screen Shot 2019-03-28 at 4 05 02 PM" src="https://user-images.githubusercontent.com/3640707/55189047-460f2f80-5173-11e9-8642-5625a0183a3e.png">

You'll see a different list of commands per environment that you can select. Right now, it is only setup to read from the "drush" endpoint, but adding the "commands" endpoint to the list wouldn't take much work. Drush commands can target specific sites, however, so the two ways of running commands differ enough to make the implementation a bit tricky.

<img width="781" alt="Screen Shot 2019-03-28 at 4 07 34 PM" src="https://user-images.githubusercontent.com/3640707/55189198-a0a88b80-5173-11e9-8ee4-7fa063739425.png">

Once you select a command, the exact syntax of the command will pop up on the screen. Every time you run a command, you end up changing the query. I'm not sure why this is, why it made sense to do at the time, or if it still works like that...but if you don't select any sites in the DataTable, the command will be run with the query as-is effectively sending in the same query to save.

<img width="820" alt="Screen Shot 2019-03-28 at 4 10 07 PM" src="https://user-images.githubusercontent.com/3640707/55189330-fda44180-5173-11e9-964a-101423e592ba.png">

If you select some sites from the table, then you will alter the query to target just those sites. Clicking the checkbox in the headers section of the data table will select all rows out of the current filtered results set. When you try to send the command it will warn you of changing the query to run the command.

<img width="994" alt="Screen Shot 2019-03-28 at 4 11 39 PM" src="https://user-images.githubusercontent.com/3640707/55189397-30e6d080-5174-11e9-83fc-94fdb4ba7ce3.png">

The commands endpoint is not tested on the `2.x` branch, but the commands and warning messages do show up as expected.

**NOTE:** Currently, you need to deselect all of the rows if you make a new query or filter by a different string. You can use the [Chrome Vue Dev Tools extension](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) to inspect the Vuex store in order to see how many sites are currently selected to be sent commands.
