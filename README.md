# MytView templates for Unraid

Community Applications templates for [MytView](https://mytview.com), a self-hosted, read-only
player for a video library of files plus metadata sidecars (`.info.json`, or Kodi/Emby `.nfo` for
TV series and movies), with native iPhone, iPad, Apple TV, Android, Google TV and Samsung TV apps.

Server source (GPL-3.0): https://github.com/mytview/mytview-server
Image: https://hub.docker.com/r/fbartolini/mytview

## Install

**From Community Applications:** Apps tab, search for `MytView`, Install. Set the video library
path and leave the rest at the defaults.

**Before it is listed, or to try a newer template:** on the Unraid terminal run

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-MytView.xml \
  https://raw.githubusercontent.com/mytview/unraid-templates/main/templates/mytview.xml
```

then Docker tab, Add Container, pick `MytView` from the Template dropdown.

## After installing

1. Open the WebUI and **sign up**. The first account becomes the owner.
2. **Avatar menu → Server → Libraries**: add each collection as a library (a sub-folder of the mounted library
   plus a format: channels, series or movies). Indexing runs in the background.
3. Point the apps at `http://your-server:8700` and sign in with the same account. TVs sign in by
   scanning a code with the phone app.

## Paths

| Container path | Default host path | Notes |
| --- | --- | --- |
| `/media` | `/mnt/user/media` | Your library, mounted **read-only**. MytView never writes here. |
| `/data` | `/mnt/user/appdata/mytview/data` | Accounts, sessions, watch progress, the index. **Back this up.** |
| `/transcodes` | `/mnt/user/appdata/mytview/transcodes` | Live-transcode segments (only while watching) and the artwork cache. Keep it on a cache pool, outside the library share. |

If transcodes fail while direct play works, check the share that holds `/transcodes`: a
**Minimum free space** larger than the pool can honour makes Unraid refuse every new file.

## Hardware transcoding (Intel iGPU)

Set `TRANSCODE_HWACCEL` to `1` and, in Advanced View, add to **Extra Parameters** (no trailing spaces):

```
--device=/dev/dri:/dev/dri
```

The image carries its own VA driver stack. Check it from the Unraid terminal with
`docker exec MytView vainfo`. Without a GPU, live transcoding uses the CPU (it only runs when a
device cannot play a file directly).

## Support

Docs: https://mytview.com/docs/ (install, getting started, full configuration reference).
Issues: https://github.com/mytview/mytview-server/issues.
