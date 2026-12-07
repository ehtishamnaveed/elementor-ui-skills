---
name: elementor-ui
description: Design and build premium, fully editable WordPress pages using ONLY native Elementor containers and widgets (no HTML widgets, no hand-written page markup). Covers the design system (colours, type scale, spacing, overlays, cards, buttons), layout maths that stops Elementor wrapping, responsive rules, SEO heading structure, copy rules and the exact Elementor JSON settings that work. Use whenever creating, redesigning or styling Elementor pages, sections, heroes, cards, CTAs, FAQs or headers/footers.
---

# Elementor UI: premium pages in pure Elementor

The goal: a site that looks custom-designed, loads fast, ranks, and that the client can still edit
in the Elementor editor without touching code. That only works if **every visible thing is a native
Elementor element**. Pair this skill with `wordpress-elementor-ops` (how to write, save, cache and verify).

## 1. The non-negotiable rule: native Elementor only

- Build with **Containers** (flexbox) + native widgets: Heading, Text Editor, Image, Button, Icon,
  Icon Box, Icon List, Image Box, Toggle/Accordion, Google Maps, Star Rating, Image Carousel,
  Testimonial, Shortcode (only for plugin output such as forms or breadcrumbs).
- **No HTML widget, no raw `<div>` layouts, no page-builder-in-a-text-box.** If the client cannot
  click it and change it in the editor, it is wrong.
- Text Editor may contain simple inline markup (`<p>`, `<strong>`, `<a>`, `<br>`, a `<span class="...">`
  for an accent). Never layout markup.
- Dynamic values (ratings, prices, counts): a Shortcode widget or an Elementor dynamic tag, never
  hard-coded HTML.
- Repeated sections (trust bar, CTA, reviews, areas) become **one global block** embedded on every
  page, so the client edits once (see ops skill, "Global blocks").
- CSS is a last resort, kept in ONE small file, only for things Elementor has no control for
  (pill eyebrow background, hand-drawn underline, sticky header shadow, hover lift). Hook it on a
  CSS class you set in the element's `css_classes` / `_css_classes`, never on generated IDs.

## 2. Design system first, pages second

Decide these once, store them in the **Elementor global kit** (Site Settings) and in your build helpers.
Every page then inherits the brand, including anything the client adds later.

**Colours (max 3 brand colours + neutrals)**
| Role | Example | Use |
|---|---|---|
| Primary (dark) | deep navy / black | headings, dark bands, overlays |
| Secondary | teal / brand colour | icons, links, eyebrows |
| Accent | gold / yellow | primary buttons, highlights, small details only |
| Body text | slate `#334155` / `#475569` | paragraphs (never pure black on white for long text) |
| Soft background | `#F4F7FB` / `#F7F7F7` / warm `#FFF9EB` | alternate bands |
| Border | `#E3E8F0` | card borders, dividers |

- The accent colour is for **one thing per screen** (the main CTA). If everything is gold nothing is.
- Hover colour = a darker shade of the same colour, or swap to the primary.
- Overlays on photos: pick one rule per site (e.g. solid black `#000` at 0.8, or a side gradient,
  see 5) and keep it everywhere.

**Typography**
- Two families max: a display font for H1/H2 and big numbers, a highly legible sans for everything else.
- Tight display fonts (Inter Tight, Montserrat) look cramped below ~1.5rem: use them only for H1/H2
  and big text; small headings, card titles, buttons and nav use the body sans.
- Scale (rem, desktop / mobile): H1 2.9–3.1 / 2.0–2.1, H2 2.2–2.3 / 1.6–1.7, H3 1.15–1.35,
  body 1.0–1.07 (line-height 1.6–1.65), eyebrow 0.78–0.82 uppercase +0.12em tracking,
  buttons 0.95–1.0 weight 600.
- Big headings: weight 600–800, line-height 1.08–1.18, letter-spacing −0.035em. Small: −0.015em.
- Set `h1`…`h4`, body, button and link styles in the kit so new widgets look right by default.

**Units (keeps everything responsive)**
- Text: `rem`. Padding/margins: `em`. Container and image widths: `%` (per device). Section max width:
  boxed 1160–1200 px. Radius, borders, gaps and shadows may be px.
