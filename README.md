# obs-multi-rtmp
Portable obs-multi-rtmp Plugin for Debian-based Systems

This release provides a precompiled `obs-multi-rtmp` plugin for OBS Studio, allowing simultaneous streaming to multiple RTMP destinations (e.g., YouTube, Twitch, etc.). Built for Debian-based systems (Kali Linux, Ubuntu, Debian Testing) with x86_64 architecture, OBS Studio 30+, and Qt6 (~6.8.2).

***This was tested in Kali.2025.2.amd64***

**Features**:
- Stream to multiple RTMP servers directly from OBS Studio.
- User-friendly dock interface ("Multiple output" under View > Docks).
- Includes locale files for multi-language support.

**Requirements**:
- Debian-based Linux (Kali, Ubuntu, Debian Testing), x86_64 architecture.
- OBS Studio 30 or higher (`obs --version` to check).
- Qt6 runtime libraries: `libqt6core6`, `libqt6gui6`, `libqt6widgets6`.

**Installation**:
1. Install dependencies:
   ```bash
   sudo apt update
   sudo apt install libqt6core6 libqt6gui6 libqt6widgets6 obs-studio

License:
This plugin is licensed under the GNU General Public License (GPL). Source code: https://github.com/sorayuki/obs-multi-rtmp
Notes:

Built on Kali Linux with Qt6 6.8.2+dfsg-6 and OBS Studio 30+.
For other OBS versions or architectures, rebuild from source (see repository link).
See README.txt in the package for detailed instructions.

## Source Code
The plugin is licensed under the GNU General Public License (GPL). Original source: https://github.com/sorayuki/obs-multi-rtmp

## Issues
Report issues on this repository or the original project: https://github.com/sorayuki/obs-multi-rtmp
