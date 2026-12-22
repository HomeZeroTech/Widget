# HomeZero Widget Generator — Lovable Build Instructions

## Project Brief

Build a **widget configuration tool** that allows HomeZero partners to visually configure embeddable lead-capture widgets and copy the resulting HTML embed code. The tool generates `<hz-embed>` tag configurations with all required `data-*` attributes. A live preview panel shows exactly how the widget will look on a partner's website as they configure it.

This tool replaces the "Pico Widget Generator" prototype at `flowmatchwidgetgenerator.lovable.app`. It must have a significantly more complete configuration surface and an accurate live preview.

> **What changed 22 December 2026 (read first — newest revision):**
> - **"Already a customer" checkbox.** `data-show-existing-customer="true"` (default off) adds a second checkbox under the CTA button(s). `data-partner-name` fills the default text ("Ik ben al klant van Voorbeeld BV"); without it the text is "Ik ben al klant". `data-existing-customer-text` (optional) replaces the whole text. Never required, independent of the consent checkbox.
> - **Where it shows.** Classic mode always; scan mode only while the current selection has a CTA with action `flow` (hidden for `pico`/`booking` only). Never in booking or brochure mode or on the confirm screen.
> - **URL.** The leadflow URL gets `existingcustomer=true` or `false`. The parameter is absent when the option is off or the checkbox is hidden. It is not sent to Pico or to calendar URLs.
>
> **What changed 6 August 2026:**
> - **`data-tile-display="none"` hides the tile selector in scan mode.** Previously only booking mode could do this (`data-show-tiles="none"`), so a single-measurement scan widget had to ship a `<style>hz-embed [data-tile-selector]{display:none!important;}</style>` block alongside the embed code. That workaround must be removed from the generator: emit the attribute instead. The tile still drives the CTA target, and the first tile is auto-selected when `data-tiles-default` is absent. Also note `data-title` needs no such handling — an empty or omitted title renders no header at all, so simply leave the attribute out.
> - **Name fields in every mode.** `data-show-name="true"` renders first name + last name as a fixed pair (never individually toggleable) and now works in **scan, classic, booking and brochure** — previously brochure only. The new `data-name-required="true"` makes both mandatory; without it they stay optional and may be left blank.
> - **Names are passed on.** In scan and classic the values are appended to the leadflow URL as `Firstname` and `Lastname` — that exact capitalisation, per the start-scan URL spec; empty values are omitted. External calendars (`data-pass-to-url`, CTA2 `action="booking"`) receive lower-case `firstname`/`lastname`, matching the `phone`/`email` already sent there. The Pico payload (CTA2 quick contact, brochure) carries `Firstname`/`Lastname`.
> - **Label suffix follows the mode.** Scan and booking append "(Optioneel)" to non-required name labels because their other fields do; classic and brochure add nothing. When required, both labels get a `*`.
> - **Name placeholders are configurable.** `data-firstname-placeholder` and `data-lastname-placeholder` follow the same rule as every other placeholder: an explicitly-set value (including `""`) overrides, an absent attribute keeps the language default. Surface them as advanced fields under the name toggle.
> - **Submitted values are trimmed.** Leading/trailing whitespace is stripped before a value is appended to the leadflow or calendar URL, and a whitespace-only field counts as empty and is omitted entirely — so no empty `Firstname=` or `Email=` ever appears. This now also covers the email field in scan/classic/booking, which was previously passed through untrimmed. Phone keeps its stricter rule: all whitespace removed (`06 12 34 56 78` → `0612345678`). Mirror this in the preview's generated-URL output.
>
> **What changed 5 August 2026:**
> - **Static consent text above the CTA.** `data-consent-text` renders a fixed line of copy directly below the consent checkbox and above the CTA button — the "by continuing you accept our terms" pattern, where nothing has to be ticked. Supports the same inline markdown links `[label](url)` as the checkbox (class `embed-consent-link`), allows multiple links in one string, and works in all modes (`scan`, `classic`, `booking`, `brochure`). Purely informational: no validation, not passed to the leadflow URL. Rendered at the same size as the input labels (12px / weight 500 / line-height 150% / `#132039`).
> - **Host-CSS hardening.** `.embed-title`, `.embed-subtitle` and `.embed-consent-text` now force `border: 0` and `padding: 0`, so a partner theme styling bare elements (e.g. `h2 { border-bottom: 1px solid }`) can no longer draw a stray grey rule inside the widget. Mirror this in the preview: never let the generator's own page CSS style bare `h2`/`p` inside the preview surface.
>
> **What changed 30 June 2026:**
> - **Per-measurement & combination CTA *texts*** (not just URLs). CTA1/CTA2 labels can now be set per tile (`data-tile-{key}-cta1-text` / `-cta2-text`), per combination (`data-cta1-combo-text` / `data-cta2-combo-text`) and globally (`data-cta1-text` / `data-cta2-text`). Resolution order: **combo → tile → global**.
> - **CTA icons (optional leading icon per CTA).** A base64 SVG can be placed on each CTA, with the same precedence: per-tile (`data-tile-{key}-cta1-icon-svg` / `-cta2-icon-svg`), per-combination (`data-cta1-combo-icon-svg` / `data-cta2-combo-icon-svg`) and global (`data-cta1-icon-svg` / `data-cta2-icon-svg`). No default icon — text-only when unset. Size is fixed by the stylesheet (18×18); supplied `width`/`height` are stripped.
> - **Checkbox link.** `data-checkbox-title` now supports inline markdown links `[label](url)`, rendered as real anchors (class `embed-checkbox-link`).
> - **Block styling.** The widget can paint its own card: `data-bg-color`, `data-bg-opacity` (0–1, background only), `data-block-radius`, `data-block-padding`, `data-block-border` (full CSS shorthand; use `solid`/`none`).
> - **Customisable input placeholders** for every field (`data-*-placeholder`); an explicitly-set (even empty) value overrides the default.
> - See `upgrade_Lovable_6augustus.md` for the partner-facing embed reference of these additions.
>
> **What changed in the previous revision:**
> - **Unified dual-CTA model.** Scan mode now supports **1 or 2 CTAs that route to two different leadflows** per measurement. CTA2 is no longer Pico-only: it can route to a HomeZero leadflow (`flow`) or an external calendar (`booking`), per-tile, per-combination, or a global fallback.
> - **AI-chat is now a separate text link** (not a button, not the CTA2 slot). Controlled by `data-ai-chat-show` (default **false**) + `data-ai-chat-text`. Shown as a centered underlined link under the bottom CTA, only when `window.ChatWidget` is present.
> - **Selection modes are explicit:** tiles = single or multi, **dropdown = single only**, tags = single or multi.
> - **Config validation + guaranteed fallback:** misconfigurations log a `console.warn` and degrade gracefully; HomeZero leadflows always pass through the offline.html connectivity fallback, external calendars open directly.

---

## Tech Stack

- **Framework:** React (Vite)
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui
- **State:** React useState / useReducer (no external state library needed)
- **Fonts:** Inter (Google Fonts)
- **Icons:** Lucide React
- **No backend required** — everything is client-side

---

## Application Layout

The application has a **three-column layout**:

```
┌─────────────────────────────────────────────────────────────┐
│  HEADER: "HomeZero Widget Generator"  [logo]                │
├──────────┬──────────────────────────┬───────────────────────┤
│          │                          │                       │
│  LEFT    │    CONFIG PANEL          │   LIVE PREVIEW        │
│ SIDEBAR  │    (scrollable)          │   (sticky)            │
│          │                          │                       │
│ Widget   │  ┌──────────────────┐    │  ┌─────────────────┐  │
│ type     │  │ Section 1        │    │  │                 │  │
│ selector │  │ Section 2        │    │  │  Widget preview │  │
│          │  │ Section 3        │    │  │  (pixel-perfect)│  │
│          │  └──────────────────┘    │  └─────────────────┘  │
│          │                          │                       │
│          │  [GENERATE EMBED CODE]   │  [Embed code output]  │
│          │                          │                       │
└──────────┴──────────────────────────┴───────────────────────┘
```

**Column widths:**
- Left sidebar: `240px` fixed
- Config panel: flexible, `min-width: 340px`, `max-width: 520px`
- Live preview: flexible, fills remaining space, `min-width: 360px`

**On mobile (< 768px):** Stack vertically — config panel on top, preview below, sidebar collapses to a horizontal tab bar.

---

## Left Sidebar

### Widget Type Selector

Shows 4 widget types as clickable cards. Active type has a primary-colored border. Clicking a type switches the config panel and updates the live preview.

```
┌─────────────────────┐
│  Widget type        │
├─────────────────────┤
│ ▣  Postcodeflow     │  ← "scan" mode
│ 📅  Afspraak plannen │  ← "booking" mode
│ 📄  Brochure         │  ← "brochure" mode
│ ▤  Klassiek         │  ← "classic" mode (advanced)
└─────────────────────┘
```

Each card shows:
- Icon (use Lucide icons)
- Name
- One-line description

