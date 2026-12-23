# Changelog

## Unreleased

- Version reports and the ping answer name the plugin by its slug, `grav-supertext-translation`: the GitHub repository name in lower case, the identifier Supertext uses for it everywhere (admin plane, platform-api, Plugin Health). It sent `Grav-Supertext-Translation` before; Plugin Health maps the old name, so the installation keeps its history. Requests to the Supertext API keep their User-Agent.
- Tested with Grav 2.2.48 (CI and demo).
- Changed: bundled Supertext SDK 0.7.0 → 0.8.3. Importing a reviewed HTML translation file now accepts a link or image address that is exactly the one in the current source; before, such a segment could be refused as `invalid_markup`. The SDK also brings Supertext's platform API (API v2), which the plugin doesn't use yet.
- Changed: development tooling: PHPUnit 12.5.50, symfony/yaml 7.4.27, PHPStan 2.4.1, Playwright 1.66.1, Semgrep 1.190.0.

## 1.1.0 — 2026-11-26

- Added: Indonesian, Romanian, Thai and Vietnamese (`id`, `ro`, `th`, `vi`) can be chosen as Supertext languages, all with formal and informal address (Supertext SDK 0.7.0).
- Added: **Send configuration to Supertext** on the plugin settings (below *Check again*): sends Supertext the installed plugins and themes (name, version, enabled or not) and every site language with its Supertext language, so Supertext support can help better. Only when clicked, and only while version information is on. In English, German, French and Italian. Bundled Supertext Plugin Health updated to 0.4.0.
- Changed: the plugin's *Documentation* link (`docs` in `blueprints.yaml`) opens the README instead of the installation guide.
- Changed: the screenshots in the guides show real Supertext translations (taken with the live API in CI instead of the stand-in's fixed texts).
- Changed: language lists name Supertext's languages the way Supertext's own language list does, in the interface language: *German (Switzerland)*, *Deutsch (Schweiz)*, *allemand (Suisse)*, *tedesco (Svizzera)* instead of *Swiss High German*, *Schweizer Hochdeutsch*, *allemand suisse*, *alto tedesco svizzero* (likewise *French (Switzerland)*, *English (United States)* …).
- Tested with Grav 2.2.35 (CI and demo; the demo now runs on PHP 8.5).
- Added: tested with PHP 8.6 (the unit tests now run on PHP 8.3 to 8.6).

## 1.0.0 — 2026-11-09

First stable release. Every plugin release is now tested end to end against the live Supertext API (`.github/workflows/e2e.yml`).

### Added

- **Translation review** per target language (Plugins → Supertext Translation → *Supertext language codes* → *Translation review* under the language's list, off by default): translations into a language with review on go through Supertext's review service (Supertext Localization Review), where customers and Supertext linguists correct them on the website with a Chrome extension; corrections come back into Grav with the next translation, and texts translated before keep their (reviewed) wording. Same API key, billing, languages and messages; the other languages keep going directly to Supertext. New setting *Review service* (`review_url`, defaults to Supertext's review service; empty turns review off everywhere; `SUPERTEXT_REVIEW_URL` wins). A language with review on is stored in `language_codes` as `{ code: …, review: true }`; existing settings start with review off. Requests to the review service carry the same User-Agent with the plugin's version (`Grav-Supertext-Translation/<version>`). All four interface languages.
- Export for translation (XLIFF 1.2 or HTML) and import of translated files; Supertext SDK 0.5.0. In the Supertext panel of the page editor: *Export for translation* (file format, languages, *Download file*) downloads the page's texts (content and translated front matter fields); *Import translation* uploads the translated file (at most 10 MB, read in memory only) and writes the language file like a Supertext translation (new ones unpublished; translations edited by hand or not made with Supertext only with *Replace translations edited by hand or not made with Supertext*). Texts whose source changed since the export are skipped unless *Also import texts whose source changed since the export* is ticked; the panel lists imported, skipped, untranslated, broken-formatting and missing texts per page and language. Same right as translating (edit the page). In English, German, French and Italian.
- Support: the Supertext support form is linked in the README, the user guide and GitHub's "New issue" page.
- Docs: a demo movie at the top of the README (`composer docs:movie`), and a narrated install and configuration movie (`composer docs:movie:install`, MP4, not in the repository).

### Changed

- Tested with Grav 2.2.28 (Admin2 2.2.12, API 1.1.16): the demo, CI and the screenshot script now use it instead of 2.2.4; the tests also run on PHP 8.5.
- **Default Supertext languages** (bundled Supertext SDK 0.4.0): a site language you haven't chosen a Supertext language for now uses its default instead of failing: `de` → `de-DE`, `en` → `en-US`, `fr` → `fr-FR`, `it` → `it-IT`, `pt` → `pt-PT`, `zh` → `zh-Hans`, `zh-tw` → `zh-Hant`, `es-es` → `es`. The lists under *Supertext language codes* are preselected with it (*Default for …*), name the languages in your admin language, and only languages without a default (`en-ie`, `de-li`, `gsw`, …) show *— choose —* and *Not mapped*. Saved choices are kept and still win; when saving, only codes Supertext offers are stored (an older list of rows is converted to the current form). If you want Swiss German or another variant, check the lists after updating.
- The plugin now talks to Supertext through the official Supertext SDK for PHP, bundled with the plugin (`lib/supertext-sdk`, nothing extra to install). Translating into several languages still runs in parallel. Requests carry the plugin version in the User-Agent.
- A language pair Supertext doesn't offer now gets its own message naming the two languages, in all four interface languages.
- Version reports, the API key check result and the reachability ping now use [Supertext Plugin Health](https://github.com/Supertext/Commando-Center-Supertext-Translation/tree/main/plugin-health) 0.1.0 (bundled in `lib/supertext-plugin-health`); Supertext SDK updated to 0.3.0. No change for sites: settings and stored state stay as they are.

### Fixed

- A target language Supertext doesn't know is now reported as an unsupported language pair naming the two languages (was: "Supertext could not find the requested file").
- Languages are sent to Supertext only as codes Supertext accepts (bundled Supertext SDK 0.2.1). The plugin no longer guesses a region: guessed codes such as `es-ES`, `sl-SI` or `zh-CN` were rejected by Supertext. A Grav code that is exactly a Supertext code (`de-ch` → `de-CH`, `es`) is used as it is; a bare `de`, `en`, `fr`, `it` or `pt` needs an entry in *Supertext language codes*. The source is always sent without region, from the same entries (`de` → `de-CH` is sent as `de`).
- Formal or informal address is only sent for languages Supertext offers it for; the others (English, Romansh, Albanian, Serbian, Swiss German) get Supertext's default instead of an error.

### Added

- *Supertext language codes* in the settings is now a list of the site's languages, each with a choice of the languages Supertext offers, pre-selected where the Grav code is exactly a Supertext code. Languages without a Supertext language are shown as *Not mapped* in the settings and *not mapped* in the panel, and translating into them gives a clear message ("The language … has no Supertext language yet") while the other languages are translated. **Check your settings after updating:** sites that relied on the automatic region for `de`, `fr`, `it`, `en` or `pt` need to choose it.
- Automatic API key check: every time the settings are saved (and with *Check again*), the plugin checks the key with Supertext and shows the result with its time on the settings page, with the account and API key links when the key is missing or rejected.
- Setting *Send version information to Supertext* (on by default): sends the site URL and the versions of the plugin, Grav, PHP and the Supertext SDK, whether a key is set and the key check result to Supertext when the settings are saved and after an update; never content, the API key or personal data. `SUPERTEXT_VERSION_REPORTS=0` turns it off. A public address, `/api/v1/supertext/ping`, lets Supertext check that the site can be reached (404 while the setting is off).
- French and Italian interface, and German, which was missing: the panel, the settings and the messages from Supertext now follow the user's admin language. The "no API key" and "API key refused" messages now also link to Supertext account sign-up.

## 0.1.0 — 2026-10-07

### Added

- Supertext translation panel in the Admin2 page editor: shows each site language with its state (not translated, up to date, source changed, edited, not from Supertext) and translates the page into the chosen languages at once.
- Translation of the Markdown content block by block, with formatting and links kept inside the sentence; code, images, Twig, shortcodes and alert markers kept as written.
- Translation of front matter fields (default: title, menu label, meta description; configurable).
- New translations are created unpublished (configurable); updates keep a translation's published state and options.
- Protection of edited and hand-made translations: they are only replaced after confirmation.
- Settings: API key (or `SUPERTEXT_API_KEY`), endpoint, source language, Supertext language codes per Grav language, form of address, translated fields, polling.
- API routes `GET /api/v1/supertext/status` and `POST /api/v1/supertext/translate`.
- Retries for the Supertext rate limit (HTTP 429), parallel translation into several languages.
- Railway demo with English, German and French, sample pages and `DEMO_ADMIN_*` / `DEMO_EDITOR_*` accounts.
- Links to create a Supertext account and to generate the API key (supertext.com → Integrations → API, Admin role required) in the API key setting, the panel's "no API key" message, API key error messages and the docs.
- Installation guide, user guide, developer guide with screenshots, and a script to regenerate them.