- Never fix heights in px on text containers. Image heights in px are fine with `object-fit: cover`.

**Spacing rhythm**
- Section padding about `5em` top/bottom desktop, `3–3.2em` mobile; side padding `1.5em` / `1.1em`.
- Gaps: 24 px between columns, 12–16 px inside a column, 8 px between eyebrow, heading and intro.
- Alternate section backgrounds (white, soft, dark) so the page has rhythm. Never two dark bands in a row.

## 3. Layout maths (the #1 cause of broken Elementor rows)

A row is a container with `flex_direction: row` and `flex_wrap: wrap`. **Children % widths + gaps
must stay under 100%**, otherwise the last column wraps to a new line.

| Columns | Widths (gap 20–24 px) |
|---|---|
| 2 | 48 + 47, or 54 + 41, or 45 + 50 |
| 3 | 31.5 each |
| 4 | 23.2 each |
| 5 | 18 each |

- Mobile: `flex_direction_mobile: column` and `width_mobile: 100`. For 2-up cards on phones keep the
  row as `row` on mobile and give cards `width_mobile: 47–48.5`.
- Tablet: set `width_tablet` (e.g. 48 for 4-col grids, 80–85 for hero text).
- Shrink-wrap pills/badges: `width: {unit: 'custom', size: 'fit-content'}`.
- **Build each section once, responsive.** No duplicate "desktop copy" + "mobile copy" with hide
  toggles. Use the per-device settings instead. Hide single minor elements on mobile at most
  (`hide_mobile: 'hidden-mobile'`).

## 4. Page structure and SEO

- Exactly **one H1 per page** (in the hero). One H2 per section, H3 for cards/FAQ questions. Never pick
  a heading level for its size: decorative or eyebrow text is a Heading widget with `header_size: 'p'`.
- Page skeleton: Hero (H1, intro, 1–2 CTAs, trust checks) > trust bar > core content sections >
  why choose us / proof > FAQs (Toggle with FAQ schema) > areas/links band > final CTA.
- Every inner page starts with breadcrumbs (SEO plugin shortcode in a Shortcode widget) and ends with the CTA band.
- Internal links with descriptive anchor text (service + place), never "click here".
- 500+ words of specific, useful copy on landing/service pages; natural keywords, no stuffing.
- Images: real alt text from the media library; meaningful file names; `image_size: large`, not full.

## 5. Component recipes

**Section (full-width band, boxed content)**
`content_width: boxed`, `boxed_width: 1200px`, `flex_direction: column`, padding in em,
`background_background: classic` + `background_color`, `html_tag: section`.

**Photo hero**
- Background image on the section (`background_size: cover`, position centre) + overlay.
- Overlay options that work:
  - Solid: `background_overlay_background: classic`, colour `#000` (or brand dark), opacity 0.8–0.9.
  - Side gradient (photo stays visible): `background_overlay_background: gradient`, colour A = brand
    dark at stop 34–40%, colour B = same colour at alpha 0 at stop 78–85%, angle 90deg, opacity 0.97.
    On mobile switch to an even 80–85% tint so text stays readable.
- Text column 52–55% wide desktop, 80–85% tablet, 100% mobile; content vertically centred
  (`flex_justify_content: center`); min-height around 440 px.
- Contents: breadcrumbs, eyebrow, H1 (white), intro (light tint, not pure white), button pair,
  inline icon list of 3 trust checks.

**Eyebrow + heading + intro block**: column, gap 8, centred, max-width ~780 px. Eyebrow = small
uppercase label in the secondary colour (on dark bands use the accent).

**Card**: inner container, white background, 1 px border `#E3E8F0`, radius 14–16 px, padding
`1.8em 1.6em`, soft shadow `0 8px 28px -10px rgba(dark, .12)`. Optional hover lift via one CSS class.

**Icon box**: `view: stacked`, `shape: circle`, light-tinted circle (`primary_color`) + coloured glyph
(`secondary_color`), icon 20–26 px, padding 0.75em, title H3 in the body font weight 600.

