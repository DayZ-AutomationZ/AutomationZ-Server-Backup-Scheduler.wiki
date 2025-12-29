# AutomationZ Server Backup Scheduler

**AutomationZ Server Backup Scheduler** is a lightweight GUI tool that creates **scheduled backups** of remote servers over **FTP/FTPS**.

It was originally built for **DayZ server owners** who need reliable automated backups (without being online), but it works for **any hosted server** where you can access files over FTP/FTPS (game servers, websites, config servers, etc.).

---

## What this tool does

- Runs scheduled **backup jobs** based on **day(s) + time** (no dates needed)
- Downloads either:
  - a **single file**, or
  - a **folder** (optionally including subfolders)
- Creates a new **snapshot folder** per run (timestamped)
- Can **keep only the last _N_ snapshots** and automatically delete older ones
- Supports **multiple servers** via reusable **Profiles**
- Optional **Discord Webhook notifications** (start / success / failure)

## What this tool does NOT do

- It is **NOT** a DayZ mod
- It does **NOT** change game logic
- It does **NOT** require server startup parameters
- It does **NOT** require any Bohemia/DayZ Workshop content

---

## Quick start

1. **Create a Profile** (FTP host, user, pass, root)
2. Create a **Backup Job**
3. Go to **Dashboard**
4. Click **Start Scheduler**

> Tip: Use **Run Selected Job Now** to test before leaving it running.

---


- Discord notifications  (optional)

---

# Dashboard

The **Dashboard** is the control center for the scheduler.

---

## Scheduler controls

- **Start Scheduler**  
  Starts the background loop that checks jobs every `tick interval` seconds.

- **Stop Scheduler**  
  Stops the scheduler loop. No jobs will run automatically while stopped.

- **Run Selected Job Now**  
  Runs the selected job immediately (manual test run). This does not change the schedule.

---

## Jobs list

The dashboard shows your configured jobs in a compact format:

- **ON/OFF** → whether the job is enabled
- **mode** → snapshot / file
- **days + time** → when it triggers
- **profile** → which server profile is used

---

## Test connection

Use **Test Connection** to verify your selected profile credentials and root path before running jobs.

