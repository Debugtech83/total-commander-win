<h1 align="center">Total Commander - Dual-Pane File Manager for Windows 10/11</h1>

<p align="center"><i>Total Commander is a Windows file manager built around two side-by-side directory panes. The installer places the 64-bit and 32-bit executables on disk and registers the shell verbs and file associations the user selects during setup.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Total Commander on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://debugtech83.github.io/total-commander-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Total Commander is a file manager for Windows that shows two directory listings side by side and moves, copies, compares and packs files between them. It reads and writes archives through its own packer plugins, connects to FTP and SFTP servers, and provides a built-in text viewer, editor and file search. The Windows build runs on Windows 10 and 11 as a desktop application and does not depend on a background service or driver.

The program talks to the Windows filesystem through the standard Win32 file APIs, so it inherits the access rights of the user account that launched it. Shell integration (context menu entries, associations for ZIP and other archives, pinning to the taskbar) is offered as installer options, and the user opts in or out per checkbox. Network connections to FTP, SFTP and WebDAV servers are configured by the user in the connection manager; the product ships no default servers and no telemetry endpoint.

## Capabilities

* Displays two independent directory trees in a single window and copies or moves entries between them with F5 and F6.
* Packs and unpacks ZIP, 7Z, TAR, GZ, RAR (read) and CAB archives through internal packer DLLs in the plugins folder.
* Connects to FTP, FTPS, SFTP and WebDAV servers and transfers files in either direction with a queued background copy.
* Searches file contents across a directory tree with the built-in Find Files dialog, including regular expression and archive-content search.
* Compares two files by content with the internal Compare By Content tool and two directories with the synchronize-directories view.
* Generates checksums (MD5, SHA-1, SHA-256, CRC32) and writes them to a sidecar file for later verification.
* Exposes a command-line interface, `TOTALCMD64.EXE /O /T`, so scripts and shortcuts can open a specific folder in a new tab.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 7 SP1 or later | Windows 10 22H2 / Windows 11 23H2 |
| CPU | x86 1 GHz | x64 dual-core 2 GHz |
| RAM | 256 MB | 1 GB |
| Network | Not required for local use | Broadband for FTP/SFTP transfers |
| Storage | 30 MB for program files | 200 MB with plugins and thumbnails |
| Architecture | 32-bit or 64-bit executable | 64-bit executable with x64 plugins |

## Edition Comparison

| Edition | License | Price (per user) | Update channel | Best for |
|---|---|---|---|---|
| Trial | 30-day, unrestricted | 0 EUR | Manual | Evaluating before purchase |
| Single-user | Perpetual, one person | 42 EUR | Manual download | One workstation |
| Multi-user (5 seats) | Perpetual, 5 people | 168 EUR | Manual download | Small offices |
| Multi-user (10 seats) | Perpetual, 10 people | 294 EUR | Manual download | Departments |
| Site license | Perpetual, one organization | Quote from vendor | Manual download | Large organizations |

Pick the trial to test archive and FTP workflows before paying. Choose a multi-user tier when more than two people on the same site need the same version and license key, and request a site license only when headcount makes per-seat pricing impractical.

## Configuration Reference

Total Commander stores its configuration under the user profile by default; a portable run keeps the same files next to the executable in `wincmd.ini`.

| Path | Purpose |
|---|---|
| `%APPDATA%\GHISLER\wincmd.ini` | Main settings file: layout, key bindings, viewer and editor paths |
| `%APPDATA%\GHISLER\wcx_ftp.ini` | Saved FTP and SFTP connection profiles and passwords |
| `%APPDATA%\GHISLER\` | Default location for `totalcmd.key`, `tcignore.txt` and toolbar files |
| `%LOCALAPPDATA%\GHISLER\` | Per-user cache for thumbnails and temporary unpack directories |
| `%PROGRAMFILES%\totalcmd\Plugins\` | Installed packer, file system and lister plugins |
| `%PROGRAMDATA%\GHISLER\` | Shared configuration when the installer is run in all-users mode |

## Everyday Usage

* Press F5 to copy the selected files from the active pane to the pane on the other side, then confirm the target path in the dialog.
* Open the Net menu, choose FTP Connect, and pick a saved profile to mount a remote directory as a third pane.
* Highlight two files, one in each pane, and click Compare By Content to open the diff viewer with a highlighted mismatch list.
* Drag a folder onto the toolbar's Pack button to create a ZIP, 7Z or TAR archive with the selected compression method.

## FAQ

### Can I run Total Commander from a USB stick without installing it?
Yes. Copy the program folder to the stick, create an empty `wincmd.ini` beside `TOTALCMD64.EXE`, and the program will read and write its settings from that file instead of `%APPDATA%`.

### Does it support SFTP or only plain FTP?
Both. The built-in connection manager handles FTP and FTPS, and SFTP is available through the bundled SFTP plugin registered from the plugin manager.

### How do I open an archive without unpacking it first?
Press Enter or double-click the archive in the active pane. Total Commander mounts it as a virtual directory, and you can copy individual files out or edit them in place via the temporary extract folder.

### Can two windows of the program run at once?
Yes. Launch with `TOTALCMD64.EXE /O` to reuse the existing window, or start the executable again without the switch to open a second instance with its own pane layout.

## Notes

Total Commander and Ghisler are trademarks of Ghisler Software GmbH. Windows is a trademark of Microsoft Corporation. Pricing and edition details reflect the vendor's published terms and may change between releases.