<p align="center"><img src="assets/geoprojectx-logo.jpg" width="240" alt="geoprojectX logo"></p>

<h1 align="center">geoprojectX</h1>

<p align="center">
  Self-hosted maps, search, routing and live GPS tracking. Free.<br>
  <a href="https://sonjay07.github.io/geoprojectX/"><b>Website</b></a> ·
  <a href="https://github.com/sonjay07/geoprojectX/releases"><b>Download</b></a> ·
  <a href="https://github.com/sonjay07/geoprojectX/issues"><b>Report a bug</b></a> ·
  <a href="https://github.com/sponsors/sonjay07"><b>Sponsor</b></a>
</p>

---

geoprojectX is a free, self-hosted geospatial platform: map tiles, geocoding
and search, turn-by-turn routing and live GPS tracking behind **one API
gateway**. You install it on your own server, so your location data stays
yours. Built from scratch on PostgreSQL / PostGIS, starting with
**Cebu, Philippines**.

> **Beta.** This is a test release. Please try it and
> [report what goes wrong](https://github.com/sonjay07/geoprojectX/issues).

## What's inside

| Component | What it does |
|---|---|
| **Geopoints console** | One web console to monitor and configure every server |
| **Tile server** | Vector map tiles and map styles |
| **Routing engine** | Routes, travel times and turn-by-turn directions |
| **Geosearch** | Search for places and addresses |
| **Cetty** | Live GPS tracking from phones and devices |
| **API gateway** | Public `/v1` APIs with API keys - build your own apps on them |
| **Maps app** | Free maps and navigation - in the browser and as an **Android app** |

## Download

Get the latest version from **[Releases](https://github.com/sonjay07/geoprojectX/releases)**:

| File | For |
|---|---|
| `geoprojectX-Setup-<version>.exe` | **Windows** installer (recommended) - sets everything up, including a private database |
| `geoprojectX-<version>-windows.zip` | Windows without installer - unzip, then run `setup.bat` |
| `geoprojectX-<version>-linux.tar.gz` | **Linux** - unpack, then `sudo bash install.sh --install-postgres` |
| `geoprojectX-<version>-maps-android.apk` | **Android** phones - the Maps app ([how to install](#test-the-maps-app-on-android)) |
| `SHA256SUMS.txt` | Checksums to verify your download |

The installation guide is included in every download.

## Test the Maps app on Android

The `.apk` is the Maps app for Android phones (Android 5.0 or newer). It
talks to **your** geoprojectX server, so install geoprojectX on a computer
first.

1. **Find the server address.** On the computer running geoprojectX run
   `ipconfig` (Windows) or `ip -4 addr` (Linux), e.g. `192.168.1.20`. The
   address is `http://192.168.1.20:4080`. Check it in the phone's browser:
   `http://192.168.1.20:4080/gateway/healthz` must show `{"status":"ok"}`
   (if not, allow port 4080 in the computer's firewall). Phone and computer
   on the same Wi-Fi.
2. **Download the APK on the phone** from
   [Releases](https://github.com/sonjay07/geoprojectX/releases) and open it.
3. **Allow installing unknown apps** when Android asks (Settings > *Allow
   from this source*), then **Install**. Play Protect may warn about an
   unknown app - it is a beta outside the Play Store: *More details* >
   *Install anyway*.
4. **Open Maps.** On the sign-in screen tap **Server: ... Change**, enter
   `http://192.168.1.20:4080` and **Save** - the app checks the server
   answers.
5. **Request a free account** in the app. The administrator approves it in
   the console (*System > Users & Permissions > Requests > Approve*) - then
   sign in and allow location.

Full guide with a test list and fixes for common problems:
`docs/ANDROID.md` in the download.

## Licence

geoprojectX is **freeware**: free to download and use, but **not open
source** - this repository holds the website and the release downloads
only. See [LICENSE.txt](LICENSE.txt). geoprojectX includes third-party
software under its own licences, listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Support the project

geoprojectX stays free thanks to sponsors. If it is useful to you,
please [become a sponsor](https://github.com/sponsors/sonjay07).

---

*This repository is published automatically from the geoprojectX build
(`docs/` = the website). Please do not send pull requests for the site; open
an [issue](https://github.com/sonjay07/geoprojectX/issues) instead.*
