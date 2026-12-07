---
name: wordpress-elementor-ops
description: How an AI agent builds and safely changes Elementor pages on WordPress from code (WP-CLI eval-file, an MCP "execute PHP" ability, or a small plugin): writing _elementor_data, saving documents, global kit setup, reusable global blocks on Elementor free, Forminator forms and email notifications, Rank Math SEO meta, cache flushing, backups, previews and screenshots, and production safety. Use with the elementor-ui skill whenever pages, forms, kits or caches on a WordPress + Elementor site are created or modified.
---

# WordPress + Elementor operations playbook

`elementor-ui` decides what the page looks like. This skill is how to get it into WordPress
correctly, keep the site safe, and prove it works.

## 1. Ways in (pick one)

| Route | When | Notes |
|---|---|---|
| WP-CLI `wp eval-file script.php` | local/dev, containers | Raise memory: `php -d memory_limit=1024M $(which wp) eval-file x.php` (WP_CLI_PHP_ARGS did not work). |
| MCP "execute PHP" ability (e.g. Novamira) | remote/production | Code has no `<?php`; start with `error_reporting(0);` to hide Elementor deprecation noise; return/echo JSON. |
| Small mu-plugin | behaviour that must run on every request | One file per feature, lint before deploy, rollback = delete the file. |

**Always `wp_set_current_user(<admin id>)` first.** Elementor's `Document::save()` silently saves
nothing without a user.

Keep page builders as **re-runnable scripts** (one file per page or page type, `NN-name.php`) that
create-or-update by slug. Then a rebuild is one command and the design system lives in one helper
file (`lib.php`) with functions like `section() row() col() card() h() p() btn() img() iconbox() faq()`.

## 2. Saving a page

```php
$doc = \Elementor\Plugin::$instance->documents->get($post_id, false);
$doc->save(['elements' => $elements, 'settings' => ['hide_title' => 'yes', 'template' => 'elementor_header_footer']]);
```
Also set meta `_elementor_edit_mode=builder`, `_elementor_template_type=wp-page`,
`_wp_page_template` (`elementor_header_footer` for theme header/footer, `elementor_canvas` for bare
landing pages), `_elementor_version`.

Patching an existing page instead (small, surgical edits):
1. **Re-read** `json_decode(get_post_meta($id,'_elementor_data',true), true)`. Humans edit in the
   editor; never re-apply an old copy.
2. **Back up** the raw value first (`update_option('backup_<id>_<label>', $raw, false)`).
3. Find elements **by id or css class** with a recursive function (`foreach ($a as $k => $e)` and write
   back through `$a[$k]`; reference bugs are common with closures).
4. Save: `update_post_meta($id, '_elementor_data', wp_slash(wp_json_encode($d, JSON_UNESCAPED_UNICODE)));`
   (`JSON_UNESCAPED_UNICODE` keeps £/€ intact; `wp_slash` is required).
5. Flush **that page only**: `delete_post_meta($id,'_elementor_css'); delete_post_meta($id,'_elementor_element_cache');`
6. Tell the human to **reload any open Elementor tab**: a stale editor tab will overwrite your write on its next save.

Never call `Plugin::$instance->files_manager->clear_cache()` on production: it regenerates CSS
site-wide and a page cache can then serve every page unstyled.

## 3. Global kit (do this before any page)

Write the kit (`get_option('elementor_active_kit')`, meta `_elementor_page_settings`):
- `system_colors` (primary, secondary, text, accent) + `custom_colors` (soft bg, hover shades, white).
- `system_typography` (headings, sub-headings, body, buttons) in rem.
- `h1`–`h4` colour/family/weight/size/letter-spacing, `body_*`, `link_normal_color`/`link_hover_color`,
  `button_*` (colours, radius, padding), `container_width` 1200, `space_between_widgets`.
- Site name, logo, favicon.

Performance options that are safe on new builds: local Google fonts, `font_display=swap`,
`css_print_method=external`, optimised image loading, lazy-load backgrounds, element cache,
experiments `container`, `e_font_icon_svg`, `e_optimized_markup`, `nested-elements`.

## 4. Global blocks on Elementor free

Elementor's template embed is Pro-only. With the free **Header Footer Elementor** plugin, save each
repeated section (trust bar, values, why-us, reviews, areas, final CTA) as a "Custom Block" template
(post type `elementor-hf`, type `custom`) and place it on pages with a Shortcode widget
`[hfe_template id="X"]` inside a zero-padding wrapper container. Editing the block updates every page.
Give blocks a meta key so scripts can find them by name, not ID. After handover never re-run the
script that builds blocks: it would overwrite the client's edits.

