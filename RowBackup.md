The `RowBackup` component allows you to see all available backups for a particular site. Atlas regularly makes backups of sites on a schedule and you can also manually create a backup by [following the manual site backup instructions](https://github.com/CuBoulder/documentation/blob/master/backups/on_demand_backups.md). 

## Navigate To Backups

Once you are at the "Sites" page of a Lil' Shrugger install, then you should see the `DataTable` component that will allow you to filter for a particular site. It is easiest to filter by the path, e.g. "music" for the https://www.colorado.edu/music site. 

<img width="1275" alt="screen shot 2019-02-27 at 2 24 16 pm" src="https://user-images.githubusercontent.com/3640707/53516927-793ea000-3a9b-11e9-8152-c1572180451a.png">

Then, you should click the view row icon, the "eyeball thing", to reveal the Backups tab where all the backups for the site are listed.

<img width="939" alt="screen shot 2019-02-27 at 2 26 19 pm" src="https://user-images.githubusercontent.com/3640707/53517099-dfc3be00-3a9b-11e9-9417-d796477b5c4e.png">

## Download The Backups

You'll then see an `scp` command that you can paste into your terminal to start downloading the site files and/or database. Sometimes an Atlas backup record may point to files that aren't on the server anymore. You can log onto the individual server and look at the path given for the backup files to determine if there are any other backup files related to the site. The `sid` field can be used to grep the directory of backups like `ls /nfs/prod_backups/backups/ | grep p123456`.

The backups are listed sequentially in the order that they were made so the most recent backups will be located at the bottom of the list.

The command you copy and paste downloads the files to your `~/Downloads` directory by default. You can change the directory if you want after you paste in the command to your terminal.

## Troubleshooting

If you find any problems or want to suggest improvements, please file an issue in this project's issue queue.