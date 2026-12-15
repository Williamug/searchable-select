# Changelog

All notable changes to `livewire-searchable-select` will be documented in this file.

## 3.1.0 - 2026-12-15

- **Requires Popover API** (Chrome 114+, Edge 114+, Firefox 125+, Safari 17+).
- Dropdown now renders in the browser's top layer via the Popover API, so it is no longer clipped or hidden inside modals, flyouts, or parents with `overflow`, `transform`, or their own stacking context (#28).
- Outside clicks close the dropdown via a document listener instead of a full-screen backdrop, so clicking another select opens it in one click.
- Dropdown position, width, and max height are now kept within the viewport; the options list scrolls within the available space.
- Browsers without the Popover API fall back to the previous `x-show` behaviour, without teleporting, so the dropdown may be clipped inside `overflow: hidden` or transformed parents.

## 1.0.0 - 2026-02-15

- Initial release
- Searchable dropdown component for Livewire 3 & 4
- Support for dependent/cascading dropdowns
- Dark mode support
- Custom styling support
- Installation command: `php artisan install:searchable-select`
- Comprehensive test suite with PHPUnit
- GitHub Actions CI/CD workflow
- Full documentation and examples