Header and footer are also HFE templates (or Theme Builder on Pro). Nav menus: rebuild from real
pages in a script so links never 404.

## 5. Forms (Forminator lessons)

- Embed with a Shortcode widget `[forminator_form id="N"]`. Style the form once via its own
  appearance settings or one small CSS file, not per page.
- **Every field needs `id`, `element_id` and slug all equal** (e.g. `checkbox-1`). A blank internal
  id makes `{all_fields}` print the question with an EMPTY answer. Fields created by code need their
  own wrapper id too (`form_id/wrapper_id = 'wrapper-<form>-<n>'`), otherwise page-breaks don't split.
- After-submit behaviour lives in `$form->behaviors[]` as well as settings; a cloned form inherits the
  redirect, so set both.
- Admin notification: one notification, all recipients comma-separated (one email to everyone, not
  one per person). Subject tags must reference fields that exist (a missing tag leaves "Name - - X").
  Set **Reply-To = `{email-1}`** so pressing Reply answers the customer.
- Don't print a field twice: `{all_fields}` already lists every field. Don't add footer lines like
  "Service: {checkbox-1}" on top, and make any plugin that injects extra lines skip if the email
  already contains that label.
- Checkbox/select tags in subjects print the option **values**; map them to labels if the client reads them.
- Test without sending real mail: set `Forminator_CForm_Front_Action::$prepared_data`, build a
  `Forminator_Form_Entry_Model` with `meta_data`, then run `forminator_replace_form_data()` +
  `forminator_replace_custom_form_data()` on the notification template and inspect the result.
- Back up form meta (`forminator_form_meta`) before every change.

## 6. SEO plumbing (Rank Math)

- Per page: `rank_math_title` (≤60 chars, keyword first), `rank_math_description` (140–158 chars, with a
  CTA), `rank_math_focus_keyword`, featured image for OG.
- Breadcrumbs: `[rank_math_breadcrumb]` in a Shortcode widget at the top of the hero.
- FAQ schema from the Toggle widget's `faq_schema`; extra Service/LocalBusiness JSON-LD from page meta
  output by one small mu-plugin.
- Drafts/test pages: robots `noindex,nofollow`. Production needs `blog_public=1`.

## 7. Caches

Know every layer: Elementor CSS + element cache (per page meta), the page cache plugin
(NitroPack, WP Rocket, LiteSpeed...), a CDN, and the browser. After a change purge **only the
changed URLs** with the cache plugin's API, then verify the public URL **without** a cache-busting
query string, because that's what visitors get. Rate-limit your own checks; don't hammer `/wp-json`.

## 8. Preview and verify (every change)

1. Server-side render check: `\Elementor\Plugin::$instance->frontend->get_builder_content_for_display($id, true)`
   contains your new text/element ids.
2. Screenshots with Playwright at **1366, ~900 and 390 px**, full page, sliced into readable parts,
   and actually look at them (overflow, wrapped columns, contrast, gaps).
3. For drafts you can't open publicly: write a temp HTML file (site stylesheets + rendered content)
   into uploads, screenshot it, **delete it immediately**. JS widgets (forms, carousels) won't run
   there, so verify their markup instead.
4. Click-test interactive bits (modals, toggles, forms) in the browser, not just by reading code.

## 9. Production safety

- Read-only first. Back up before every write (options/meta with a date label) and say where the backup is.
- New pages: draft + noindex until approved. Live pages: change only what was asked.
- No plugin/theme/option changes on production without explicit approval.
- mu-plugins: lint with `token_get_all($code, TOKEN_PARSE)`, deploy only if the live file's md5 matches
  what you expect, keep the previous version, loopback-test home + key pages after deploy and
  auto-restore on a 500/critical error. Wrap every hook in `try/catch (\Throwable)` so it can never
  block a form submission or an email.
- Secrets (API tokens, app passwords) go in options/env, never in page content, repos or logs.

## 10. Gotchas collected the hard way

- Linked images in the Image widget shrink (inline `<a>`): give `a{display:block}` via a class.
- An SVG in the Icon widget is flattened to one colour; multicolour logos go in an Image widget.
- Brand icons need library `fa-brands`.
- The legacy Accordion always opens its first item; use Toggle for FAQs.
- Elementor `Deprecated ... controls-stack.php` warnings are harmless; suppress them in output.
- Big pages can exhaust WP-CLI memory; raise `memory_limit` on the php call.
- If a human renamed element IDs or anchors in the editor, re-check every `#anchor` link after your edit.
- `files_manager->clear_cache()` = site-wide CSS regeneration; avoid on live sites.
- Clean revisions before migrating (`WP_POST_REVISIONS` 5); a builder site can carry 100 MB of them.
