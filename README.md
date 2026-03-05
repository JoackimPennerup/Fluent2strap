# Fluent2strap

A Bootstrap 5.3 theme compiled from SCSS variables to align Bootstrap components with a Fluent 2-inspired design language.

## What's included

- `scss/fluent2strap.scss`: the source theme built on Bootstrap SCSS variables and maps.
- `fluent2strap.css`: compiled CSS output from the SCSS source.
- `index.html`: overview demo page for Fluent2strap.
- `components.html`: expanded components validation page with broad component + variant coverage for visual checks.

## Build

```bash
npm install
npm run build:css
```

## Usage

1. Compile `fluent2strap.css` from the SCSS source.
2. Load only `fluent2strap.css` in your page (it already includes Bootstrap styles).
3. Set `data-bs-theme="light"` (WebLight) or `data-bs-theme="dark"` (WebDark) on `<html>` or a container.

```html
<link href="fluent2strap.css" rel="stylesheet" />
<html data-bs-theme="light">
```

Switch mode dynamically by changing `data-bs-theme` at runtime.


## Visual validation

Use Playwright (or your browser) against both `index.html` and `components.html` in light/dark modes to validate component styling.
