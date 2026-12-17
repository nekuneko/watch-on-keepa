<div align="center">
<img src="docs/icon.png" alt="Watch on Keepa logo" width="84" height="84">
<h1>Watch on Keepa</h1>
<p>A lightweight extension for Firefox and Firefox for Android that adds a context menu option and a toolbar button to Amazon product pages and links, allowing you to instantly view a product's price history chart on <a href="https://keepa.com">Keepa</a>.</p>

<p>
<img src="https://img.shields.io/badge/Firefox-140%2B-orange?logo=firefoxbrowser&logoColor=white" alt="Firefox 140+">
<img src="https://img.shields.io/badge/Firefox%20for%20Android-142%2B-orange?logo=firefoxbrowser&logoColor=white" alt="Firefox for Android 142+">
<img src="https://img.shields.io/badge/Manifest-V2-blue" alt="Manifest V2">
<img src="https://img.shields.io/badge/License-MIT-green" alt="License: MIT">
</p>
</div>

---

## Features

- **Desktop & Android Support:** Works via right-click context menu on desktop Firefox and via the toolbar/extensions button on both desktop and **Firefox for Android**.
- **Works Directly on Links & Thumbnails:** Right-click any product link or image in Amazon search results, carts, or order lists—no need to open the product page first.
- **One-Click Page Lookup:** Right-click anywhere inside an Amazon product page and select **Watch on Keepa (K)** (or press `K` while the context menu is open), or simply tap the extension icon.
- **Adjacent Tab Opening:** Opens the Keepa chart right next to your active tab for seamless browsing.
- **Automatic ASIN & Domain Detection:** Extracts the 10-character ASIN from `/dp/`, `/gp/product/`, `/gp/aw/d/`, `/gp/offer-listing/`, `/d/`, or `/ASIN/` URLs and maps the corresponding Keepa country code automatically.
- **Fallback Text Search:** If triggered without a direct product ASIN in the URL, it searches Keepa using your highlighted text or link text.
- **Supported Amazon Stores:** `.com`, `.co.uk`, `.de`, `.fr`, `.co.jp`, `.ca`, `.it`, `.es`, `.in`, `.com.mx`, `.com.br`, `.com.au`, and `.nl` (all Keepa-supported locales).
- **Zero Bloat & Privacy-First:** Uses minimal permissions (`activeTab` and `contextMenus` only), zero data collection, no trackers, and no content scripts injecting into Amazon.

---

## Screenshots

| Product Page Context Menu | Direct Link Context Menu | Instant Keepa Price History |
| :---: | :---: | :---: |
| ![Product Context Menu](docs/context-menu.png) | ![Link Context Menu](docs/link-context-menu.png) | ![Keepa Chart](docs/keepa-result.png) |

## Installation

### Option 1: Firefox Add-ons Store (Recommended)
Install the signed extension directly from **[Mozilla Add-ons (AMO)](https://addons.mozilla.org/en-US/firefox/addon/watch-on-keepa/)** *(works on both Desktop Firefox and Firefox for Android)*.

### Option 2: Download from GitHub Releases
1. Go to the **[Releases](https://github.com/nekuneko/watch-on-keepa/releases)** page of this repository.
2. Download the latest `watch-on-keepa-vX.X.X.zip` package.
3. Load it in Firefox via `about:debugging` -> **This Firefox** -> **Load Temporary Add-on...** (or install it permanently in Firefox Developer Edition / Nightly / ESR with `xpinstall.signatures.required` set to `false`).

### Option 3: Local / Development
1. Clone or download this repository to your local machine.
2. Open Firefox and navigate to `about:debugging`.
3. Click **This Firefox** in the left sidebar.
4. Click **Load Temporary Add-on...** and select the `manifest.json` file.


## Usage

1. Open any supported Amazon store (e.g., `amazon.es` or `amazon.com`).
2. **Desktop:** Right-click directly over a product link/thumbnail, anywhere on a product page, or on highlighted text and click **Watch on Keepa (K)** (or press `K`).
3. **Android / Toolbar:** Open a product page and tap the **Watch on Keepa** button from the extensions menu.

## Disclaimer

**Watch on Keepa** is an independent, unofficial third-party browser extension. It is **not** affiliated with, endorsed by, sponsored by, or in any way officially connected with **Keepa** (`keepa.com`), **Amazon**, or any of their subsidiaries or affiliates.

All product names, logos, trademarks, and registered trademarks—including **Keepa** and **Amazon**—are the property of their respective owners. Their use in this project is strictly for identification and descriptive purposes only.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
