# OTADeck

OTADeck (formerly TunerDeck) lets you watch live TV from your HDHomeRun.

## Setup

1. Install the app and start it.
2. Open **TV** in the sidebar. You are signed in with your Home Assistant account; the first person
   to open it becomes the OTADeck admin unless you list admins in the **OTADeck admins** option.
3. Go to **Settings > HDHomeRun > Find my HDHomeRun**, pick your tuner and save (or set the
   **HDHomeRun address** option instead). Then pick a channel on **Watch**.

The HDHomeRun must be reachable from Home Assistant on your network (TCP 80 and 5004). The program
guide comes from SiliconDust's guide service, so Home Assistant needs internet access for it.

## Options

| Option | Default | Meaning |
|---|---|---|
| `hdhomerun_host` | empty | IP or host name of the HDHomeRun; several devices separated by commas (`192.168.1.20,192.168.1.21`); empty = set them in OTADeck |
| `max_tuners` | empty | Optional cap on the tuners OTADeck may use; empty = all tuners of all devices. Viewers of the same channel share one |
| `default_quality` | `medium` | `low` 360p, `medium` 540p or `high` 720p |
| `ha_admins` | none | Home Assistant user names that are OTADeck admins; others are viewers |
| `public_url` | empty | Address used in playlist links, only with the direct port enabled |
| `log_level` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |

Changes apply after the app is restarted.

## Watching outside the sidebar

The sidebar panel works on any device that can open Home Assistant, including the iPhone and
Android apps. Smart TV browsers, VLC, Kodi or TiviMate cannot go through Home Assistant, so for those:

1. On the app's **Configuration** tab, under **Network**, give port `8000/tcp` a host port
   (for example 8000) and restart.
2. Set **Address for other apps** (`public_url`) to `http://<home-assistant-ip>:8000`.
3. Open OTADeck there, or create playlist links in **Settings > Other apps**.

People using the direct port sign in with a OTADeck account (an admin creates them in
**Settings > Users**), not with Home Assistant.

## Hardware

Every channel being watched is converted for the browser by ffmpeg, which is the only real work.
A mini PC or NUC handles 4 channels easily. On a Raspberry Pi 4 or 5, use `low` or `medium`
quality and expect about one or two channels at a time.

## Backups

OTADeck's users, settings and favorites are included in Home Assistant backups. The app stops
briefly while a backup is taken so the database is copied consistently.

## Help

OTADeck has a built-in **Help** page. Bugs and ideas:
<https://github.com/mzac/otadeck/issues>
