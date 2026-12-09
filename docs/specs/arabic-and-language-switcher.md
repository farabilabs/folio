# Spec: Arabic interface and English/Arabic language switcher

Status: proposed · Owner: unassigned · Platforms: Windows, macOS, Linux (desktop) and the browser build

## Problem

Folio's interface is English only. The text is written directly in the components (`src/*.tsx`, about 95 strings in
`App.tsx` alone) and in `electron/main.cjs` (dialogs, menus, update messages). Arabic speakers can already read Arabic
PDFs and recognize Arabic scans, but the app around them stays English, left to right.

## Goals

1. A full Arabic translation of the interface, laid out right to left.
2. A language choice in **Settings → General → Language**: *System default*, *English*, *العربية*. It changes the
   language right away, with no restart, and is remembered after restarts.
3. Arabic content works well whatever the interface language: notes, text boxes, AI chat, search, and exports.

## Not in scope (for now)

- Languages other than English and Arabic. The setup must make adding one later a matter of adding a translation file.
- Translating the README, CHANGELOG, release notes, or the built-in sample document.
- Editing existing Arabic text in a PDF in Edit mode (needs glyph shaping that PDFium's text editing doesn't provide).
  Edit mode shows a clear message for that text instead of producing broken letters.

## User experience

- **First launch:** *System default* follows the operating system's language (`app.getLocale()` on desktop,
  `navigator.language` in the browser). Anything other than Arabic falls back to English.
- **Switcher:** a dropdown in Settings → General, above Reading. Each language is shown in its own script
  ("English", "العربية"), so people can find theirs whatever the current language is.
- **Right-to-left layout in Arabic:** the toolbar, sidebar, menus, dialogs, and the Ask AI panel are mirrored. The
  sidebar moves to the right and side panels open from the left. Icons that point in a direction (back/forward,
  previous/next page, chevrons) are flipped. Icons that don't (search, print, zoom) are not.
- **PDF pages are never mirrored.** Page order, two-page spreads, and the page itself keep the document's own
  layout. Right-to-left reading order for two-page spreads could be a later setting.
- **Keyboard shortcuts stay the same keys** (`Ctrl+O`, `H`, `Alt+←` for Back, and so on), with labels shown through
  `keys()` in `src/platform.ts` as today.
- **Numbers:** Western digits (0–9) by default, in both languages. This matches page numbers printed in most PDFs and
  is easy to type in the page field. (Open question 1.)
- **Mixed text:** every place users type or read free text (note box, text boxes, document notes, search field, AI
  question and answer, file names) uses `dir="auto"`, so Arabic reads right to left and English left to right in both
  interface languages.

## Design

### Translations

- New `src/i18n/` folder:
  - `en.ts`: the source catalog. A flat object of keys to strings, for example
    `"toolbar.highlight": "Highlight"`. Grouped by area (toolbar, sidebar, settings, ai, sign, print, errors…).
  - `ar.ts`: typed as `Record<keyof typeof en, Message>`, so `tsc` fails if an Arabic string is missing.
  - `index.ts`: `t(key, params?)`, `useT()` (a React hook that re-renders on language change), `currentLanguage()`,
    `setLanguage()`, and `formatNumber`, `formatDate`, `formatBytes` built on `Intl`.
- **Plurals:** Arabic has six plural forms. Messages that contain a count are objects keyed by
  `Intl.PluralRules` category (`zero`, `one`, `two`, `few`, `many`, `other`). English uses `one`/`other`.
- **Placeholders:** `{name}` syntax. No string concatenation in components: whole sentences go in the catalog, so
  word order can change in Arabic.
- **Shortcut and product names** (`Ctrl+S`, ChatGPT, Claude Code, OpenRouter, PDF) stay untranslated and are passed
  in as placeholders.

### Preference and switching

- Store the choice with `readSetting`/`writeSetting` in `src/preferences.ts` under `folio.language`
  (`"system" | "en" | "ar"`).
- On change: set `<html lang>` and `<html dir>`, notify `useT()` subscribers, and tell the main process over the
  existing preload bridge (`src/desktop.d.ts` gets a `setLanguage` method).
- `index.html` keeps `lang="en"` for the first paint. A small inline script reads the stored setting before React
  starts, so an Arabic user doesn't see the layout flip after loading.

### Main process (`electron/main.cjs`)

