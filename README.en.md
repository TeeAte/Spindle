<img src="spindle-icon.png" alt="Spindle app icon" width="96" height="96">

# Spindle

[简体中文](README.md) | English

**A native macOS utility for physical optical drives.** Inspect drives and discs, burn images, extract data, play and rip audio CDs, and verify results in one window.

[Download the latest release](https://github.com/TeeAte/Spindle/releases/latest) · [All releases](https://github.com/TeeAte/Spindle/releases)

## Choose an installer

Spindle requires macOS 14 Sonoma or later. Open **Apple menu → About This Mac** and match your chip or processor to the DMG under **Assets** on the release page.

| About This Mac | Example installer name |
| --- | --- |
| Apple silicon (M series) | `Spindle-2.6-arm64.dmg` |
| Intel processor | `Spindle-2.6-x86_64.dmg` |

Starting with v2.6, each architecture gets its own installer. The v2.5 `Spindle.dmg` supports Apple silicon only. If your architecture is missing from a release, skip that version. The Intel build passed software tests under Rosetta. Optical drive operations on Intel hardware remain unverified.

Open the DMG and drag Spindle into Applications. The interface supports English and Simplified Chinese. Available features depend on your drive and disc.

## Features

| Feature | Description |
| --- | --- |
| Drive overview | View the connection, firmware, buffer, MMC profiles and features, and speeds reported by the drive. |
| Disc information | Inspect the media type, MID, capacity, tracks, and sessions for CDs, DVDs, and BDs. Values reported by different commands are retained separately. |
| File burning | Add files or folders, set a volume label, resolve name conflicts, and check capacity. Prepare an image before writing or choose direct burning when supported. |
| Rewritable discs | Quick or full erase on supported CD-RW and DVD±RW media. Quick erase can leave data sectors intact. |
| Audio CD burning | Arrange audio tracks, choose a write speed, and optionally verify or eject after a successful burn. |
| Image burning | Burn ISO, UDF, IMG, CDR, single-file unencrypted DMG, sector-aligned 2048-byte data images, and supported CD BIN/CUE layouts. Review the recording mode and capacity check before starting. Dummy writing is available when supported. |
| Imaging and verification | Extract a full data area or an LBA range to ISO, IMG, or CD RAW BIN/CUE. Calculate SHA-256 and MD5 hashes or compare sectors. |
| Audio CD | Play tracks while reading, skip tracks, and seek. Rip individual tracks to WAV or whole discs to WAV/CUE, FLAC/CUE, or BIN/CUE. Look up releases with MusicBrainz or GnuDB and choose cover artwork. |
| Performance and logs | View progress, speed charts, and task logs. Export JSON, CSV, and text logs. |
| Finder and drive control | Take control of a disc or remount it in Finder. Clean up empty burn folders left on the desktop. |

## Using Spindle

1. Connect an optical drive and insert a disc. Inspect the results in Overview or Disc Information.
2. If Finder is using the disc, select Take Control or Reload to unmount it before accessing the drive. Use the Drive menu to remount it afterward.
3. To listen to an audio CD, select a track's play button. To rip, choose a destination and select Start Ripping.
4. Before burning, check the image size, target disc, and recording mode. Run a dummy write first if the drive and medium support it.

## Tools and permissions

Startup and regular refresh use IORegistry and `drutil` first. When macOS recognizes a disc, you can view its type, capacity, write speeds and reported tracks without cdrtools. Regular inventory refreshes leave mounted volumes in place.

The default **System preferred** mode uses macOS `hdiutil` for whole images and files on supported blank CDs and DVDs. When macOS identifies both drive and media, these burns can run without cdrtools. Spindle can also extract a full data disc to a compressed DMG and verify its checksum.

Audio, CUE, streaming, multisession and direct overwrites of recorded DVD+RW discs use `cdrecord`. If native detection fails, Spindle checks for a fallback before confirmation. It never retries a started burn with another writer. Detailed MMC checks may temporarily unmount the disc. For advanced recording options, select **Compatibility mode** in Settings.

| Tool | Purpose |
| --- | --- |
| cdrtools | Uses `cdrecord`, `readcd`, `mkisofs`, and `cdda2wav` to inspect, burn, and extract discs. |
| cdrdao / toc2cue | Extracts CD RAW data and converts CUE files. |
| ffmpeg | Converts audio, encodes FLAC, and embeds artwork. |
| macOS system tools | Uses `drutil`, `diskutil`, and IORegistry to identify drives and manage mounted media. |

The application uses Hardened Runtime and runs without App Sandbox. macOS may request permission to access the desktop or control Finder. If normal unmounting is explicitly denied for insufficient privileges, the application requests administrator authorization.

## Compatibility

- Speeds are labeled for CD, DVD, or BD. Without a disc, equivalent units are identified. Values may be reported by firmware or estimated from progress.
- ISO and IMG exports contain data sectors. CD RAW BIN/CUE extraction contains 2352-byte sectors without subchannel data.
- CD BIN/CUE burning supports a single BIN file in the same folder and supported track layouts. Burning requires blank media.
- Vendor-specific PI/PIF and jitter tests and AccurateRip verification are not implemented.
- Desktop cleanup moves eligible empty Finder burn folders directly to the Trash. The activity log lists how many items were moved or skipped.
- Native burning and DVD+RW overwrite are experimental. A PLDS DVD+-RW DC-8A2SH with RITEK 004 DVD+RW media passed 4× recording, readback, direct overwrite, and quick erase. Other combinations may behave differently.

This repository provides documentation and [binary releases](https://github.com/TeeAte/Spindle/releases). The source code and Xcode project are not public.