Widget type definitions:

| Type key | Name | Description | Icon |
|---|---|---|---|
| `scan` | Postcodeflow | Maatregel kiezen + adres → leadflow(s) | `MapPin` |
| `booking` | Afspraak plannen | Afspraak inplannen via externe tool | `Calendar` |
| `brochure` | Brochure download | E-mailadres → brochure per mail | `FileText` |
| `classic` | Klassiek (geavanceerd) | Bestaande widget configuratie | `Settings` |

---

## Config Panel

The config panel is divided into collapsible **sections** using accordion components. Each section has a header and toggles open/closed. All sections are open by default on first load.

The sections differ per widget type:

### Sections for all types: `scan`, `booking`, `brochure`

1. **Stijl** (Style)
2. **Inhoud** (Content — title, subtitle)
3. **Producten** (Products/tiles) — shown for scan; optional toggle for booking/brochure
4. **Velden** (Form fields)
5. **Knoppen** (Buttons/CTAs)
6. **AI-chat link** (scan mode only — optional)
7. **Geavanceerd** (Advanced — installer, context, tracking)

Classic mode shows a simplified view with raw attribute editing.

---

## Config Panel — Section Details

### Section 1: Stijl (Style)

These are the **only** style attributes settable via the embed code. Everything else (card background, fonts, input styling, label colors, card radius) is fixed in `embed-styles.css`.

| Field | Component | Notes |
|---|---|---|
| Primaire kleur | Color picker + hex input | Default: `#2A6DF4`. Drives primary button fill, tile-selection accents, the **secondary CTA outline**, and the AI-chat link color. Sanitized server-side via `sanitizeColor()`; invalid colors fall back to `#2A6DF4`. `data-color` |
| Kleurverloop (gradient) | Toggle + two color pickers | When enabled, shows "Van kleur" and "Naar kleur". **Emit both or neither** — a single stop is ignored by the widget and yields no gradient. Applies to the **selected-tile background only**; the CTA button always uses the solid `data-color`. `data-gradient-from` / `data-gradient-to` |
| Tekstkleur op knop | Color picker, empty = automatic | Overrides the WCAG-calculated `--contrast-color` used for CTA text/icon, tag chips, checkbox tick and selected-tile text. Leave empty to keep the automatic choice. Invalid values are ignored by the widget with a console warning. `data-cta-text-color` |
| Knop afronding | Slider (0–24px) + label "px" | Default: 10. Applies to both CTAs. `data-button-radius` |
| Taal | Segmented control: NL / EN / DE | Default: NL. Drives field labels, the "(Optioneel)" suffix and validation messages. `data-language` |
| Link openen | Toggle: "In nieuw tabblad" | Default: off. `data-open-new-tab` |

**Blok-styling (kaart)** — optional sub-group "Eigen kaart-stijl". When enabled the widget paints its own panel; when all left empty the widget stays transparent (inherits the host page).

| Field | Component | Notes |
|---|---|---|
| Achtergrondkleur | Color picker + hex | `data-bg-color`. Any valid CSS color; invalid values ignored. |
| Achtergrond-transparantie | Slider 0–1 (step 0.05) | `data-bg-opacity`. Affects **background only** (via `color-mix`); text/buttons stay fully opaque. Only meaningful together with `data-bg-color`. |
| Hoekafronding (kaart) | Slider 0–40px | `data-block-radius`, e.g. `18px`. |
| Binnenmarge | Slider/number px | `data-block-padding`, e.g. `24px`. Defaults to `20px` when a background is set. |
| Rand | Width slider + color + style select | Emit as a single `data-block-border` CSS shorthand, e.g. `1px solid #16a34a`. **Style options: `solid` / `none` only** (dashed/dotted intentionally removed). `none` (or width 0) ⇒ emit `data-block-border="none"`. |

### Section 2: Inhoud (Content)

| Field | Component | Notes |
|---|---|---|
| Titel | Text input | Optional. `data-title` |
| Subtitel | Text input | Optional. `data-subtitle` |

### Section 3: Producten (Products)

This section is the most complex. It allows the partner to build their tile/dropdown list and wire each measurement to its leadflow(s).

**Header:** "Productopties" with a toggle to enable/disable the entire section. When disabled, no selector is shown and the widget goes straight to the address field.

**Weergave-stijl** (display style) — radio group at the top of the section. Each style also has a **selectie-modus**:

| Value | Label | Selection | Attribute (scan) | Attribute (booking) |
|---|---|---|---|---|
| `large` | Grote tegels (standaard) | single **of** multi | `data-tile-display="large"` (default, omit) | `data-show-tiles="large"` |
| `dropdown` | Dropdown | **single only** | `data-tile-display="dropdown"` | `data-show-tiles="dropdown"` |
| `tags` | Tags / chips | single **of** multi | `data-tile-display="tags"` | `data-show-tiles="tags"` |
| `none` | Geen kiezer tonen | n.v.t. — één maatregel | `data-tile-display="none"` | `data-show-tiles="none"` |

- **`none` — hiding the selector.** For a single-measurement widget where the visitor has nothing to choose. The tile still resolves the CTA target; when `data-tiles-default` is absent the widget auto-selects the first tile. **Never emit a `<style>` block to hide the selector** — a hand-rolled `hz-embed [data-tile-selector]{display:none!important}` next to the embed code used to be the only way in scan mode, and it must now be replaced by this attribute. The embed output should be a single `<hz-embed>` element plus the one shared `<script>` tag, nothing else.
- **Selectie-modus** (single / multi) maps to `data-tiles-max-select`: **single = `1`**, **multi = `0`** (unlimited) or a number > 1.
- **Dropdown is single-select only.** The widget forces `data-tiles-max-select="1"` for dropdown and logs a warning if you set anything else. In the generator, hide the multi option when `dropdown` is selected.
- **Important:** Scan mode uses `data-tile-display`; booking mode uses `data-show-tiles` (different name — same values).

