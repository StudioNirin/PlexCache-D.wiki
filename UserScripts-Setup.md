## Running PlexCache-R on Unraid using UserScripts

#### Step 1: Install Required Dependencies

Ok, so yes, you already installed these in the previous section on "Creating the Plexcache-R Setup File". Or at least you should have, if you haven't then go back and do that first!

But the problem is, if you ever restart your Unraid server, those python dependencies will be removed. Only the community app of 'Python' will be kept. So  in order to keep them running, we will add in some lines to the script that triggers PlexCache-R to run. So on to step 2 - 

#### 2. The User Scripts Plugin
You can use the User Scripts plugin to run your script. If you haven't installed the User Scripts plugin yet, you can do so by following the instructions on the [Unraid forums](https://forums.unraid.net/topic/48286-plugin-ca-user-scripts/).

Once you have installed the User Scripts plugin, you can create a new script and paste this into it:

`#!/bin/bash`  
`cd /mnt/user/appdata/plexcache`  
`pip3 install -r requirements.txt`  
`python3 /mnt/user/appdata/plexcache/plexcache_app.py`  

This will move the script to your plexcache script folder, install the dependencies (or, if they're already installed, will automatically confirm and move on), and then trigger the PlexCache-R script. 

To schedule your script, click on the dropdown next to 'run in background' and set the schedule according to your preferences. You can choose from options such as "At startup", "Hourly", "Daily", "Weekly", etc.

I recommend using Cron though. I use midnight every day as my setup at the moment = 0 0 * * *

Remember to click on Apply to save your changes before closing the User Scripts plugin.

### Please ensure to replace the placeholder paths and commands with those that suit your specific setup.

## Mover Exclusions
Plexcache automatically creates a `plexcache_mover_files_to_exclude.txt` file which is designed to prevent Unraid's Mover from moving cached files until they're no longer needed. This needs to be added to Mover via the `Ignore files and folders listed inside of a text file` option. 