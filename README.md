# SubSeeker

<div align="center">

![SubSeeker Logo](logo.png)

**Automatic subtitle downloader for your video files**

[![Version](https://img.shields.io/badge/version-3.1.0-blue.svg)](https://github.com/CinemaLibertad/SubSeeker-3.0-release/releases)
[![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)](https://github.com/CinemaLibertad/SubSeeker-3.0-release)
[![License](https://img.shields.io/badge/license-Commercial-red.svg)](LICENSE)

[Download](https://github.com/CinemaLibertad/SubSeeker-3.0-release/releases) • [Website](https://mssubseeker.22web.org) • [Report Bug](https://github.com/CinemaLibertad/SubSeeker-3.0-release/issues)

</div>

---

## 🎬 About

SubSeeker is a professional subtitle downloader that automatically finds and downloads subtitles for your video files using the OpenSubtitles API. With support for multiple languages and a user-friendly drag-and-drop interface, SubSeeker makes managing subtitles effortless.

## ✨ Features

- 🔍 **Automatic Detection** - Uses video file hash for accurate subtitle matching
- 🌍 **Multi-language Support** - Spanish, English, Portuguese, French, Italian
- 🖱️ **Drag & Drop Interface** - Simple and intuitive user experience
- 💾 **Local Database** - Offline access to previously downloaded subtitles
- 📁 **Batch Processing** - Process entire folders at once
- 🎯 **High Accuracy** - Hash-based matching ensures correct subtitles

## 📥 Installation

### Via Installer (Recommended)

Download the latest installer from [Releases](https://github.com/CinemaLibertad/SubSeeker-3.0-release/releases):

```
SubSeeker_Setup_v3.1.0.exe
```

### Via Winget (Coming Soon)

```powershell
winget install SubSeeker.SubSeeker
```

## 🚀 Quick Start

1. **Launch SubSeeker**
2. **Drag and drop** a video file or folder
3. **Select language** (default: Spanish)
4. **Wait** for automatic download
5. **Done!** Subtitles saved next to your video files

## 💡 How It Works

SubSeeker uses a sophisticated matching system:

1. **Hash Calculation** - Computes unique hash from video file
2. **OpenSubtitles Search** - Queries by hash for exact matches
3. **Fallback Search** - Searches by filename if hash fails
4. **Local Cache** - Saves to database for offline access

## 🛠️ Technical Details

- **Platform:** Windows 10/11 (x64)
- **Framework:** Python + CustomTkinter
- **API:** OpenSubtitles v1
- **Database:** SQLite
- **Version:** 3.1.0

## 📋 System Requirements

- Windows 10 (1809) or later
- Internet connection for subtitle downloads
- ~50 MB disk space

## 📄 License

This software is **commercial/proprietary**. Unauthorized distribution or modification is prohibited.

© 2026 Nick Saver. All rights reserved.

## 🌐 Links

- **Official Website:** [mssubseeker.22web.org](https://mssubseeker.22web.org)
- **GitHub Repository:** [CinemaLibertad/SubSeeker-3.0-release](https://github.com/CinemaLibertad/SubSeeker-3.0-release)
- **Bug Reports:** [Issue Tracker](https://github.com/CinemaLibertad/SubSeeker-3.0-release/issues)

## 🙏 Acknowledgments

- [OpenSubtitles.com](https://www.opensubtitles.com) - Subtitle database API
- CustomTkinter - Modern UI framework
- Python Community

---

<div align="center">

**Made with ❤️ by Nick Saver**

[⬆ Back to top](#subseeker)

</div>