**Label veld:** Text input for the label above the selector. Default: "Producten". Generated as `data-tiles-label="..."`. To render **no** label (e.g. when the title already asks the question, like Feenstra's "Waarin ben je geïnteresseerd?"), emit `data-tiles-label=""` (explicit empty string is respected).

**Tile list:**

Show a list of configurable tiles. Each row:
```
[drag handle] [icon preview] [name field] [primary URL] [2e CTA URL toggle] [delete]
```

- **Maximum depends on the display style.** Only `large` is capped: that grid is a fixed 4-column row (2 columns below 379px), so `renderTileLargeGrid()` renders the first 4 and drops the rest. `dropdown` and `tags` are lists that scroll and wrap, and take **as many measures as you configure** — the parser no longer truncates.
- In the UI, hard-cap at 4 only while `large` is selected. Warn rather than silently drop when the partner switches from `dropdown`/`tags` (with more than 4 measures) to `large`, because the surplus would disappear from the widget without any message.
- Minimum: 1 tile (when section enabled)
- **Add tile button:** opens a modal to pick from the supported icon types

**Add tile modal:** Grid of all supported product icons with Dutch labels. Clicking one adds it and pre-fills `data-tile-{key}-title` with the default Dutch label.

**Per-tile configuration (expanded row):**

| Field | Component | Notes |
|---|---|---|
| Label | Text input | Tile display name. `data-tile-{key}-title` |
| Primaire flow URL | URL input | CTA1 target for this measurement (the "offerte"-flow). `data-tile-{key}-url` |
| 2e CTA flow URL | URL input (collapsible) | CTA2 target for this measurement (the "adviesgesprek"-flow). Reveal via toggle "Aparte 2e CTA per maatregel". `data-tile-{key}-cta2-url`. Leave empty to fall back to the global 2e CTA URL; if neither exists, CTA2 is hidden for that measurement → automatically **1 button**. |
| CTA1-tekst (deze maatregel) | Text input (collapsible) | Override of the CTA1 label when only this tile is selected. `data-tile-{key}-cta1-text`. Empty ⇒ falls back to the global `data-cta1-text`. |
| CTA2-tekst (deze maatregel) | Text input (collapsible) | Override of the CTA2 label for this tile. `data-tile-{key}-cta2-text`. Empty ⇒ falls back to the global `data-cta2-text`. |
| CTA1-icoon (deze maatregel) | File upload + AI button | Optional leading icon on CTA1 for this tile, base64 SVG in `data-tile-{key}-cta1-icon-svg`. No icon when empty. See "AI Iconen Genereren". |
| CTA2-icoon (deze maatregel) | File upload + AI button | Optional leading icon on CTA2 for this tile, base64 SVG in `data-tile-{key}-cta2-icon-svg`. |
| Booking URL (legacy) | URL input (collapsible, advanced) | `data-tile-{key}-booking-url`. **Legacy single-button switch:** when set and selected, CTA1 itself becomes a booking button (opens this URL directly) and uses `data-cta1-text-booking`. Prefer the new "2e CTA flow URL" for dual-flow. Show a deprecation hint. |
| Standaard geselecteerd | Checkbox | Adds key to `data-tiles-default` |
| Aangepast tegel-icoon | File upload + AI button | Custom **tile** SVG icon (the icon in the selector, not on the CTA), base64 in `data-tile-{key}-icon-svg`. Built-in icon used as fallback. See "AI Iconen Genereren". |

**Supported icon types** (show in add modal with icons):

```
solarpanels     → Zonnepanelen
heatpump        → Warmtepomp
airconditioning → Airco
homebattery     → Thuisbatterij
carcharger      → Laadpaal
floorinsulation → Vloerisolatie
wallinsulation  → Spouwmuurisolatie
roofinsulation  → Dakisolatie
glassinsulation → Glas / HR++
gasboiler       → CV-Ketel
advicescan      → Advies scan
advisormodule   → Adviseur / Advies
solarboiler     → Zonnestroomboiler
general         → Algemeen
```

**Key vs. display name — two separate things.**

- The **key** is technical: it forms the attribute names (`data-tile-{key}-url`), selects the built-in icon, and is what the leadflow receives in `Tiles=` and `PrimaryTile=`. It must match `[a-z0-9]+` and should not be surfaced in the configurator UI.
- The **display name** is free text set with `data-tile-{key}-title`, and it is the only thing the visitor reads. When the attribute is absent the widget falls back to the raw key, so **always emit a title**.

The names above are the defaults to pre-fill in the configurator. Give every selected measure an editable **"Weergavenaam"** field pre-filled with its default, and emit `data-tile-{key}-title` whenever it is set — which, per the point above, should be always. This lets a partner use their own terminology (e.g. "Zonnestroomboiler" instead of "Zonneboiler") without touching the key, so the icon and the leadflow parameters stay intact.

**Only the keys listed above have a built-in icon.** Any other key — including `ems`, `meterkast` and short forms like `zon`, `airco`, `batterij`, `laadpaal` or `advies` — falls back to the generic `general` icon. For those, supply your own artwork via `data-tile-{key}-icon-svg`. There is no alias mechanism in the widget: the icon is looked up on the exact key (`measurementIcons[tile.key] || measurementIcons.general`).

### CTA-routing logic (read carefully — this is the core)

The widget resolves CTA targets at click time based on the current selection (`resolveCtaTarget`). Precedence:

**CTA1** (primary, always present when a tile is selected):
- 1 selected → that tile's `data-tile-{key}-url`.
- >1 selected → `data-cta1-combo-url` (a single combination leadflow). If omitted, falls back to the first selected tile's URL **and logs a warning**.
- Legacy: if the single selected tile has `data-tile-{key}-booking-url`, CTA1 becomes a direct booking button to that URL.

**CTA2** (secondary, optional; `data-cta2-show="true"`), depends on `data-cta2-action`:
- `"flow"` → HomeZero leadflow. Target: 1 selected → `data-tile-{key}-cta2-url` else `data-cta2-url`; >1 selected → `data-cta2-combo-url` else `data-cta2-url`. **Full validation + offline.html fallback.**
- `"booking"` → external calendar (Calendly/Google). Same target precedence, but the URL **opens directly** in a new tab (passes phone/email), **no address required, no offline.html fallback**.
- `"pico"` (legacy) → direct-contact lead via the Pico API; requires `data-pico-key`.

**CTA2 auto-visibility:** for `flow`/`booking`, CTA2 only shows when a target resolves for the current selection. Measurements without a 2e-CTA target render only CTA1. This is how "1 of 2 CTA's per maatregel" works — no extra flag needed.

**Reusing one leadflow everywhere:** set a single `data-cta2-url` (e.g. a generic "plan adviesgesprek" leadflow or a direct Calendly link) and leave per-tile/combo URLs empty. Every measurement then shows the same secondary CTA.

**CTA labels & icons (separate from routing).** The *text* and *icon* of each CTA resolve independently from the *URL*, but with the same shape:

- **CTA1 text:** >1 selected → `data-cta1-combo-text` else `data-cta1-text`; 1 selected → `data-tile-{key}-cta1-text` else `data-cta1-text`; else `data-cta1-text`.
- **CTA2 text:** >1 selected → `data-cta2-combo-text` else `data-cta2-text`; 1 selected → `data-tile-{key}-cta2-text` else `data-cta2-text`; else `data-cta2-text`.
- **CTA1/CTA2 icon:** identical precedence with `*-combo-icon-svg` / `data-tile-{key}-cta{n}-icon-svg` / `data-cta{n}-icon-svg`. Icons are optional — when nothing resolves the CTA is text-only.

So a partner can give e.g. Warmtepomp its own button text *and* icon, a "combinatie"-label when multiple measurements are picked, and a generic global fallback for everything else — all without touching the routing URLs.

**Generator scenarios to support (all expressible):**
1. *Feenstra (dropdown, dual-flow per maatregel):* `data-tile-display="dropdown"`, `data-tiles-max-select="1"`, per tile `-url` + `-cta2-url`, `data-cta2-show="true"`, `data-cta2-action="flow"`. One measurement without `-cta2-url` → shows a single button.
2. *Multi-select met combinatie-flows:* `data-tile-display="large"` (multi), per tile `-url`, `data-cta1-combo-url` for >1, `data-cta2-action="flow"` + global `data-cta2-url` (reused).
3. *Secundaire CTA altijd naar agenda:* `data-cta2-action="booking"`, global `data-cta2-url="https://calendly.com/..."`.

### Section 4: Velden (Form fields)

The available fields differ by widget type.

**Scan mode fields:**

| Toggle | Label | Attribuut | Sub-opties |
|---|---|---|---|
| Adresveld | Adresveld (altijd aan) | — | Format: "Nederlands" (`data-address-format="dutch"`, standaard → Postcode + Huisnummer + Toevoeging) / "Internationaal" (`data-address-format="international"`) / "Google autocomplete" (`data-google-search="true"` + `data-country="nl"`). |
| Naamvelden | Voor- en achternaam | `data-show-name="true"` | Altijd één toggle voor **beide** velden — nooit los aan te zetten. Sub-toggle: "Verplicht" → `data-name-required="true"` (maakt allebei verplicht). Werkt in alle modi. Positie: ná het adres en vóór telefoon/e-mail (booking en brochure hebben geen adres, dus daar bovenaan). Placeholders zijn instelbaar via `data-firstname-placeholder` / `data-lastname-placeholder` (defaults per taal: Jan/de Vries, John/Smith, Max/Müller) — zelfde expliciet-versus-afwezig-regel als de andere placeholders. Labels en foutmeldingen liggen vast. |
| Mobielveld | Mobiel nummer | `data-show-phone="true"` | Sub-toggle: "Verplicht" → `data-phone-required="true"`. Niet-verplicht toont label "(Optioneel)". |
| E-mailveld | E-mailadres | `data-show-email="true"` | Sub-toggle: "Verplicht" → `data-email-required="true"`. Niet-verplicht toont label "(Optioneel)". |
| Toestemmingsvak | Toestemming checkbox | `data-checkbox-title="..."` | Sub-toggle: "Verplicht" → `data-checkbox-required="true"`. Verkorte sleutel: `data-checkbox-shorttitle="..."` (meegestuurd als URL-param `checkboxtitle`). **Inline link:** `data-checkbox-title` ondersteunt markdown `[label](url)`, bv. `Ik ga akkoord met de [privacyverklaring](https://homezero.nl/privacy)` → gerenderd als echte link (class `embed-checkbox-link`). |
| Toestemmingstekst | Tekst boven de CTA | `data-consent-text="..."` | Statische regel **onder de checkbox, boven de CTA-knop** — voor passief akkoord ("Door hieronder door te gaan accepteert u onze [algemene voorwaarden](https://homezero.nl/voorwaarden)."). Zelfde inline markdown `[label](url)`, meerdere links toegestaan, link-class `embed-consent-link`. Onafhankelijk van de checkbox: los of samen te gebruiken. Geen validatie, niet meegestuurd naar de leadflow-URL. Leeg/afwezig = niet gerenderd. Surface als een multiline tekstveld (textarea) met een hint dat markdown-links mogen. |
| Al klant-vinkje | Toon vinkje Ik ben al klant | `data-show-existing-customer="true"` | Tekstveld "Partnernaam" → `data-partner-name`; optioneel "Eigen tekst" → `data-existing-customer-text` (vervangt de hele tekst, markdown `[label](url)` mag). Alleen voor widgettypes `scan` en `classic`. Staat onder de CTA-knop(pen), nooit verplicht, meegestuurd als URL-param `existingcustomer=true\|false`. |

> The "(Optioneel)" suffix is added automatically by the widget for any shown-but-not-required phone/email field, translated per `data-language`.

**Placeholders (per veld, optioneel).** Each input's placeholder can be overridden. Rule: an **explicitly-set** attribute (even an empty string `""`) overrides the default; an **absent** attribute keeps the default. Surface these as advanced "Placeholder" text fields under each field toggle.

| Attribuut | Default |
|---|---|
| `data-address-placeholder` | taalafhankelijk |
| `data-postcode-placeholder` | `1234AB` |
| `data-huisnummer-placeholder` | `1` |
| `data-toevoeging-placeholder` | `A` (zet `""` om leeg te tonen) |
| `data-street-placeholder` | taalafhankelijk |
| `data-housenumber-placeholder` | taalafhankelijk |
| `data-zipcode-placeholder` | taalafhankelijk |
| `data-city-placeholder` | taalafhankelijk |
| `data-phone-placeholder` | `0612345678` |
| `data-email-placeholder` | `jandevries@gmail.com` |
| `data-firstname-placeholder` | language default (`Jan` / `John` / `Max`) |
| `data-lastname-placeholder` | language default (`de Vries` / `Smith` / `Müller`) |

**Booking mode fields:**

| Toggle | Label | Sub-options |
|---|---|---|
| Mobielveld | Mobiel nummer | Sub-toggle: "Verplicht" (default on) |
| E-mailveld | E-mailadres | Sub-toggle: "Verplicht" |
| Doorgeven aan booking URL | Velden meesturen | Adds `data-pass-to-url="true"` |

**Brochure mode fields:**

| Toggle | Label | Sub-options |
|---|---|---|
| Naamvelden | Voor- en achternaam | `data-show-name="true"` — see the shared row in Section 4; no longer brochure-only |
| Mobielveld | Mobiel nummer | `data-show-phone="true"` |
| E-mailveld | E-mailadres (altijd aan) | Always required in brochure mode |

### Section 5: Knoppen (Buttons/CTAs)

#### Scan mode — unified CTA system

**CTA 1 (hoofd — altijd zichtbaar):**

| Field | Component | Notes |
|---|---|---|
| Knoptekst | Text input | Default: "Bereken wat je bespaart". `data-cta1-text` (legacy alias `data-cta1-text-scan` still read). For Feenstra: "Direct een offerte". Global fallback label. |
| Knoptekst (booking, legacy) | Text input | Default: "Plan een gratis adviesgesprek". `data-cta1-text-booking`. Only used by the legacy per-tile `booking-url` switch. |
| CTA1-icoon (globaal) | File upload + AI button | Optional leading icon (base64 SVG) used as the global fallback for CTA1. `data-cta1-icon-svg`. |
| Combinatie-flow URL | URL input | Shown when selection-mode is multi. `data-cta1-combo-url` — target when >1 tile selected. |
| Combinatie-tekst | Text input (multi only) | CTA1 label when >1 tile selected. `data-cta1-combo-text`. Falls back to `data-cta1-text`. |
| Combinatie-icoon | File upload (multi only) | CTA1 icon when >1 tile selected. `data-cta1-combo-icon-svg`. |

**CTA 2 (secundair — optioneel):**

Toggle "Secundaire CTA" → `data-cta2-show="true"`. When enabled:

| Field | Component | Notes |
|---|---|---|
| CTA 2 tekst | Text input | Default: "Direct contact (30 sec)". For Feenstra: "Adviesgesprek aanvraag". `data-cta2-text`. Global fallback label. |
| CTA 2 icoon (globaal) | File upload + AI button | Optional leading icon (base64 SVG) used as the global fallback for CTA2. `data-cta2-icon-svg`. |
| CTA 2 actie | Segmented control | "Leadflow" (`flow`) / "Externe agenda" (`booking`) / "Direct contact (Pico)" (`pico`). `data-cta2-action` |
| ↳ Globale 2e flow URL | URL input (flow/booking) | `data-cta2-url`. Fallback target for all measurements + for combinations. For `booking`, a Calendly/Google Calendar URL. |
| ↳ Combinatie 2e flow URL | URL input (flow/booking, multi only) | `data-cta2-combo-url`. Target for CTA2 when >1 tile selected. |
| ↳ Combinatie 2e tekst | Text input (multi only) | CTA2 label when >1 tile selected. `data-cta2-combo-text`. Falls back to `data-cta2-text`. |
| ↳ Combinatie 2e icoon | File upload (multi only) | CTA2 icon when >1 tile selected. `data-cta2-combo-icon-svg`. |
| ↳ Adres overslaan | Toggle (alleen bij Pico) | `data-contact-skip-address` |
| ↳ Pico API key | Password (alleen bij Pico) | `data-pico-key` (lives in Advanced; warn here if empty) |

**`data-cta2-action` values:**
- `"flow"` — HomeZero leadflow with address fields + offline.html fallback. Target precedence: per-tile `data-tile-{key}-cta2-url` → `data-cta2-combo-url` (multi) → global `data-cta2-url`.
- `"booking"` — external calendar; opens directly in a new tab, no fallback, passes phone/email only. Same target precedence.
- `"pico"` — direct-contact via Pico API. Requires `data-pico-key`.
- ~~`"ai-chat"`~~ — **deprecated.** Still works (maps to the AI-chat link) but the generator must use Section 6 instead.

> **Per-measurement 1 or 2 CTAs:** you don't toggle this manually. With `flow`/`booking`, CTA2 hides automatically for any selected measurement that has no resolvable 2e-CTA target.

**Booking mode CTAs:**

| Field | Component | Notes |
|---|---|---|
| Knoptekst | Text input | Default: "Plan een afspraak". `data-cta1-text` |
| Booking provider | Dropdown | calendly / google / microsoft / hubspot / acuity / other. `data-booking-provider` |
| Booking URL | URL input | Required. `data-booking-url` |

**Brochure mode CTAs:**

| Field | Component | Notes |
|---|---|---|
| Knoptekst | Text input | Default: "Stuur mij de brochure". `data-cta1-text` |
| Bevestigingstekst | Text input | Default: "De brochure is onderweg!". `data-success-message` |

### Section 6: AI-chat link (scan mode only)

A standalone, centered, underlined **text link** below the bottom CTA — not a button. Used to point visitors to the on-page HomeZero AI chat assistant (e.g. "Of chat met Fleur de Ai adviseur").

| Field | Component | Notes |
|---|---|---|
| AI-chat link tonen | Toggle | Default **off**. `data-ai-chat-show="true"` |
| Link tekst | Text input | Default: "Of chat met onze AI adviseur". `data-ai-chat-text` |

Behavior note to show in the UI: *"De link verschijnt alleen op pagina's waar de HomeZero AI chat widget (`window.ChatWidget`) geladen is. Klikken roept `ChatWidget.open()` aan."* The widget detects ChatWidget via 5s polling and the `hz-chatwidget-ready` / `hz-chatwidget-removed` custom events.

### Section 7: Geavanceerd (Advanced)

| Field | Component | Notes |
|---|---|---|
| Installer ID | Text input | `data-installer` |
| Context | Text input | `data-context` |
| Pico API key | Password input | Scan (CTA2=pico) + brochure. `data-pico-key` |
| Pico omgeving | Segmented control: Production / Acceptance | Default: production. `data-pico-env` |
| Pico flow ID | Text input | UUID. Optional — auto-extracted from tile URL when omitted. `data-pico-flow-id` |

---

## Live Preview Panel

The live preview renders a **pixel-perfect React component** that looks exactly like the actual widget rendered in `embed.js`. It updates in real-time as config options change.

### Preview wrapper

Light gray background with subtle shadow, simulating an embedded widget on a white website. Label above: "Live preview — zo ziet de widget er uit op jouw website". Device toggle: `[Desktop]` (480px) / `[Mobile]` (375px).

### Preview components to build (React)

#### `WidgetPreview` (wrapper)
Applies `--primary-color`, `--primary-gradient`, `--button-radius` as CSS variables.

#### `TileSelector` (scan mode)
Renders one of three variants based on display style:
- **large:** 4-column full-width grid, radio circle (top-right), 2×2 on mobile.
  - Hover: border turns to `var(--primary-color)` only — **no background tint on hover**.
  - Selected: `background: color-mix(in srgb, var(--primary-color) 8%, #fff)`, `border: 2px solid var(--primary-color)`, `color: var(--primary-color)` (text in primary color, NOT white).
- **dropdown:** single trigger showing the selected icon in a **grey rounded badge** + name; options list with the same icon badge per row and a checkmark on the selected row. Single-select.
- **tags:** chip multi-select — selected items appear as colored pills (icon + name + ×). Chip style: `background: var(--primary-color)`, `color: var(--contrast-color)` (WCAG-dynamic, see below).

#### `AddressField` (scan + classic mode)
```
Dutch: [Postcode] [Huisnummer] [Toevoeging] in a row
International: [Straat] [Huisnummer] then [Postcode] [Stad]
Google: single text input with search icon
```

#### `NameFields` (all modes)
```
Props: nameRequired, showOptionalSuffix, language

Two text inputs side by side in one row (ids: firstname, lastname) — always rendered together,
never one without the other. Labels + placeholders come from the language table:
  nl: Voornaam / Jan      · Achternaam / de Vries
  en: First name / John   · Last name / Smith
  de: Vorname / Max       · Nachname / Müller
Placeholders are configurable via data-firstname-placeholder / data-lastname-placeholder, with
the language value as default. Surface them as advanced "Placeholder" fields under the name
toggle, exactly like the phone/email placeholder fields. Labels and error messages are fixed.

Position: after the address block and before phone/email. Booking and brochure have no address
block, so they end up at the top of the form.
Label suffix: `*` when nameRequired; otherwise "(Optioneel)" in scan/booking and nothing in
classic/brochure — match whatever the other labels in that mode already do.

Values are trimmed before being sent; a whitespace-only field is treated as empty, so it is
neither accepted as a filled-in required field nor appended to the URL.
```

#### `ContactFields` (scan + booking mode)
Renders phone and/or email inputs. Non-required fields show a "(Optioneel)" suffix on the label. Both shown → side-by-side grid.

#### `DualCTA` (scan mode)
```
Props: cta1Text, cta2Text, showCta2, cta2Resolvable, primaryColor, gradient?, buttonRadius

Primary button: full width, gradient or solid primary color, rounded. Text color: var(--contrast-color) — auto-picked for WCAG contrast (white or #132039).
Secondary button: full width, TRANSPARENT background, 1.5px solid primary-color border,
  #132039 text (dark navy — NOT primary color). Hidden when !cta2Resolvable for current selection.
Spacing: 8px between buttons.
```

#### `AiChatLink` (scan mode)
```
Props: text, primaryColor, visible

Centered, underlined text link in primary color, 14px, below the bottom CTA.
Only rendered when visible (simulate window.ChatWidget presence with a preview toggle).
```

#### `SingleCTA` (booking + brochure mode)
Single full-width button.

#### `ConfirmScreen` / `CheckboxField`
As before — confirm screen is center-aligned with a checkmark in a primary-color circle; checkbox matches `embed-styles.css`.

The "already a customer" `CheckboxField` (scan + classic) renders under the CTA button(s) and above the AI-chat link:
same checkbox style, unchecked, no asterisk. Default text per language (`{partner}` = partner name):
`nl` "Ik ben al klant van {partner}" / "Ik ben al klant", `en` "I am already a customer of {partner}" /
"I am already a customer", `de` "Ich bin bereits Kunde von {partner}" / "Ich bin bereits Kunde".

#### `ConsentText` (all modes)
```
Props: text, primaryColor

A <p> rendered between CheckboxField and the CTA block — the LAST element before the button(s).
Not rendered at all when text is empty.
Style (matches .embed-consent-text): 12px, weight 500, line-height 150%, color #132039,
  margin: 0 0 16px 0, padding 0, border 0 — i.e. the same size as the input labels.
Links (class embed-consent-link): primary color + underline, target="_blank" rel="noopener noreferrer".

Parse `[label](url)` with the same helper used for the checkbox label — build text nodes and
anchors, never innerHTML. Reject any URL that is not http(s): render the raw `[label](url)`
markdown as plain text instead of a link (mirrors the widget's isSafeUrl behaviour).
Multiple links per string must work.
```

### Live preview tile icons

Use **inline SVG** copied from the `measurementIcons` object in `embed.js`. Must match exactly. Do not substitute Lucide icons.

### Styling the live preview — key values to match

- Input border: `1px solid #dadee7`, radius `8px`, padding `12px`
- Inputs: `14px`, weight `500`. Labels: `12px`, weight `500`, color `#132039`
- Optional-suffix: weight `400`, color `#7585a3`
- Validation message: `14px`, color `#b91c1c`
- Primary button: `16px`, weight `500`, padding `13px 40px`, no box-shadow. Text: `var(--contrast-color)` (WCAG auto).
- Secondary button (outline): transparent bg, `1.5px solid var(--primary-color)`, text `#132039` (dark navy — NOT primary color)
- AI-chat link: `14px`, weight `500`, underline, `color: var(--primary-color)`, centered, `margin-top: 12px`
- Dropdown icon badge: `32×32`, radius `8px`, background `#f0f2f5`
- Hover (buttons/link): `opacity: 0.8`
- **`--contrast-color` (WCAG dynamic):** Auto-calculated at init. Picks `#ffffff` or `#132039` — whichever gives the higher WCAG contrast ratio against the button background. Used for: primary button text and icon, small-tile selected text, tag-chip text, checkbox checkmark.

  **One variable, several backgrounds.** The CTA button, tag chips, checkbox tick, selected dropdown row and confirm icon are all painted with the solid `data-color`; the **selected tile is the only element that uses the gradient**. Because a single variable serves all of them, evaluate the contrast against the primary colour *and* both gradient stops, then pick the option whose **lowest** ratio is highest — never the average, which is readable in the middle and fails at the edges. The CTA is 16px at weight 500, which is not WCAG "large text", so the threshold is **4.5:1**. The widget stays silent when that is unreachable — it simply applies the best available colour — so **flagging a too-low ratio is the configurator's job**: show the computed ratio next to the colour pickers and warn there when it drops below 4.5:1.

  **`data-cta-text-color` overrides it.** When the partner sets an explicit colour, skip the calculation entirely and use that value; the widget does the same and does not check the contrast of a manually chosen colour. Offer it as an advanced "Tekstkleur op knop" field, defaulting to empty (= automatic), and warn in the UI when the chosen colour drops below 4.5:1 against either stop.

  ```ts
  function relativeLuminance(hex: string): number {
    hex = hex.replace('#', '');
    const [r, g, b] = [0, 2, 4].map(i => {
      const c = parseInt(hex.slice(i, i+2), 16) / 255;
      return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
    });
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
  }
  const ratio = (a: number, b: number) =>
    (Math.max(a, b) + 0.05) / (Math.min(a, b) + 0.05);

  // stops = [primary] for a solid button, [from, to] for a gradient
  function getContrastColor(stops: string[]): { color: string; ratio: number } {
    const lums = stops.map(relativeLuminance);
    const worst = (text: string) =>
      Math.min(...lums.map(l => ratio(l, relativeLuminance(text))));
    const dark = worst('#132039'), light = worst('#ffffff');
    return dark >= light
      ? { color: '#132039', ratio: dark }
      : { color: '#ffffff', ratio: light };
  }
  // ratio < 4.5 → show an accessibility warning in the configurator
  ```

---

## Embed Code Generator

Below the config panel, show the generated code with a copy button.

### Code generation rules

1. Only include attributes that differ from defaults (keep code clean)
2. Always include `data-mode` and `data-color`
3. For tiles: include all configured `data-tile-*` attributes grouped per tile
4. The script tag points to `https://homezerotech.github.io/Widget/Acceptance/embed.min.js` for testing; for live use the partner switches `/Acceptance/` to `/Production/`. Surface this as a "Omgeving: Acceptatie / Productie" toggle.
5. Pretty-print one attribute per line, 2-space indentation
6. Syntax-highlight attribute names/values

### Generated code format — Feenstra example (dropdown dual-flow)

```html
<!-- HomeZero Widget — Postcodeflow -->
<hz-embed
  data-mode="scan"
  data-color="#e8762a"
  data-button-radius="24px"
  data-open-new-tab="true"
  data-title="Waarin ben je geïnteresseerd?"
  data-tile-display="dropdown"
  data-tiles-max-select="1"
  data-tiles-label=""
  data-tiles-default="airco"
  data-tile-airco-title="Airco"
  data-tile-airco-url="https://.../start?id=...&flow=offerte-airco"
  data-tile-airco-cta2-url="https://.../start?id=...&flow=advies-airco"
  data-tile-batterij-title="Thuisbatterij"
  data-tile-batterij-url="https://.../start?id=...&flow=offerte-batterij"
  data-tile-batterij-cta2-url="https://.../start?id=...&flow=advies-batterij"
  data-tile-solarboiler-title="Zonnestroomboiler"
  data-tile-solarboiler-url="https://.../start?id=...&flow=offerte-boiler"
  data-cta1-text="Direct een offerte"
  data-cta2-show="true"
  data-cta2-action="flow"
  data-cta2-text="Adviesgesprek aanvraag"
  data-address-format="dutch"
  data-show-email="true"
  data-ai-chat-show="true"
  data-ai-chat-text="Of chat met Fleur de Ai adviseur"
></hz-embed>
<script defer src="https://homezerotech.github.io/Widget/Acceptance/embed.min.js"></script>
```

### Copy button behavior
On click: copy via `navigator.clipboard.writeText()`, change label to "✓ Gekopieerd!" for 2s, revert.

---

## State Model

```typescript
interface WidgetConfig {
  mode: 'scan' | 'booking' | 'brochure' | 'classic';

  // Style
  color: string;            // hex, default "#2A6DF4"
  gradientFrom?: string;
  gradientTo?: string;
  buttonRadius: number;     // px, default 10
  language: 'nl' | 'en' | 'de';
  openNewTab: boolean;

  // Content
  title: string;
  subtitle: string;

  // Tiles
  tiles: TileConfig[];
  tilesDefault: string[];          // pre-selected keys
  tilesEnabled: boolean;
  tileDisplay: 'large' | 'dropdown' | 'tags';
  selectionMode: 'single' | 'multi';   // → tilesMaxSelect (single=1, multi=0). Forced 'single' for dropdown.
  tilesLabel: string;              // default "Producten"; "" = no label
  tilesMaxSelect: number;          // derived from selectionMode

  // Fields
  showPhone: boolean;
  phoneRequired: boolean;
  showEmail: boolean;
  emailRequired: boolean;
  addressFormat: 'dutch' | 'international' | 'google';
  country: string;
  showName: boolean;       // first + last name pair — all modes
  nameRequired: boolean;   // both name fields mandatory — data-name-required
  checkboxTitle: string;
  checkboxShortTitle: string;
  checkboxRequired: boolean;
  consentText: string;     // static line above the CTA — data-consent-text (markdown links allowed)
  showExistingCustomer: boolean;   // default false — data-show-existing-customer
  partnerName: string;             // data-partner-name
  existingCustomerText: string;    // replaces the default text — data-existing-customer-text

  // CTAs (scan)
  cta1Text: string;                // default "Bereken wat je bespaart" (global fallback label)
  cta1TextBooking: string;         // legacy booking-url switch
  cta1ComboUrl: string;            // CTA1 target when >1 selected
  cta1ComboText: string;           // CTA1 label when >1 selected — data-cta1-combo-text
  cta1IconSvg: string;             // global CTA1 icon (base64) — data-cta1-icon-svg
  cta1ComboIconSvg: string;        // CTA1 icon when >1 selected — data-cta1-combo-icon-svg
  showCta2: boolean;
  cta2Text: string;                // global fallback label
  cta2Action: 'flow' | 'booking' | 'pico';
  cta2Url: string;                 // global secondary target (flow/booking)
  cta2ComboUrl: string;            // CTA2 target when >1 selected
  cta2ComboText: string;           // CTA2 label when >1 selected — data-cta2-combo-text
  cta2IconSvg: string;             // global CTA2 icon (base64) — data-cta2-icon-svg
  cta2ComboIconSvg: string;        // CTA2 icon when >1 selected — data-cta2-combo-icon-svg
  contactSkipAddress: boolean;     // pico only

  // CTAs (booking + brochure)
  cta1Text_single: string;         // booking/brochure single CTA text
  successMessage: string;          // brochure

  // AI-chat link (scan)
  aiChatShow: boolean;             // default false
  aiChatText: string;              // default "Of chat met onze AI adviseur"

  // Booking mode
  bookingUrl: string;
  bookingProvider: 'calendly' | 'google' | 'microsoft' | 'hubspot' | 'acuity' | 'other';
  passToUrl: boolean;

  // Pico API
  picoKey: string;
  picoEnv: 'production' | 'acceptance';
  picoFlowId: string;

  // Block styling (card) — all optional; empty ⇒ transparent/inherit
  bgColor: string;                 // data-bg-color
  bgOpacity: number | null;        // data-bg-opacity, 0–1 (background only)
  blockRadius: string;             // data-block-radius, e.g. "18px"
  blockPadding: string;            // data-block-padding, e.g. "24px"
  blockBorder: string;             // data-block-border CSS shorthand, e.g. "1px solid #16a34a" | "none"

  // Input placeholders — undefined keeps default; "" emits an empty placeholder
  placeholders: Partial<Record<
    'address' | 'postcode' | 'huisnummer' | 'toevoeging' | 'street' |
    'housenumber' | 'zipcode' | 'city' | 'phone' | 'email', string
  >>;

  // Advanced
  installer: string;
  context: string;

  // Embed environment
  embedEnv: 'acceptance' | 'production';   // script src path
}

interface TileConfig {
  key: string;          // e.g. "airco"
  title: string;        // e.g. "Airco"
  url: string;          // CTA1 primary leadflow URL — data-tile-{key}-url
  cta2Url?: string;     // CTA2 secondary leadflow URL — data-tile-{key}-cta2-url
  cta1Text?: string;    // per-tile CTA1 label — data-tile-{key}-cta1-text
  cta2Text?: string;    // per-tile CTA2 label — data-tile-{key}-cta2-text
  cta1IconSvg?: string; // base64 SVG, per-tile CTA1 icon — data-tile-{key}-cta1-icon-svg
  cta2IconSvg?: string; // base64 SVG, per-tile CTA2 icon — data-tile-{key}-cta2-icon-svg
  bookingUrl?: string;  // legacy CTA1 booking switch — data-tile-{key}-booking-url
  isDefault: boolean;
  iconSvg?: string;     // base64 custom TILE icon (selector) — data-tile-{key}-icon-svg
}
```

**Defaults per mode:**

```typescript
const DEFAULTS: Record<WidgetConfig['mode'], Partial<WidgetConfig>> = {
  scan: {
    color: '#2A6DF4', buttonRadius: 10, language: 'nl', openNewTab: true,
    tiles: [
      { key: 'solarpanels', title: 'Zonnepanelen', url: '', isDefault: false },
      { key: 'heatpump', title: 'Warmtepomp', url: '', isDefault: false },
    ],
    tilesEnabled: true, tileDisplay: 'large', selectionMode: 'single',
    tilesLabel: 'Producten',
    showPhone: false, showEmail: true, addressFormat: 'dutch',
    cta1Text: 'Bereken wat je bespaart',
    cta1TextBooking: 'Plan een gratis adviesgesprek',
    showCta2: false, cta2Text: 'Direct contact (30 sec)', cta2Action: 'flow',
    aiChatShow: false, aiChatText: 'Of chat met onze AI adviseur',
  },
  booking: {
    color: '#2A6DF4', buttonRadius: 10, language: 'nl', openNewTab: true,
    showPhone: true, phoneRequired: true, cta1Text_single: 'Plan een afspraak',
    bookingProvider: 'calendly',
  },
  brochure: {
    color: '#2A6DF4', buttonRadius: 10, language: 'nl', showEmail: true,
    cta1Text_single: 'Stuur mij de brochure',
    successMessage: 'De brochure is onderweg naar jouw inbox!', picoEnv: 'production',
  },
  classic: { color: '#2A6DF4', buttonRadius: 10, language: 'nl', addressFormat: 'dutch' },
};
```

---

## Embed Code Generation Function

```typescript
function generateEmbedCode(config: WidgetConfig): string {
  const attrs: [string, string][] = [];
  const maxSelect = config.tileDisplay === 'dropdown' ? 1 : (config.selectionMode === 'single' ? 1 : 0);

  attrs.push(['data-mode', config.mode]);
  attrs.push(['data-color', config.color]);

  // All-or-nothing: the widget ignores a lone stop, so emitting one without the other
  // silently produces no gradient at all.
  if (config.gradientFrom && config.gradientTo) {
    attrs.push(['data-gradient-from', config.gradientFrom]);
    attrs.push(['data-gradient-to', config.gradientTo]);
  }
  if (config.ctaTextColor) attrs.push(['data-cta-text-color', config.ctaTextColor]);
  if (config.buttonRadius !== 10) attrs.push(['data-button-radius', `${config.buttonRadius}px`]);
  if (config.language !== 'nl') attrs.push(['data-language', config.language]);
  if (config.openNewTab) attrs.push(['data-open-new-tab', 'true']);
  if (config.title) attrs.push(['data-title', config.title]);
  if (config.subtitle) attrs.push(['data-subtitle', config.subtitle]);

  if (config.mode === 'scan') {
    // Selector — 'none' hides it; never emit a <style> block for this
    if (config.tileDisplay !== 'large') attrs.push(['data-tile-display', config.tileDisplay]);
    if (config.tilesLabel !== 'Producten') attrs.push(['data-tiles-label', config.tilesLabel]); // "" respected
    if (maxSelect === 1) attrs.push(['data-tiles-max-select', '1']);

    // Tiles (grouped per tile)
    config.tiles.forEach(tile => {
      if (tile.url) attrs.push([`data-tile-${tile.key}-url`, tile.url]);
      attrs.push([`data-tile-${tile.key}-title`, tile.title]);
      if (tile.cta2Url) attrs.push([`data-tile-${tile.key}-cta2-url`, tile.cta2Url]);
      if (tile.cta1Text) attrs.push([`data-tile-${tile.key}-cta1-text`, tile.cta1Text]);
      if (tile.cta2Text) attrs.push([`data-tile-${tile.key}-cta2-text`, tile.cta2Text]);
      if (tile.cta1IconSvg) attrs.push([`data-tile-${tile.key}-cta1-icon-svg`, tile.cta1IconSvg]);
      if (tile.cta2IconSvg) attrs.push([`data-tile-${tile.key}-cta2-icon-svg`, tile.cta2IconSvg]);
      if (tile.bookingUrl) attrs.push([`data-tile-${tile.key}-booking-url`, tile.bookingUrl]);
      if (tile.iconSvg) attrs.push([`data-tile-${tile.key}-icon-svg`, tile.iconSvg]);
    });
    const defaults = config.tiles.filter(t => t.isDefault).map(t => t.key);
    if (defaults.length) attrs.push(['data-tiles-default', defaults.join(',')]);

    // Address
    if (config.addressFormat === 'google') {
      attrs.push(['data-google-search', 'true']);
      attrs.push(['data-country', config.country || 'nl']);
    } else if (config.addressFormat === 'international') {
      attrs.push(['data-address-format', 'international']);
    }

    // Fields
    if (config.showPhone) {
      attrs.push(['data-show-phone', 'true']);
      if (config.phoneRequired) attrs.push(['data-phone-required', 'true']);
    }
    if (config.showEmail) {
      attrs.push(['data-show-email', 'true']);
      if (config.emailRequired) attrs.push(['data-email-required', 'true']);
    }

    // CTA1
    if (config.cta1Text !== 'Bereken wat je bespaart') attrs.push(['data-cta1-text', config.cta1Text]);
    if (config.cta1IconSvg) attrs.push(['data-cta1-icon-svg', config.cta1IconSvg]);
    if (maxSelect !== 1 && config.cta1ComboUrl) attrs.push(['data-cta1-combo-url', config.cta1ComboUrl]);
    if (maxSelect !== 1 && config.cta1ComboText) attrs.push(['data-cta1-combo-text', config.cta1ComboText]);
    if (maxSelect !== 1 && config.cta1ComboIconSvg) attrs.push(['data-cta1-combo-icon-svg', config.cta1ComboIconSvg]);
    if (config.tiles.some(t => t.bookingUrl) && config.cta1TextBooking !== 'Plan een gratis adviesgesprek') {
      attrs.push(['data-cta1-text-booking', config.cta1TextBooking]);
    }

    // CTA2
    if (config.showCta2) {
      attrs.push(['data-cta2-show', 'true']);
      if (config.cta2Text) attrs.push(['data-cta2-text', config.cta2Text]);
      if (config.cta2IconSvg) attrs.push(['data-cta2-icon-svg', config.cta2IconSvg]);
      attrs.push(['data-cta2-action', config.cta2Action]); // flow | booking | pico
      if (config.cta2Action !== 'pico') {
        if (config.cta2Url) attrs.push(['data-cta2-url', config.cta2Url]);
        if (maxSelect !== 1 && config.cta2ComboUrl) attrs.push(['data-cta2-combo-url', config.cta2ComboUrl]);
        if (maxSelect !== 1 && config.cta2ComboText) attrs.push(['data-cta2-combo-text', config.cta2ComboText]);
        if (maxSelect !== 1 && config.cta2ComboIconSvg) attrs.push(['data-cta2-combo-icon-svg', config.cta2ComboIconSvg]);
      } else if (config.contactSkipAddress) {
        attrs.push(['data-contact-skip-address', 'true']);
      }
    }

    // AI-chat link
    if (config.aiChatShow) {
      attrs.push(['data-ai-chat-show', 'true']);
      if (config.aiChatText) attrs.push(['data-ai-chat-text', config.aiChatText]);
    }
  }

  if (config.mode === 'booking') {
    if (config.bookingUrl) attrs.push(['data-booking-url', config.bookingUrl]);
    if (config.bookingProvider !== 'other') attrs.push(['data-booking-provider', config.bookingProvider]);
    if (config.cta1Text_single !== 'Plan een afspraak') attrs.push(['data-cta1-text', config.cta1Text_single]);
    if (config.showPhone) attrs.push(['data-show-phone', 'true']);
    if (config.phoneRequired) attrs.push(['data-phone-required', 'true']);
    if (config.showEmail) attrs.push(['data-show-email', 'true']);
    if (config.passToUrl) attrs.push(['data-pass-to-url', 'true']);
    // Tiles — booking mode uses data-show-tiles (not data-tile-display)
    if (config.tilesEnabled && config.tiles.length > 0) {
      attrs.push(['data-show-tiles', config.tileDisplay === 'large' ? 'large' : config.tileDisplay]);
      if (config.tilesLabel !== 'Producten') attrs.push(['data-tiles-label', config.tilesLabel]);
      if (maxSelect === 1) attrs.push(['data-tiles-max-select', '1']);
      config.tiles.forEach(tile => {
        if (tile.url) attrs.push([`data-tile-${tile.key}-url`, tile.url]);
        attrs.push([`data-tile-${tile.key}-title`, tile.title]);
        if (tile.iconSvg) attrs.push([`data-tile-${tile.key}-icon-svg`, tile.iconSvg]);
      });
      const defaults = config.tiles.filter(t => t.isDefault).map(t => t.key);
      if (defaults.length) attrs.push(['data-tiles-default', defaults.join(',')]);
    }
  }

  // Name pair — valid in every mode, so emitted outside the per-mode blocks
  if (config.showName) {
    attrs.push(['data-show-name', 'true']);
    if (config.nameRequired) attrs.push(['data-name-required', 'true']);
  }

  if (config.mode === 'brochure') {
    if (config.cta1Text_single !== 'Stuur mij de brochure') attrs.push(['data-cta1-text', config.cta1Text_single]);
    if (config.showPhone) attrs.push(['data-show-phone', 'true']);
    if (config.successMessage !== 'De brochure is onderweg naar jouw inbox!') {
      attrs.push(['data-success-message', config.successMessage]);
    }
  }

  // Pico API — scan (CTA2=pico) and brochure modes
  if ((config.mode === 'scan' && config.showCta2 && config.cta2Action === 'pico') || config.mode === 'brochure') {
    if (config.picoKey) attrs.push(['data-pico-key', config.picoKey]);
    if (config.picoEnv !== 'production') attrs.push(['data-pico-env', config.picoEnv]);
    if (config.picoFlowId) attrs.push(['data-pico-flow-id', config.picoFlowId]);
  }

  // Checkbox (title may contain inline markdown links [label](url))
  if (config.checkboxTitle) {
    attrs.push(['data-checkbox-title', config.checkboxTitle]);
    if (config.checkboxShortTitle) attrs.push(['data-checkbox-shorttitle', config.checkboxShortTitle]);
    if (config.checkboxRequired) attrs.push(['data-checkbox-required', 'true']);
  }

  // Static consent line above the CTA — independent of the checkbox, same markdown links
  if (config.consentText) attrs.push(['data-consent-text', config.consentText]);

  // "Already a customer" checkbox under the CTA — scan and classic only
  if ((config.mode === 'scan' || config.mode === 'classic') && config.showExistingCustomer) {
    attrs.push(['data-show-existing-customer', 'true']);
    if (config.partnerName.trim()) attrs.push(['data-partner-name', config.partnerName.trim()]);
    if (config.existingCustomerText.trim()) attrs.push(['data-existing-customer-text', config.existingCustomerText.trim()]);
  }

  // Block styling (card) — all optional
  if (config.bgColor) attrs.push(['data-bg-color', config.bgColor]);
  if (config.bgOpacity != null && config.bgOpacity < 1) attrs.push(['data-bg-opacity', String(config.bgOpacity)]);
  if (config.blockRadius) attrs.push(['data-block-radius', config.blockRadius]);
  if (config.blockPadding) attrs.push(['data-block-padding', config.blockPadding]);
  if (config.blockBorder) attrs.push(['data-block-border', config.blockBorder]);

  // Input placeholders — emit only keys the partner set (incl. explicit "")
  const phKeys: Record<string, string> = {
    address: 'data-address-placeholder', postcode: 'data-postcode-placeholder',
    huisnummer: 'data-huisnummer-placeholder', toevoeging: 'data-toevoeging-placeholder',
    street: 'data-street-placeholder', housenumber: 'data-housenumber-placeholder',
    zipcode: 'data-zipcode-placeholder', city: 'data-city-placeholder',
    phone: 'data-phone-placeholder', email: 'data-email-placeholder',
    firstname: 'data-firstname-placeholder', lastname: 'data-lastname-placeholder',
  };
  Object.entries(config.placeholders || {}).forEach(([k, v]) => {
    if (v !== undefined && phKeys[k]) attrs.push([phKeys[k], v]); // "" is intentional and respected
  });

  // Advanced
  if (config.installer) attrs.push(['data-installer', config.installer]);
  if (config.context) attrs.push(['data-context', config.context]);

  const attrLines = attrs.map(([k, v]) => `  ${k}="${v}"`).join('\n');
  const envPath = config.embedEnv === 'production' ? 'Production' : 'Acceptance';
  const scriptSrc = `https://homezerotech.github.io/Widget/${envPath}/embed.min.js`;

  return `<!-- HomeZero Widget -->\n<hz-embed\n${attrLines}\n></hz-embed>\n<script defer src="${scriptSrc}"></script>`;
}
```

---

## UX Details

### Section Accordion
Header (bold + chevron), animated body (`max-height` transition), open by default, remembers state per session.

### Input validation in the generator (mirror the widget's own checks)

The widget validates config at runtime (`validateScanConfig`) and logs `console.warn` while degrading gracefully. The generator should surface the same issues **before** the partner copies the code:

- URL fields: warning icon if non-empty and not a valid http(s) URL.
- Dropdown + multi selected: not allowed — force single, show note "Dropdown is altijd single-select".
- Multi-select without `data-cta1-combo-url`: warn "Bij meerdere geselecteerde producten valt CTA1 terug op het eerste product. Stel een combinatie-flow in."
- `cta2-show` + action `flow`/`booking` but no per-tile cta2-url, no combo-url and no global cta2-url: warn "Secundaire CTA heeft geen doel en blijft verborgen."
- `cta2-action="pico"` and empty `data-pico-key`: warn "Zonder Pico API key worden directe contactmeldingen niet verwerkt."
- Brochure mode empty `data-pico-key`: warn "Zonder Pico API key kan de brochure niet worden verstuurd."
- Any tile missing a primary `url`: warn per tile.
- "Al klant" option on without partner name and without own text: warn "Het vinkje toont Ik ben al klant."
- "Al klant" option on in scan mode while no CTA uses action `flow`: warn "Het vinkje blijft verborgen."

### Color picker
`<input type="color">` styled as a swatch + two-way-synced hex text input.

### Tile drag-and-drop ordering
HTML5 drag API. Reordering updates the order of `data-tile-*` groups in the output.

---

## Header

White, `56px`, border-bottom `1px solid #e5e7eb`. Left: logo + "Widget Generator". Right: `v2.2` badge + the "Acceptatie / Productie" environment toggle.

