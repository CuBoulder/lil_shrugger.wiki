The Commands component sends commands to Atlas that are run on a certain set of sites. This feature may not appear if you have insufficient permissions, but it can be toggled into view if you see the "Commands" icon in the navbar.

## Select A Command

<img width="783" alt="Screen Shot 2019-03-28 at 3 39 49 PM" src="https://user-images.githubusercontent.com/3640707/55187562-bf0c8800-516f-11e9-945a-e32c6056fecc.png">

You need special permissions to see the commands select list. All commands are currently entered using a different application, but you can select from the list of available commands and run them on sites selected via the checkbox next to their row. 

Clicking the checkbox in the headers section of the data table will select all rows out of the current filtered results set.

**NOTE:** Currently, you need to deselect all of the rows if you make a new query or filter by a different string. You can use the [Chrome Vue Dev Tools extension](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) to inspect the Vuex store in order to see how many sites are currently selected to be sent commands.
