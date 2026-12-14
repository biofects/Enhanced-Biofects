# Changelog

All notable changes to Enhanced Biofects are documented here.

## Unreleased

### Fixed

- Declared the dark mode (`modes: dark`), so Home Assistant reports the theme as dark and Dark can be selected in
  Browser settings. Components that follow `darkMode`, such as the Spook panel, no longer draw their light palette.

## V1.1.4 - 2026-08-23

### Fixed

- Kept dropdown menus aligned with their fields inside dialogs by removing the
  surface backdrop filter that changed fixed-position coordinate handling,
  resolving issue #11.

## V1.1.3 - 2026-08-21

### Fixed

- Kept Settings > Apps cards on a subtle dark tint when hovered, resolving
  issue #8.
- Restored contrasting dark teal text and icons on bright primary and secondary
  Material buttons, resolving issue #10.
- Made the current date readable on its turquoise calendar indicator and
  themed the calendar view switcher states.
- Themed integration filters, filter menus, and checkbox dropdown states for
  Home Assistant's modern Web Awesome controls.
- Replaced near-black bright-button content with deep teal and changed white
  unchecked switch rails to dark teal with a cyan thumb.
- Restored bright cyan text and actions on dark notification toasts, including
  the connection-lost message.

## V1.1.2 - 2026-08-20

### Added

- Dark backgrounds for table headers, table bodies, footers, rows, and cells.
- Alternating dark row colors with white table-cell text and themed borders.
- A targeted error treatment for broken integrations with a 3px red border,
  subtle red tint, and red glow.

### Fixed

- Prevented native and custom-card table elements from falling back to white
  backgrounds.
- Made integration setup failures easier to identify, resolving issue #6.
- Documented the Card Mod frontend-module setup required for background images
  on Settings and other non-dashboard pages.
- Corrected the Home Assistant 2026.8 shadow-root path used to style broken
  integration cards.

## V1.1.1 - 2026-08-19

### Added

- Background image support for Settings, Developer Tools, and the sidebar.
- Dark popup, dialog, and bottom-sheet surfaces.

### Changed

- Darkened the sidebar background image to improve text contrast.

## V1.1.0

### Fixed

- Corrected profile-page dropdown colors on recent Home Assistant versions.