---

## Empty States

- **No tiles (scan):** dashed placeholder in preview "Voeg producten toe in de configuratie".
- **No booking URL (booking):** placeholder card "Vul een booking URL in".
- **No Pico key (brochure):** placeholder note "Vul de Pico API key in om de brochure te kunnen versturen".

---

## Validation and Completeness Indicator

Bottom of config panel:

```
Configuratie: ████████░░  80% compleet
⚠ Primaire flow URL ontbreekt voor 2 maatregelen
⚠ Combinatie-flow URL niet ingevuld (multi-select)
```

Green checkmark at 100%.

---

## Responsiveness

- **Desktop (≥1024px):** three columns.
- **Tablet (768–1023px):** config + preview stacked; sidebar becomes a top tab bar.
- **Mobile (<768px):** preview collapsed behind a "Bekijk preview" toggle; config shown by default.

---

## Page Title and Meta
- Title: `HomeZero Widget Generator`
- Description: `Configureer en embed lead-capture widgets op jouw website.`
- `noindex, nofollow` — internal tool.

---

## Notes on the Live Preview

The live preview is a **React reimplementation** of the widget — it does NOT load `embed.js` or use an iframe (instant updates, no CORS, full styling control). Keep it **in sync** with the widget's HTML/CSS. When `embed.js` changes, update the preview.

