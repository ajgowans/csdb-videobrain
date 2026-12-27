# Computer Software DB for MiSTer — Umtech VideoBrain

Collection of Umtech VideoBrain software for the [MiSTer core](https://github.com/MiSTer-devel/VideoBrain_MiSTer). Source: VideoBrain-1G1R-v5.0.zip.

Contains the complete 18 known retail/prototype cartridge dumps in preferred VBC format plus homebrew, patches, tests, keyboard-entry programs and usable tape images. VBC cartridges retain embedded mapper metadata and are byte-identical to the corresponding source BIN payloads. The incomplete Financier dump, duplicate raw BINs, BIOS files, music source files, documentation and blank recording/printer images are retained in the original source ZIP.

[CSDB on Internet Archive](https://archive.org/details/mister-csdb) hosts the software. The CSV lists each file, installation path, size and MD5 checksum.

### Installation

Add this section to `downloader.ini` on the MiSTer SD card and run MiSTer Downloader or Update All. If switching from OSGDB, replace its section for this system. The new software folder starts with `CSDB - `. Existing OSGDB folders may remain on disk.

```ini
[ajgowans/csdb-videobrain]
db_url = https://raw.githubusercontent.com/ajgowans/csdb-videobrain/db/db.json.zip
```
