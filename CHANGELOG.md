# Changelog

All notable changes to NIBWOZ Better Img. Versions follow the `Version` header of the plugin.

## [1.5.4] - 2026-12-16
### Added
- Releases on GitHub are published automatically when a version tag is pushed, with the release notes and the installation ZIP attached.

## [1.5.3] - 2026-12-16
### Added
- Security policy (SECURITY.md) with private channels for reporting vulnerabilities.

### Changed
- Tested up to WordPress 7.2.
- The plugin header declares the license with its SPDX identifier, GPL-2.0-or-later. The license itself is unchanged.
- The LICENSE file carries the unmodified text of the GNU General Public License version 2.
- The repository README now describes the problem the plugin solves, how it works, security and privacy, requirements and installation.

## [1.5.2] - 2026-12-06
### Changed
- License kept as GPLv2 or later; the license change published in 1.5.1 was withdrawn.

## [1.5.1] - 2026-12-06
### Changed
- Plugin URI now points to the public GitHub repository, which also has a README.

## [1.5.0] - 2026-11-30
### Changed
- Interface updated to NIBWOZ UI 1.4.0. The About section follows the standard layout of all NIBWOZ plugins: development, support and documentation, about NIBWOZ, storage and connections, and an Uninstall card with its own "Save preference" button.
- The uninstall preference keeps the same option and the same behavior.

## [1.4.0] - 2026-11-30
### Changed
- Interface updated to NIBWOZ UI 1.3.0. Fields (number, select, text area and the confirmation field) and help texts keep the same look even when the theme, other plugins or the server environment add their own admin CSS. Select boxes are 40 px tall on small screens too.
- Focused fields show only the blue border; buttons keep the keyboard focus outline.

## [1.3.1] - 2026-11-30
### Changed
- Processing monitor: the files being converted are listed one per line instead of on a single line separated by dots.

## [1.3.0] - 2026-11-23
### Changed
- Interface updated to NIBWOZ UI 1.2.0. Confirmations (settings saved, images queued, queue stopped and others) appear as a short message in the center of the screen that fades out; errors stay as fixed notices. Busy buttons show a spinning update icon.
- The result parameters are removed from the address after display, so reloading the page does not repeat the message.

## [1.2.1] - 2026-11-22
### Changed
- Plugin Check: documented the remaining direct writes to the plugin's own table and the use of the core `https_local_ssl_verify` filter. No functional changes.

## [1.2.0] - 2026-11-22
### Added
- Prepared for the WordPress.org plugin directory: English source strings, bundled pt_BR translation and POT file, GPLv2 license file.
- New interface based on the NIBWOZ UI kit 1.1.0, with a single Save button in the sidebar and an unsaved-changes indicator.

### Changed
- Database queries use prepared identifiers, file operations use the WordPress filesystem functions and all output is escaped.
- The plugin starts on `init`, so translations load at the right time.
- Fewer queries: the library scan and the inventory prime the attachment metadata cache, and the temporary-file sweep uses a single query.

## [1.1.23] - 2026-11-21
### Changed
- Accessible field names, no extra queries on public pages and faster delivery.

[1.5.4]: ../../releases/tag/v1.5.4
[1.5.3]: ../../releases/tag/v1.5.3
