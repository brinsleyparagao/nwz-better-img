# NIBWOZ Better Img

Non-destructive WebP and AVIF optimization for the WordPress Media Library. Originals stay intact, every copy is validated before it is published, and public delivery of the optimized files is optional.

![License: GPL v2 or later](https://img.shields.io/badge/license-GPLv2%2B-blue.svg)
![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b.svg)
![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777bb4.svg)

## Features

- **WebP by default**, with AVIF or "keep original format" (recompression) as alternatives.
- **Never touches the originals.** Copies are written to a temporary file, checked (MIME type, dimensions and SHA-256) and only then published, so a failed conversion never leaves a broken image behind.
- Separate quality per mode, optional maximum width and height with proportional resizing, and a rule for copies that come out larger than the source.
- Automatic optimization of new uploads, a per-image button in the Media Library, a bulk action and a manual "optimize the whole library" action.
- **Background queue** with 1 to 4 images processed at the same time, a live progress monitor and a safe stop button.
- **Optional delivery:** when turned on, WordPress image URLs (`srcset` included) point to the optimized copy that exists; everything else falls back to the original. Off by default, no `.htaccess` rules.
- Works with pull CDNs that keep the image path and can recognize CDN domains that rewrite image addresses.
- Diagnostics of GD and Imagick based on a real encoding test, plus a history of recent processing rounds.
- Verified cleanup: delete every optimized copy at any time, and optionally all plugin data on uninstall.
- Interface in English with a bundled Brazilian Portuguese (pt_BR) translation.

## Requirements

- WordPress 6.4 or later (tested up to 7.1)
- PHP 8.3 or later
- GD or Imagick with WebP support (AVIF needs an image library built with AVIF support)

## Installation

1. Download the latest release ZIP (or clone this repository into `wp-content/plugins/nibwoz-better-img`).
2. In WordPress, go to **Plugins > Add New > Upload Plugin**, choose the ZIP and click **Install Now**.
3. Activate **NIBWOZ Better Img**.
4. Open **Tools > NWZ Better Img**, check **Diagnostics** to see which formats your server supports, then choose the format and quality under **Optimization**.

## Usage

- New uploads are optimized automatically when that option is on.
- To optimize existing images, use **Processing > Re-optimize the whole library**, the bulk action in the Media Library, or the button on each image.
- Turn on **Show optimized images to visitors** only after the copies you need exist. Clear your page and CDN caches after changing it.

## Where the data lives

- Optimized copies: `wp-content/uploads/nwz-better-img/`, mirroring the year/month structure of your uploads.
- Settings: the `nwzbi_settings` option. Processing records: the `{prefix}nwzbi_*` tables.
- Uninstalling keeps everything unless **Delete all data on uninstall** is on. Original files are always kept.

## Privacy

The plugin collects no personal data, sets no cookies, sends no telemetry and contacts no external service. The only HTTP requests are loopback requests from your server to its own `wp-admin/admin-post.php`, signed with your site's salts, used to start the background workers.

## Support

- Knowledge base: https://central.nibwoz.com/knowledgebase
- Email: falecom@nibwoz.com
- Issues and suggestions: use the [Issues](https://github.com/brinsleyparagao/nwz-better-img/issues) tab of this repository.

## License

[GPLv2 or later](LICENSE) © 2026 Brinsley Aragão (NIBWOZ). The bundled Manrope and Changa fonts are licensed under the SIL Open Font License 1.1, which is GPL-compatible (see `assets/nibwoz-ui/fonts/`).