- A small catalog (`electron/i18n.cjs`) for the native strings: file dialogs, the application menu on macOS, update
  prompts, "Open with" errors, the local-network warning, and Word conversion messages.
- `package.json` → `build.electronLanguages` currently ships only `en-US`. Add `ar` so Chromium's own text (the
  right-click edit menu, spell check, form controls) appears in Arabic.
- The Windows/Linux title bar overlay (`titleBarOverlay`) sits on the right, so in Arabic the app's own title-bar
  content must leave room for it on the right, not the left. On macOS the traffic lights stay on the left.

### Layout (CSS)

- Convert `src/styles.css`, `src/reading-tools.css`, and `src/print.css` from physical to logical properties:
  `margin-left` → `margin-inline-start`, `left:` → `inset-inline-start:`, `text-align: left` → `start`, `border-left`
  → `border-inline-start`, and so on. This is the largest part of the work. It can ship first, on its own, since it
  changes nothing for English.
- Popovers that are positioned in JavaScript (selection toolbar, page export menu, zoom menu) need their
  horizontal maths checked in RTL.
- Directional icons in `src/icons.tsx` get a `flip` prop applied with `transform: scaleX(-1)` under `[dir=rtl]`.

### Fonts

- Windows (Segoe UI) and macOS (system font with Geeza Pro fallback) already show Arabic. Many Linux setups have
  no Arabic interface font. Bundle **Noto Sans Arabic** (OFL, about 200 KB as variable WOFF2), loaded only when the
  interface is Arabic or Arabic text appears. Add it to `THIRD_PARTY_NOTICES.md`.

### Arabic content (works in both interface languages)

- **Search:** pass pdf.js's `matchDiacritics: false` by default, so a search without tashkeel finds words with it.
  Also make alef forms (أ إ آ ا) and taa marbuta/haa (ة ه) match each other when "Match case" is off.
- **Ask AI:** the Markdown answer container in `AiMarkdown.tsx` gets `dir="auto"` per paragraph. Formulas
  (KaTeX) stay left to right. Answers follow the language of the question, so no prompt changes are needed. Check
  that page citations still render correctly inside right-to-left sentences.
- **Exports:** the Markdown export headings follow the interface language. JSON field names stay English; it is a
  format other tools read.
- **OCR:** Arabic scan language packs already exist. When the interface is Arabic, pre-select Arabic + English in
  Scan languages on first run (with the download size shown, as today), without downloading anything until the user
  confirms.

## Work plan

1. **Logical CSS:** convert every stylesheet, check English renders identically (screenshots before/after).
2. **i18n core:** `src/i18n/`, the preference, `<html dir/lang>`, and a test that every key in `en.ts` exists in
   `ar.ts` and no unused keys remain.
3. **String extraction:** move every user-visible string into `en.ts`, area by area (one pull request per area keeps
   reviews small): toolbar & More menu, sidebar & notes, settings, Ask AI, sign, print, dialogs & errors, main
   process.
4. **Arabic translation:** a native speaker translates and reviews `ar.ts` in context (screenshots of each screen).
5. **RTL fixes:** icons, JavaScript-positioned popovers, title bar overlay, sidebar side.
6. **Arabic content:** search normalization, `dir="auto"` everywhere text is typed, AI panel, Edit mode message.
7. **Packaging:** `electronLanguages`, bundled font, notices.
8. **Docs:** README feature list and screenshots of the Arabic interface.

## Testing

- Extend `npm run smoke` to run once with `folio.language = "ar"` on all three platforms: open a PDF, check
  `document.dir === "rtl"`, open Settings, switch to English without restarting, check the toolbar text changed.
- A catalog check (`scripts/test-i18n.mjs`): matching keys, matching `{placeholders}` in each language, all Arabic
  plural forms present.
- A check that no JSX text node or `aria-label` contains a hard-coded English literal (lint script), so new
  features don't skip translation.
- Manual: an Arabic PDF with tashkeel (search), an Arabic scan (OCR + highlight), mixed Arabic/English notes and
  AI answers, printing, and the title bar on Windows and Linux.

## Open questions

1. Western digits (0–9) or Arabic-Indic digits (٠–٩) in Arabic? Proposed: Western, possibly a setting later.
2. Should two-page spreads read right to left automatically for Arabic documents, or only through a setting?
3. Who translates and reviews the Arabic text, and who keeps it updated as features are added?
