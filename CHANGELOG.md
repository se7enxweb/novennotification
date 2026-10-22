# Changelog

## 0.9.2 (2026-10-21)

- Updated: The Users notifications admin tab shows an icon (`Icon=bell` in
  `settings/menu.ini.append.php`), drawn by the admin4 design.
- Fixed: The tab is shown as selected on the extension's own pages (the views
  named a navigation part that menu.ini did not define).
- Fixed: The group selector keeps a siteaccess given in the URL, such as `/admin`.
- Updated: The package is published as `se7enxweb/novennotification` and
  replaces `eab/novennotification`; it requires PHP 8.0 or later.
- Updated: `ezinfo.php` (class `novennotificationInfo`, UTF-8) and the new
  `extension.xml` state the version, license and website.
- Added: `LICENSE` with the GNU General Public License v2.0 text.
- Updated: Modern README with installation, configuration and examples.

## 0.9.1 (2016-02-27)

- Fixed: The digest handler is no longer called statically.

## 0.9.0

- Added: Editing of a user's digest settings, and the Composer package.