Show below the preview: "De preview is een benadering. Exacte weergave kan variëren door je website-stijlen." Add a small **"Simuleer AI chat"** toggle so partners can preview the AI-chat link visibility.

---

## AI Iconen Genereren

Each tile can have a custom SVG icon instead of the built-in one. The widget reads `data-tile-{key}-icon-svg`, base64-decodes it with `atob()`, and renders it inline. Built-in icon is the fallback.

> **The exact same upload/AI flow feeds the CTA icons** (`data-cta{n}-icon-svg`, `data-cta{n}-combo-icon-svg`, `data-tile-{key}-cta{n}-icon-svg`). For CTA icons: use a `viewBox` and **no** `width`/`height` (the stylesheet sizes them at 18×18 and strips any width/height), and prefer `stroke="currentColor"` / `fill="currentColor"` so the icon follows the button color. Store the base64 in the matching config field. No hosting is needed — the SVG travels inside the embed code.

### How custom icons work in the widget
1. `parseTilesFromElement()` reads `data-tile-{key}-icon-svg` → `tile.iconSvg`.
2. `decodeTileIcon(tile)` decodes with `atob()`, falls back to the built-in icon if absent/malformed.
3. The SVG is injected into a fixed-size container (large grid 36×36, tile grid 28×28, dropdown/tag badge 18×18 inside a 32×32 badge).

