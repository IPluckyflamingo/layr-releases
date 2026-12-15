# LAYR Control releases

Downloads for [LAYR Control](https://layrcontrol.com), the streaming overlay app for TikTok LIVE, OBS and Streamlabs.

LAYR updates itself: every time it opens, it checks here for a newer release, downloads it, checks it is genuine (SHA-256) and installs it.

To get LAYR for the first time, visit [layrcontrol.com](https://layrcontrol.com).

## How releases are stored

- `latest.json` names the newest version, its size and its SHA-256.
- `releases/LAYR-Control-Windows-<version>.zip` holds each version.

layrcontrol.com reads `latest.json`, and LAYR downloads the zip through layrcontrol.com and checks its SHA-256 before installing.