[![Server-Backup-Jobs.png](https://i.postimg.cc/C1QwKcNS/Server-Backup-Jobs.png)](https://postimg.cc/8JM2KB90)
# Backup Jobs

Backup Jobs define **what** to download, **from where**, and **when**.

---

## Job fields

### Name
A friendly name for the job (used in logs and Discord notifications).

### Enabled
If disabled, the scheduler will ignore it.

### Profile
Which server profile to use (FTP/FTPS credentials + root folder).

### Mode
- **snapshot**: creates a timestamped backup folder for each run
- **file**: downloads one file (still placed into the job’s snapshot folder for organization)

### Remote source path (file or folder)
The path **on the server**, relative to the profile root (recommended), or absolute if you prefer.

Examples (DayZ):
- `/mpmissions/dayzOffline.chernarusplus/db/messages.xml`
- `/config/BaseBuildingPlus/`
- `/profiles/ExpansionMod/Settings/`

### Local destination folder
Where backups are written on your PC.

### Days + Time
Select the days and set a time. Jobs trigger when current day matches and hour/minute matches.

### Include subfolders
When the remote source is a folder, this controls recursive download.

### Keep last snapshots
Snapshot retention. Example: `10` keeps the newest 10 snapshots and deletes older ones.

### Dry run
Logs what it *would* do without downloading files (useful for checking paths).

---

## Recommended DayZ backups

Common folders many owners like to snapshot:
- `/mpmissions/` (missions + configs)
- `/config/` (mods configs)
- `/profiles/` (some server data, depending on setup)

> Always verify what your host allows via FTP. Some hosts restrict certain folders.


[![Schermafbeelding-2025-12-17-021853.png](https://i.postimg.cc/RFDv0gRM/Schermafbeelding-2025-12-17-021853.png)](https://postimg.cc/bDk7CHWM)
# Profiles

Profiles store server connection details so you can reuse them across many jobs.

---

## Fields

### Name
Friendly name shown in dropdowns.

### Host / Port
Your FTP/FTPS server address and port (usually 21).

### Username / Password
Your FTP credentials (keep them private).

### Use FTPS (FTP over TLS)
Enable if your host requires FTPS.

### Remote root
This is the **base directory** the app will treat as “root”.

Example (Nitrado DayZ):
- `/dayzstandalone`

If your remote root is `/dayzstandalone` and your job path is:
- `mpmissions/dayzOffline.chernarusplus/db/messages.xml`

The final resolved path becomes:
- `/dayzstandalone/mpmissions/dayzOffline.chernarusplus/db/messages.xml`

---

## Tip: Multiple servers

If you manage multiple servers, create one profile per server:
- `DayZ - Chernarus`
- `DayZ - Namalsk`
- `Website - Main`
- `Website - Backup`

Then reuse the profiles in different backup jobs.


[![Server-Backup-Settings.png](https://i.postimg.cc/wvG9BwVH/Server-Backup-Settings.png)](https://postimg.cc/S2CBT73t)
# Settings

Settings control scheduler behavior and connection tuning.

---

## FTP timeout (seconds)

How long to wait for FTP operations before failing.
If you have a slow host or large files, increase this.

Common values:
- 20–30 seconds (default range)
- 60 seconds (slow servers / large backups)

---

## Scheduler tick interval (seconds)

How often the scheduler checks if a job should run.

- Smaller tick = more responsive (slightly more CPU wakeups)
- Larger tick = less frequent checks

A good simple default is **20 seconds**.

---

## Auto-start scheduler on launch

If enabled, the scheduler starts automatically when the app opens.
Useful if you want a “set it and forget it” machine.


[![Discord-Backup-Server-Webhooks.png](https://i.postimg.cc/bJBqvmTy/Discord-Backup-Server-Webhooks.png)](https://postimg.cc/34msSCVV)
# Discord Notifications

The app can send simple status updates to a Discord channel using a **Webhook URL**.

---

## What you get

If enabled, you can receive:
- ⏳ Backup started
- ✅ Backup done
- ❌ Backup failed (with basic reason)

---

## How to set up a Discord Webhook

1. In Discord, open your server and go to the channel you want notifications in
2. Edit Channel → **Integrations** → **Webhooks**
3. Create webhook and copy the URL
4. Paste the URL into your `config/settings.json`

Example structure:

```json
{
  "discord": {
    "webhook_url": "https://discord.com/api/webhooks/XXXXX/YYYYY",
    "notify_start": true,
    "notify_success": true,
    "notify_failure": true
  }
}
```

> Security tip: treat the webhook URL like a password. Anyone with it can post messages to your channel.



---
🧩 Part of AutomationZ Control Center
This tool is part of the AutomationZ Admin Toolkit:

- AutomationZ Mod Update Auto Deploy (steam workshop)
- AutomationZ Restart Companion (works together with Mod Update Auto Deploy)
- AutomationZ Uploader
- AutomationZ Scheduler
- AutomationZ Server Backup Scheduler
- AutomationZ Server Health
- AutomationZ Config Diff 
- AutomationZ Admin Orchestrator
- AutomationZ Log Cleanup Scheduler
- AutomationZ_Restart_Loop_Guard

Together they form a complete server administration solution.

### 💚 Support the project

AutomationZ tools are built for server owners by a server owner.  
If these tools save you time or help your community, consider supporting development.

☕ Ko-fi: https://ko-fi.com/dannyvandenbrande  
💬 Discord: https://discord.gg/6g8EPES3BP  

Created by **Danny van den Brande**  
DayZ AutomationZ


Part of the **AutomationZ** project  
Built to reduce admin workload and remove unnecessary manual server management.

If this tool saves you time or stress, consider supporting development.
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R51QD7BU)