### Workflow in the generator

**Option A — Upload SVG file:** file input (`image/svg+xml`) per tile → read as text → `btoa(svgText)` → `tile.iconSvg`; preview immediately.

**Option B — AI genereren (Gemini / Nano Banana):** model `gemini-2.0-flash-preview-image-generation`.
1. "AI icoon genereren" button per tile row.
2. Modal: prompt field (smart default per key), optional "Website URL" to scrape brand color, "Genereer".
3. Prompt template:
   ```
   Generate a clean, minimal line-art SVG icon of a {product} suitable for a website widget.
   Style: single-color stroke, no fill, modern, 24x24 viewBox. Color: currentColor.
   Output: raw SVG markup only.
   ```
4. If a raster PNG is returned, vectorize client-side OR use **Recraft.ai** (`recraftv3_svg`, `POST https://external.api.recraft.ai/v1/images/generations`) which returns SVG natively.
5. Preview → "Gebruik dit icoon" → clean markup, `btoa()`, store in `tile.iconSvg`.

**Default prompts per key:**

| Key | Prompt hint |
|---|---|
| `solarpanels` | "solar panels on a rooftop, minimal line art" |
| `heatpump` | "heat pump outdoor unit, minimal line art" |
| `homebattery` | "home battery pack, minimal line art" |
| `carcharger` | "electric car charger, minimal line art" |
| `airconditioning` | "air conditioning unit, minimal line art" |
| `ems` | "energy management system, circuit with lightning bolt, minimal line art" |
| `floorinsulation` | "cross-section of floor insulation layers, minimal line art" |
| `wallinsulation` | "brick wall with insulation cavity, minimal line art" |
| `roofinsulation` | "roof cross-section with insulation, minimal line art" |
| `glassinsulation` | "double-pane window cross-section, minimal line art" |
| `gasboiler` | "boiler / CV-ketel, minimal line art" |
| `solarboiler` | "solar water boiler, minimal line art" |
| `meterkast` | "electrical distribution board / fuse box, minimal line art" |
| `advisormodule` | "person with speech bubble and checkmark, minimal line art" |

