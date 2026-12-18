<img src="spindle-icon.png" alt="Spindle app icon" width="96" height="96">

# Spindle

[简体中文](README.md) | English

**A native macOS utility for physical optical drives.** Inspect drives and discs, burn images, extract data, play and rip audio CDs, and verify results in one window.

Spindle is built with SwiftUI and offers Chinese and English interfaces. The minimum deployment target is macOS 14 Sonoma. Development primarily targets Apple Silicon. Available features depend on the drive, disc, and tools installed on your Mac.

## Features

| Feature | Description |
| --- | --- |
| Drive overview | View the connection, firmware, buffer, MMC profiles and features, and speeds reported by the drive. |
| Disc information | Inspect the media type, MID, capacity, tracks, and sessions for CDs, DVDs, and BDs. Values reported by different commands are retained separately. |
| Image burning | Burn ISO, UDF, IMG, sector-aligned 2048-byte data images, and supported CD BIN/CUE layouts. Review the command and capacity check before starting. Dummy writing is available when supported. |
| Imaging and verification | Extract a full data area or an LBA range to ISO, IMG, or CD RAW BIN/CUE. Calculate SHA-256 and MD5 hashes or compare sectors. |
| Audio CD | Play tracks while reading, skip tracks, and seek. Rip individual tracks to WAV or whole discs to WAV/CUE, FLAC/CUE, or BIN/CUE. Look up releases with MusicBrainz or GnuDB and choose cover artwork. |
| Performance and logs | View progress, speed charts, and task logs. Export JSON, CSV, and text logs. |
| Finder and drive control | Take control of a disc or remount it in Finder. Preview and clean up empty burn folders left on the desktop. |

## Using Spindle

1. Connect an optical drive and insert a disc. Inspect the results in Overview or Disc Information.
2. If Finder is using the disc, select Take Control or Reload to unmount it before accessing the drive. Select Release Control to remount it afterward.
3. To listen to an audio CD, select a track's play button. To rip, choose a destination and select Start Ripping.
4. Before burning, check the image size, target disc, and command preview. Run a dummy write first if the drive and medium support it.

## Tools and permissions

Spindle discovers tools automatically. View their status or configure a directory in Settings.

| Tool | Purpose |
| --- | --- |
| cdrtools | Uses `cdrecord`, `readcd`, and `cdda2wav` to inspect, burn, and extract discs. |
| cdrdao / toc2cue | Extracts CD RAW data and converts CUE files. |
| ffmpeg | Encodes FLAC and embeds artwork. |
| macOS system tools | Uses `drutil`, `diskutil`, and IORegistry to identify drives and manage mounted media. |

The application uses Hardened Runtime and runs without App Sandbox. macOS may request permission to access the desktop or control Finder. If normal unmounting is explicitly denied for insufficient privileges, the application requests administrator authorization.

## Compatibility

- Speeds are labeled for CD, DVD, or BD. Without a disc, equivalent units are identified. Values may be reported by firmware or estimated from progress.
- ISO and IMG exports contain data sectors. CD RAW BIN/CUE extraction contains 2352-byte sectors without subchannel data.
- CD BIN/CUE burning supports a single BIN file in the same folder and supported track layouts. Burning requires blank media.
- Vendor-specific PI/PIF and jitter tests and AccurateRip verification are not implemented.
- Desktop cleanup starts in preview mode. Empty Finder burn folders that meet the checks can be moved to Trash.

This repository introduces Spindle. Source code, the Xcode project, and installation packages are not currently published here.
