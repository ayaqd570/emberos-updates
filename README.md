# EmberOS updates

This page is where EmberOS gets its updates. EmberOS checks it by itself and shows
**"EmberOS x.y is ready"** at the bottom right of the screen. Click **Update now**, then
**Restart now**. Your apps, files and settings stay as they are.

## Updating a USB drive from EmberOS 2.9

EmberOS 2.9 can't update itself yet, so do this once on Windows:

1. Download **[Update-EmberOS.exe](../../raw/main/Update-EmberOS.exe)**.
2. Plug in your EmberOS USB drive and run Update-EmberOS.exe.
3. Click **Update**. When it says Done, start the computer from the USB drive as usual.

After that, EmberOS updates itself.

## What is here

| File | What it is |
| --- | --- |
| `latest.json` | The list EmberOS reads: version, what's new, and each file's size and SHA-256 |
| `vX.Y/` | The files of each version |
| `SYSTEM.SFS.000`, `.001`… | The EmberOS system, in 95 MB parts |
| `VMLINUZ`, `INITRD` | The start-up files |
| `VERSION.TXT` | The version number |
| `Update-EmberOS.exe` | Updates a USB drive from Windows |

Google Chrome and VS Code are not included: EmberOS downloads them from Google and
Microsoft when you first open them.

Since 2.16 the system includes Wine 11 (LGPL, from WineHQ) and DXVK (zlib license, from Debian) so
Windows games run; Wine Mono and Wine Gecko are downloaded from WineHQ the first time Games is set up.
