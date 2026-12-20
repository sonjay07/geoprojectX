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
| **Maps app** | Free maps and navigation web app (search, pin, navigate) |

## Download

Get the latest version from **[Releases](https://github.com/sonjay07/geoprojectX/releases)**:

| File | For |
|---|---|
| `geoprojectX-Setup-<version>.exe` | **Windows** installer (recommended) - sets everything up, including a private database |
| `geoprojectX-<version>-windows.zip` | Windows without installer - unzip, then run `setup.bat` |
| `geoprojectX-<version>-linux.tar.gz` | **Linux** - unpack, then `sudo bash install.sh --install-postgres` |
| `SHA256SUMS.txt` | Checksums to verify your download |

The installation guide is included in every download.

## Licence

geoprojectX is **freeware**: free to download and use, but **not open
source** - this repository holds the website and the release downloads
only. See [LICENSE.txt](LICENSE.txt). geoprojectX includes third-party
software under its own licences, listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Support the project

geoprojectX stays free thanks to sponsors. If it is useful to you,
please [become a sponsor](https://github.com/sponsors/sonjay07).
Organisations that need guarantees, custom setup or data migration can ask
for paid support on the [website](https://sonjay07.github.io/geoprojectX/).

---

*This repository is published automatically from the geoprojectX build
(`docs/` = the website). Please do not send pull requests for the site; open
an [issue](https://github.com/sonjay07/geoprojectX/issues) instead.*
