# IG Helper (Mobile Reconstruct)

[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-IG%20Helper-brightgreen)](https://greasyfork.org/zh-CN/scripts/566062-ig-helper-mobile-reconstruct)
[![Version](https://img.shields.io/badge/version-1.0.2--mobile--reconstruct-blue)](https://github.com/PhantomZheng/ig-helper/releases)
[![License](https://img.shields.io/badge/license-GPLv3-green)](LICENSE)

> **A Tampermonkey userscript** that enhances Instagram mobile web browsing experience with convenient media download capabilities.
>
> Forked from [IG Helper](https://greasyfork.org/zh-CN/scripts/404535-ig-helper) by SN-Koarashi. This version focuses on mobile web adaptation and multi-image/video batch download.

## ✨ Features

### 1️⃣ Download Current Media
- Download the currently visible image or video with one click
- Automatically resolves the highest available resolution

### 2️⃣ Batch Download
- Open a modal to view all media resources in a post (images & videos)
- Select individual items or download all at once
- Preview thumbnails before downloading

### 3️⃣ Full-Screen Viewer
- View images/videos in a distraction-free full-screen overlay
- Works with both single and multi-media posts

### 4️⃣ Smart API Fallback
- Automatically tries **4 different API strategies** to fetch media data
- Supports both GraphQL and REST endpoints
- Falls back gracefully when Instagram blocks a specific endpoint

## 📦 Installation

### Prerequisites
- Install a userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (recommended) or [Violentmonkey](https://violentmonkey.github.io/)

### Install from Greasy Fork (Recommended)
👉 [Click here to install](https://greasyfork.org/zh-CN/scripts/566062-ig-helper-mobile-reconstruct)

### Install from GitHub (Raw)
👉 [Install directly from GitHub](https://raw.githubusercontent.com/PhantomZheng/ig-helper/main/src/ig-helper.user.js)

## 🚀 Usage

1. Open [Instagram](https://www.instagram.com) in your mobile browser or desktop browser
2. Navigate to any post (photo, carousel, or reel)
3. Hover over / tap the media area — you'll see a floating toolbar with 3 buttons:

| Button | Icon | Action |
|--------|------|--------|
| ![Download](src/assets/dl-icon.svg) | ⬇️ | Download current media |
| ![Batch](src/assets/batch-icon.svg) | 📑 | Open batch download modal |
| ![View](src/assets/view-icon.svg) | 🔍 | Open full-screen viewer |

## ⚠️ Disclaimer

- This script interacts with Instagram's internal APIs. **Use at your own risk.**
- Extensive usage, especially with batch download or API calls, **may trigger Instagram's automated bot detection**, which could result in account warnings, temporary blocks, or account suspension.
- This project is for **educational purposes only**. Please respect Instagram's Terms of Service.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Notes
- The script is developed and tested on **Chrome + Tampermonkey**
- Due to Instagram's dynamic rendering, page layouts may vary across users. All development is based on the author's view; some users may experience compatibility issues.

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.

## 🙏 Credits

- Original [IG Helper](https://greasyfork.org/zh-CN/scripts/404535-ig-helper) by **SN-Koarashi (5026)**
- jQuery (CDN) for DOM manipulation
- Tampermonkey API for userscript capabilities
