# EmberOS updates

This page is where EmberOS gets its updates. EmberOS checks it by itself and shows
**"EmberOS x.y is ready"** at the bottom right of the screen. Click **Update now**, then
**Restart now**. Your apps, files and settings stay as they are.

## Updating a USB drive from EmberOS 2.9

EmberOS 2.9 can't update itself yet, so do this once on Windows:

1. Download **Update-EmberOS.exe** from the [latest release](../../releases/latest).
2. Plug in your EmberOS USB drive and run Update-EmberOS.exe.
3. Click **Update**. When it says Done, start the computer from the USB drive as usual.

After that, EmberOS updates itself.

## What is in each release

| File | What it is |
| --- | --- |
| `latest.json` | The list EmberOS reads: version, what's new, and each file's size and SHA-256 |
| `SYSTEM.SFS` | The EmberOS system |
| `VMLINUZ`, `INITRD` | The start-up files |
| `VERSION.TXT` | The version number |
| `Update-EmberOS.exe` | Updates a USB drive from Windows |

Google Chrome and VS Code are not included: EmberOS downloads them from Google and
Microsoft when you first open them.
