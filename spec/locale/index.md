# Locale implementation status

Status of `spec/locales-for-global-sharing-with-svelte/` for this repo, updated when that spec is
implemented or re-verified here.

## Locales (52)

The canonical locale is `en-gb-oxendict`. Derived English locales: `en-gb`, `en-001`, `en-us`
(`bin/derive-locales`). Every other locale is an AI translation (not yet reviewed by a fluent
speaker); the full list with names is the "Locales" section of `README.md`, and the 15 locales of
`spec/locales-for-global-sharing-with-svelte/locales.tsv` are all present.

## Bhojpuri codes

`bho-001` and `bho-in` use Bhojpuri's own ISO 639-3 code. Their text is copied from `bh-001`
(the older code, which names the Bihari group), which stays published.

## Locale directory names

Every directory under `locales/` is named `<language>-<region>`: a lower-case ISO 639 language code,
a hyphen, then a lower-case region code (`cy-gb`, `de-de`) or the UN M.49 code `001` for the
international "World" edition of a language (`en-001`, `fi-001`). There are no bare language
directories such as `locales/en/`. The one canonical locale, `en-gb-oxendict`, adds an
orthography variant after the region and is the only name with a third part.

## Path convention

English locales use `locales/<code>/topics/<english-slug>/`. Every other locale translates **both**
the `topics` directory name (for example `témata`, `トピック`, `subiecte`) and each topic slug into its
own language and script, derived from the translated H1: drop parentheticals, lower-case, replace
runs of non-letter/mark/digit characters with a hyphen, keep native script. Relative links
(`../<slug>/`) and index links use the locale's own names; `.locale-peer-id` links the same topic
across locales. The site's sync step maps each translated topics directory back to `topics/` so
routes stay `/<locale>/topics/<slug>/`.

## Routes

- A locale is served at exactly one URL prefix, its own directory name: `/<language>-<region>/`
  (`/cy-gb/`, `/en-001/`). There are no bare-language aliases: `/en/` is a 404, not a redirect.
  Topic pages are `/<locale>/topics/<slug>/`; the locale also has `contents/`, `topics/` and
  `search/`.
- The root `/` redirects, once, on a first visit, to the locale that best matches the browser's
  language (`navigator.language`, then `navigator.languages`). Tags are normalised
  (`cy_GB` = `cy-GB` = `cy-gb`). The first of these that exists wins: the exact locale (`en-US` →
  `/en-us/`); the language's international locale (`en-AU` → `/en-001/`, `de-AT` → `/de-001/`); any
  other locale in that language. With no match the visitor stays on the default locale
  (`en-gb-oxendict`). A language never redirects to a bare-language path.
- A locale the visitor already chose (stored by the locale picker) takes precedence over the browser
  language, and a locale named in the URL takes precedence over both.
- The locale picker follows the URL: opening `/de-001/…` from a link shows German whatever locale
  was stored. The address bar is the source of truth.
- Implemented in `src/lib/locales.js` `matchLocale()` and the root `src/routes/+layout.svelte`.

## What this pass did

1. **Verified structure** for every locale: `bin/test` passes (every topic has `index.md`,
   `.locale-peer-id`, and a `README.md` symlink; peer-id counts match across all locales), and a
   full cross-locale link scan found zero broken `../<slug>/` references.

2. **Fixed dialect-guidance gaps** in `bin/derive-locales`'s `en-gb-oxendict` → `en-us` transform
   (see the "Guidance" section of the spec). It was missing these word pairs, present in the book's
   actual content: `cancelled/cancelling` → `canceled/canceling`, `labelled/labelling` →
   `labeled/labeling` (including compounds with no leading word boundary, e.g. `relabelling` →
   `relabeling`), `behaviour(s)` → `behavior(s)`, `neighbour(s)` → `neighbor(s)`, `theatre(s)` →
   `theater(s)`, `enrolment` → `enrollment` / `enrol` → `enroll`. Re-ran `bin/derive-locales` after
   the fix; `en-us`, `en-gb`, `en-001` are now regenerated and consistent. Checked for the reverse
   problem (a stray `-ise`-family spelling in the `en-gb-oxendict` master that should be `-ize`) and
   found none — every `-ised`/`-ising`/`-isation` match in the master is a word that is spelled
   `-ise` in both dialects (`advise`, `revise`, `surprise`, `arise`, `promise`, `raise`, `premise`,
   `enterprise`, `crisis/crises`, `fundraising`), not a missed alternation.

3. **Added `zh-cn`** (Chinese, China): scaffolded (`.locale-peer-id` copied per-topic from `zh-001`,
   root `locales/zh-cn/.locale-peer-id` copied from the shared root peer-id every other locale's
   root `index.md` uses) and populated by copying `zh-001`'s content verbatim. Both `zh-001` and
   `zh-cn` use simplified script, and this book covers no Mainland-China-specific subject matter, so
   an independently-authored `zh-cn` translation would read the same as `zh-001` in practice — see
   the maintainer skill's "locale relationships" section for the full reasoning and the caveat for
   if that stops being true. `bin/derive-locales` now re-derives `zh-cn` from `zh-001` on every run,
   the same way it already re-derives `cy-001` from `cy-gb`.

## Not done in this pass

- The `spec/locales-for-global-sharing-with-svelte/index.md` "Bug fixes (regression watch-list)"
  section describes bugs and fixes in a *site's* Svelte/routing code (ASCII-only slug regexes,
  hardcoded English UI chrome, canonical-only home pages, hardcoded link-extraction phrases,
  locale-agnostic header wordmark) — those apply to `public-value-metrics.github.io` (this repo's
  companion site, in `public-value-metrics.github.io/`), not to this book repo's content. That
  site already implements the described fixes (dynamic locale discovery, `i18n.js` UI-chrome
  translation, per-locale `+layout.server.js` title override, intro-block link extraction, `[^/]+`
  slug regexes) — built before this spec file arrived here, independently converging on the same
  fixes it describes. Every locale, `zh-cn` included, has a `LOCALE_LABELS` entry in that site's
  `src/lib/locales.js`, a UI-strings block in `src/lib/i18n.js` and vendored content (`node
  bin/sync-content.mjs`); see `AGENTS/locales.md` for the checklist when adding one.
- `cy-gb`/`cy-001` and `zh-001` were not removed even though they're outside `locales.tsv`'s exact
  15-locale list — pruning completed translations wasn't asked for, and the spec doesn't state
  the list is exhaustive/exclusive for every repo it was pushed to (the same `locales.tsv` is
  identical across several sibling repos in this project family, which reads as a shared baseline
  rather than a strict per-repo ceiling). Revisit if that reading is wrong.
