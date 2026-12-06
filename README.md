# Unraid templates

Docker templates for Unraid. Add this repository to Unraid once and the apps below show up when you add a container.

## Kibbl

<img src="images/kibbl.png" alt="" width="96" align="right">

Kibbl keeps the health records for your dogs and cats in one place: vet visits, vaccines, ongoing conditions, weight, care reminders, documents and photos. It shows which shots are overdue or coming due, prints a care sheet for sitters, and can remind you through Home Assistant or your phone calendar.

It's one small container with no database server. Everything it stores lives in a single appdata folder.

### Install

1. In Unraid, open the **Docker** tab. At the bottom, in **Template Repositories**, add this line and click **Save**:

   ```
   https://github.com/ross-neufeld/unraid-templates
   ```

2. Click **Add Container**. Under **Template**, pick **kibbl** from the **ross-neufeld** group.
3. Set a **Password**. This is the owner's sign-in.
4. Click **Apply**, then open `http://<your-unraid-ip>:8380`.

Prefer the terminal? This puts the template in your own templates instead, and then you pick **kibbl** in **Add Container** as above:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-kibbl.xml \
  https://raw.githubusercontent.com/ross-neufeld/unraid-templates/main/kibbl.xml
```

### Updates

The image is `ghcr.io/ross-neufeld/kibbl:latest`. When a new version is out, the Docker tab shows **update ready** next to kibbl. Click it to update; your records stay in appdata. Use **Check for Updates** to look straight away, or let the **Auto Update Applications** plugin update it for you.

### First steps

Add your pets, then log a visit. Under the menu:

- **Settings and people** adds family members or a sitter with their own password, sets the care-sheet contact and turns on daily reminders.
- **Integrations and backups** holds the optional extras below, your backups and outside access.

Only the owner, who signs in with the container password, sees those two pages. Each person's password must be different.

### Container settings

| Setting | Default | What it does |
|---|---|---|
| Password | *(required)* | The owner's sign-in. Changing it signs everyone out. |
| Web UI port | `8380` | Port for the Kibbl web page. |
| Data | `/mnt/user/appdata/kibbl` | Records, photos and documents. Back up this folder. |
| Backups | `/mnt/user/appdata/kibbl/backups` | Where the nightly database copies go. Point it at another share to keep them off the appdata drive. |
| Currency | `CAD` | Three-letter currency code for costs. |
| Clinic search country | `ca` | Two-letter country code that clinic search sticks to. Leave blank for anywhere. |
| PUID / PGID | `99` / `100` | Owner of the files in the data folder. |

The Google Maps key, clinic search location and Claude key also appear under advanced settings, but they're easier to set inside Kibbl, and the app's settings win.

### Optional extras

Set these up in **Integrations and backups**:

- **Vet clinic search and emergency vets.** Paste a Google Maps API key with **Places API (New)** turned on, from the [Google Cloud console](https://console.cloud.google.com/). Then type your city and press **Find my area** so results stay local.
- **Receipt scanning.** Paste an [Anthropic API key](https://console.anthropic.com/) and Kibbl reads photos or PDFs of vet receipts and vaccine certificates, then fills in the visit for you to check. Each scan costs about a cent or two.
- **Phone calendar.** A private link that adds appointments, care tasks, vaccine due dates and pet birthdays to your calendar.
- **Home Assistant.** A private link for a sensor, with the YAML shown in the app. Daily reminders can also go to a Home Assistant webhook.

### Backups

Kibbl copies its database every night after 3 AM and keeps the newest 14. **Back up now** and downloads are in Integrations and backups. To restore, use **Restore from a JSON backup** with a file from **Menu › Backup (JSON)**. Photos and documents sit beside the database, so back up the whole appdata folder too.

### Outside access

Kibbl stays on your home network until you change that in **Integrations and backups › Outside access**:

- **Off.** Only devices at home can open Kibbl. This is where it starts.
- **Share links and calendar.** Care-sheet links you share, plus your calendar and Home Assistant links, work from anywhere. The app stays home-only.
- **Full app.** Kibbl works from anywhere, behind your passwords. Use long ones.

To reach Kibbl from outside, use the built-in Cloudflare Tunnel, which needs no open ports on your router (the steps are in the app), or point your own reverse proxy at port 8380.

### Help

Found a problem or have an idea? [Open an issue](https://github.com/ross-neufeld/unraid-templates/issues).
