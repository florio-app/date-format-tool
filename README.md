# Date & Time Format Preview

**🔗 Live tool: https://florio-app.github.io/date-format-tool/**

A single-file, zero-dependency tool for previewing how dates and times render across locales using the browser's [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) engine.

Built for designers and developers to compare formats side by side and to compose new ones without writing code.

## Features

- **Format gallery** — a curated set of common date, time, and date+time formats, each rendered live for every selected locale.
- **Locale management** — start from the default set, add any locale from the shared `common-translations` list (or type a custom BCP-47 code like `ja-JP`), and remove columns with the `×` button. The chosen locale set is preserved in shareable links.
- **Format constructor** — pick `Intl.DateTimeFormat` options from dropdowns (`weekday`, `year`, `month`, `day`, `hour`, `minute`, `second`, `dayPeriod`, `timeZoneName`, `hour12`) and get:
  - a live preview across all locales,
  - a copyable options object ready to paste into code, and
  - a **shareable deep link** (the "Copy link" button) that encodes the selected options and sample date in the URL, so designers can send a format to developers and testers and have it open pre-configured.
- **Adjustable sample moment** — change the reference date/time, reset to default, or use "now".
- **date-fns reference** — common [date-fns](https://date-fns.org/) token patterns listed for reference.

Samples use `Date.prototype.toLocaleDateString` / `toLocaleTimeString`, so output matches what end users see on their devices (with minor variation by OS / browser ICU version).

## Run locally

It's a single static file — just open it:

```bash
open index.html        # macOS
# or simply double-click index.html
```

No build step, no dependencies.

## Hosting

This repo deploys automatically to **GitHub Pages** on every push to `main` via the workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

To enable it once: in the repo settings go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.

The published site will be available at:

```
https://florio-app.github.io/date-format-tool/
```

## Editing the formats or locales

Everything is driven by plain data arrays near the top of the `<script>` block in [`index.html`](index.html):

- `COMMON_TRANSLATION_LOCALES` — the base list offered in the "Add locale" dropdown (mirrors the shared `common-translations` library).
- `DEFAULT_LOCALE_CODES` — the locales shown as columns on first load.
- `GROUPS` — the format gallery (name + `Intl` options).
- `BUILDER_FIELDS` — the options exposed in the constructor.
- `DATEFNS_PATTERNS` — the date-fns reference table.

Edit those arrays and reload — no tooling required.