---

## Delivery Checklist

- [ ] Three-column layout renders correctly on desktop
- [ ] All four widget types switch correctly via sidebar
- [ ] All config sections present and functional per widget type
- [ ] Live preview updates in real-time on every config change
- [ ] Tile/dropdown/tags selectors render with correct SVG icons from embed.js
- [ ] Dropdown shows the selected icon in a grey badge in the trigger; single-select enforced
- [ ] Tags chip variant shows pill chips with icon, name and ×
- [ ] large variant: 4-column radio grid (2×2 mobile)
- [ ] Selection-mode (single/multi) maps to `data-tiles-max-select`; hidden/forced single for dropdown
- [ ] Per-tile **primary URL** and **2e CTA URL** fields work; legacy booking-url behind an advanced toggle
- [ ] Dual CTA: CTA2 routes via `flow`/`booking`/`pico`; auto-hides when no target resolves
- [ ] `data-cta1-combo-url` / `data-cta2-combo-url` emitted only in multi-select
- [ ] Global `data-cta2-url` reuse scenario works
- [ ] Per-tile / combo / global **CTA texts** emit correctly and resolve combo→tile→global in preview
- [ ] Per-tile / combo / global **CTA icons** (base64 SVG) upload + AI generate; preview shows leading icon at 18×18, text-only when unset
- [ ] **Block styling** (`data-bg-color`, `data-bg-opacity`, `data-block-radius`, `data-block-padding`, `data-block-border`) emits and previews; border style limited to solid/none
- [ ] **Checkbox markdown link** `[label](url)` renders as an anchor in preview
- [ ] **"Al klant" checkbox** (scan + classic) emits `data-show-existing-customer`, `data-partner-name`, `data-existing-customer-text` and previews under the CTA
- [ ] **Placeholder** overrides emit (incl. explicit empty `""`); absent keys keep defaults
- [ ] AI-chat link section: `data-ai-chat-show` (default false) + `data-ai-chat-text`; preview link is centered, underlined, primary color
- [ ] Secondary CTA preview is an outline in the primary color (transparent bg)
- [ ] "(Optioneel)" suffix shown for non-required phone/email
- [ ] Booking mode emits `data-show-tiles` (not `data-tile-display`)
- [ ] Max 4 tiles enforced in UI **for `large` only**; `dropdown` and `tags` unlimited
- [ ] Custom SVG icon upload + AI generation store base64 SVG
- [ ] Generator validation mirrors `validateScanConfig` warnings
- [ ] Environment toggle switches script src between `/Acceptance/` and `/Production/`
- [ ] Embed code generates correctly for all four modes; copy button works
- [ ] Color picker, gradient toggle, radius slider update preview in real-time
- [ ] Mobile layout renders correctly
- [ ] No TypeScript errors, no console errors
```
