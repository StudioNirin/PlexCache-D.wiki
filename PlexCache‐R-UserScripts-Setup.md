# PlexCache‐R UserScripts Setup

## Running PlexCache-R on Unraid using UserScripts

### Step 1: Install Required Dependencies

Python dependencies don't persist between Unraid server reboots since only the community Python app remains installed. To address this, modifications are made to the script triggering PlexCache-R.

### Step 2: The User Scripts Plugin

Users can implement the User Scripts plugin to execute the script. Install the User Scripts plugin from the Unraid forums/Community Applications.

**Provided Script:**
```bash
#!/bin/bash
cd /mnt/user/appdata/plexcache
pip3 install -r requirements.txt
python3 /mnt/user/appdata/plexcache/plexcache_app.py
```

The script moves to the plexcache folder, installs dependencies (or confirms existing ones), and triggers the main PlexCache-R application.

**Scheduling:** You can set the schedule via dropdown options including "At startup," "Hourly," "Daily," or "Weekly." We recommend using Cron scheduling, with midnight daily as an example: `0 0 * * *`

> **Important:** Please ensure to replace the placeholder paths and commands with those that suit your specific setup.

---

## Mover Exclusions Configuration

PlexCache uses a **two-file system** to manage Unraid mover exclusions:

| File | Purpose |
|------|---------|
| `plexcache_mover_files_to_exclude.txt` | **Internal tracking** - PlexCache maintains this list of currently cached files. Do not point Mover Tuning to this file. |
| `unraid_mover_exclusions.txt` | **For CA Mover Tuning** - Point Mover Tuning to this file. Contains a marker line allowing you to add your own exclusions above it. |

### How It Works

1. PlexCache tracks cached files in `plexcache_mover_files_to_exclude.txt`
2. At the end of each run, entries are copied to `unraid_mover_exclusions.txt` below the marker line:
   ```
   ### Plexcache exclusions below this line
   /mnt/cache/media/Movies/MovieName (2024)/MovieName.mkv
   /mnt/cache/media/TV/ShowName/Season 01/Episode.mkv
   ```
3. You can add your own exclusions **above** the marker line - PlexCache won't touch them

### CA Mover Tuning Setup

1. Install the **CA Mover Tuning** plugin from Community Applications
2. Go to **Settings → Mover Tuning**
3. Set **"Ignore files and folders listed inside of a text file"** to:
   ```
   /mnt/user/appdata/plexcache/unraid_mover_exclusions.txt
   ```
   *(adjust path to match your PlexCache installation location)*

### Important Notes

- **Run PlexCache at least once** before configuring Mover Tuning - the `unraid_mover_exclusions.txt` file is generated at the end of the first run
- If you only see `plexcache_mover_files_to_exclude.txt`, run PlexCache and check again for `unraid_mover_exclusions.txt`