**Buttons** (define 4–5 styles once and reuse):
| Style | Text | Background | Hover |
|---|---|---|---|
| Primary (accent) | dark | accent | white text on dark |
| Dark | white | dark | accent background |
| Outline (on dark) | white | transparent, 2 px white border | dark text on white |
| Ghost (on light) | dark | transparent, 2 px dark border | white text on dark |
Radius 8 px (or pill 999 px), padding `0.95em 1.6em`, weight 600, optional left icon with 8 px indent.
`align_mobile: justify` makes CTAs full-width on phones. **No hover movement/float animations.**

**FAQ**: Toggle widget (all closed on load; the legacy Accordion opens the first item),
`faq_schema: yes`, `title_html_tag: h3`, plus/minus icons, white items with border and 12 px radius,
10 px spacing.

**Icon list**: checks for benefits (`fas fa-check-circle`), `view: inline` for hero trust checks.

**Final CTA band**: photo + overlay, short H2, one sentence, primary + secondary button (call/WhatsApp).

**Header/footer**: built in Elementor too (Header Footer Elementor on the free version, Theme Builder
on Pro). Sticky header via `sticky: top` (Pro) or one CSS rule. Logo 110–150 px wide; footer columns
Services / Company / Contact; a slim dark copyright bar.

## 6. Copy rules

- Plain, warm, confident. Short sentences. British or the client's locale. No em dashes.
- **Never invent** reviews, ratings, counts, years in business, prices, certifications, awards or
  guarantees. Unknown fact? Write around it or use a clear placeholder like `[Price from £X]`.
- Placeholder reviews block: a card that says real reviews will appear once connected, with
  "Leave a review" / "Read on Google" buttons. Never fake testimonials.
- Stock photos are placeholders: never caption them as "our team" or a real job.
- Icons: Font Awesome names (`fas fa-phone-alt`, `fab fa-whatsapp`). No emojis in the UI.

## 7. Elementor JSON cheat sheet

Container: `{id, elType:'container', isInner, settings, elements}`. Widget:
`{id, elType:'widget', widgetType, settings, elements:[]}`. IDs: unique 7-char strings per page.

```
heading      title, header_size, align(+_mobile), title_color, typography_typography:'custom',
             typography_font_family/_weight/_font_size{unit:'rem',size}/_line_height/_letter_spacing
text-editor  editor (html), text_color, align, typography_*
button       text, link{url,is_external,nofollow}, selected_icon{value,library}, icon_align, icon_indent,
             button_text_color, background_color, hover_color, button_background_hover_color,
             border_border, border_width, border_color, border_radius, text_padding, align_mobile
image        image{url,id,alt}, image_size, width{unit:'%'}, height{px} + object-fit:'cover', image_border_radius
icon-box     selected_icon, title_text, description_text, title_size, position, view, shape,
             primary_color (circle), secondary_color (glyph), icon_size, icon_padding, title_typography_*
icon-list    icon_list[{_id,text,selected_icon,link}], icon_color, text_color, icon_size, space_between, view:'inline'
toggle       tabs[{_id,tab_title,tab_content}], faq_schema:'yes', title_html_tag, selected_icon, selected_active_icon
container    content_width, boxed_width, width(+_tablet/_mobile), flex_direction(+_mobile), flex_wrap,
             flex_gap{unit,size,column,row}, flex_align_items, flex_justify_content, padding(+_mobile),
             background_* , background_overlay_*, border_*, box_shadow_box_shadow_type:'yes', box_shadow_box_shadow,
             html_tag ('section' | 'a' + link for whole-card links), _element_id (anchor), css_classes
```
Icon libraries: `fa-solid` for `fas`, `fa-regular` for `far`, `fa-brands` for `fab` (brand icons fail
silently with the wrong library).

## 8. Quality checklist (before you say "done")

- [ ] Screenshot desktop 1366, tablet ~900 and mobile 390, and actually look at them.
- [ ] No wrapped columns, no horizontal scroll, no giant empty gaps, text readable on every photo.
- [ ] One H1; heading levels in order; every image has alt text.
- [ ] Buttons all from the defined styles; one accent CTA per screen.
- [ ] Sections alternate backgrounds; no two dark bands touching.
- [ ] Everything clickable in the editor (open the page in Elementor and spot-check).
- [ ] No invented facts; placeholders listed for the client.
