## Generating your plexcache_settings.json file
This guide provides step-by-step instructions on setting up Plex Cache using Python. The instructions below are applicable to Unraid. 

I have used `/mnt/user/appdata/plexcache/` as my folder for PlexCache-R, but you can install it wherever you prefer. 
Just make sure to 

Checking Python Installation
To begin, let's check whether Python is already installed on your system. Follow the steps below:

* Open the Terminal.
* Type the following command and hit enter:  `python3 --version`

If you see a version number displayed, then Python is already installed on your system, and you can skip to the next section. If not, proceed to the next step.

### Installing Python
If Python is not installed, you need to download and install it. 

Fortunately on Unraid it's currently quite easy. Just go to community apps and search for Python. Install. 

### Installing Requirements

1. Open the Terminal.
2. Type the following command and hit enter: `cd  ../mnt/user/appdata/plexcache/`
3. Type the following command and hit enter: `pip3 install -r requirements.txt`

### Running the PlexCache-R Setup Script
Once you have installed Python and the required modules, you can run the setup script. Follow the steps below:

1. If you're not already in your PlexCache folder, type the following command and hit enter: `cd  ../mnt/user/appdata/plexcache/`
2. Type the following command and hit enter: `python3 plexcache_setup.py`
3. Follow the instructions. They should (hopefully) explain themselves. But I may add a descriptive list here at some point, especially if it's requested. 

Congratulations! You have now successfully set up PlexCache-R.
