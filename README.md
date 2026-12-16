# NIBWOZ Better Img

Non-destructive WebP and AVIF optimization for the WordPress Media Library: originals stay intact, copies are validated and delivery is optional.

![Latest release](https://img.shields.io/github/v/release/brinsleyparagao/nwz-better-img?label=release) ![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b) ![Tested up to 7.2](https://img.shields.io/badge/tested%20up%20to-7.2-21759b) ![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777bb4) ![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)

## The problem

Large JPEG and PNG files make pages slow. Many image optimizers fix that by overwriting the original files or rewriting the Media Library, so a failed conversion leaves broken or degraded images behind. Removing the optimizer later is just as hard to undo.

## How it works

1. **Queue**: new uploads are queued automatically; existing images are queued with **Optimize the whole library**, the Media Library bulk action or the optimize link and button on each image.
2. **Convert in the background**: a persistent queue converts 1 to 4 images at the same time to WebP (default), AVIF or the original format, with the native WordPress engines, GD and Imagick. Originals and their metadata are never changed.
3. **Validate**: each copy is written to a temporary file and checked (MIME type, dimensions and SHA-256) before it is published in `wp-content/uploads/nwz-better-img/`, mirroring the year/month folders.
4. **Deliver (optional)**: with **Show optimized images to visitors** on, WordPress image URLs, `srcset` included, point to the optimized copy that exists; anything else falls back to the original. Off by default, with no `.htaccess` rules. Pull CDNs that keep the image path work without configuration, and CDN domains that rewrite image addresses can be listed.
5. **Undo**: turn delivery off and delete every optimized copy from the Processing screen. The originals were never touched.

The screens are under **Tools > NWZ Better Img**.

## Security and privacy

- Originals and Media Library metadata are never modified, resized or deleted. A new copy replaces the active one only after it is validated.
- Every action requires the `manage_options` capability and a nonce. Deleting all optimized images also requires typing a confirmation phrase.
- Background workers are started by loopback requests from the server to its own `wp-admin/admin-post.php`, each signed with an HMAC built from the site's salts and valid for a short time.
- Data: the `nwzbi_settings` option, the `{prefix}nwzbi_*` tables and the optimized copies in `wp-content/uploads/nwz-better-img/`.
- External requests: none. No telemetry, nothing is sent to NIBWOZ. The only HTTP requests are the loopback requests to the site itself.
- Deactivating stops the queue and keeps everything. Uninstalling deletes the plugin data only when **Delete all data on uninstall** is on (**Tools > NWZ Better Img > About**). The original images are always kept.
- Source strings in English, with a bundled Brazilian Portuguese (pt_BR) translation and the POT file in `languages/`.
- Each release passes Plugin Check with no errors and no warnings.
- To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Requirements

| Requirement | Version |
|---|---|
| WordPress | 6.4 or later (tested up to 7.2) |
| PHP | 8.3 or later |
| Site type | Single site |
| Latest release | 1.5.4 |

## Installation

1. Download `nibwoz-better-img.zip` from the [latest release](../../releases/latest).
2. In WordPress, go to **Plugins > Add New Plugin > Upload Plugin**, choose the ZIP file and click **Install Now**, then **Activate**.
3. Open **Tools > NWZ Better Img**, check **Diagnostics** to see which formats your server can write, then choose the format and quality under **Optimization** and save.

Main features:
- **Optimization settings**: output format, quality per format, maximum width and height, image engine and automatic optimization of new uploads (**Tools > NWZ Better Img > Optimization**).
- **Delivery**: show the optimized copies to visitors, with optional CDN domains that rewrite image addresses (**Tools > NWZ Better Img > Optimization**).
- **Background processing**: optimize the whole library, follow the live progress monitor, stop safely and delete all optimized images (**Tools > NWZ Better Img > Processing**).
- **Media Library**: optimize link and button on each image, bulk action and the optimized copy details on the attachment screen (**Media > Library**).
- **Diagnostics**: GD and Imagick checked with a real encoding test for each format, plus the server and background worker checks (**Tools > NWZ Better Img > Diagnostics**).

## License

NIBWOZ Better Img is free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License](LICENSE) as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version (GPL-2.0-or-later). It is distributed in the hope that it will be useful, but without any warranty.

The bundled Manrope and Changa fonts are under the SIL Open Font License 1.1, compatible with the GPL; their license texts are in `assets/nibwoz-ui/fonts/`.

Copyright © 2026 Brinsley Aragão / NIBWOZ.

## Company

**NIBWOZ**: hosting, WordPress, domains, development and technical support.

- Website: [nibwoz.com](https://nibwoz.com/) · [About the company](https://nibwoz.com/sobre/)
- E-mail: [falecom@nibwoz.com](mailto:falecom@nibwoz.com)
- Support: [Knowledge base](https://central.nibwoz.com/knowledgebase) · [Open a ticket](https://central.nibwoz.com/submitticket.php?step=2&deptid=1)
- [Privacy policy](https://nibwoz.com/politica-de-privacidade/)

## Author

**Brinsley Aragão**, developer at NIBWOZ.

- GitHub: [@brinsleyparagao](https://github.com/brinsleyparagao)
