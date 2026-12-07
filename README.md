# Elementor UI Skills

Two agent skills (for Claude Code and other agents that read `SKILL.md` files) for building premium,
client-editable WordPress sites with **pure Elementor**: native containers and widgets only, no HTML
widgets and no hand-coded page markup.

| Skill | What it covers |
|---|---|
| [`elementor-ui`](elementor-ui/SKILL.md) | Design system, styling guidelines, layout maths, responsive rules, SEO heading structure, copy rules, component recipes and the Elementor JSON settings that work. |
| [`wordpress-elementor-ops`](wordpress-elementor-ops/SKILL.md) | Building pages from code (WP-CLI / MCP / mu-plugins), saving and patching `_elementor_data`, the global kit, global blocks on Elementor free, Forminator forms and emails, Rank Math, caches, previews and production safety. |

These rules come from real client builds: a multi-page cleaning-company site and a property-compliance
site with landing pages, blogs and lead forms.

## Install (Claude Code)

```bash
git clone https://github.com/ehtishamnaveed/elementor-ui-skills.git
cp -r elementor-ui-skills/elementor-ui elementor-ui-skills/wordpress-elementor-ops ~/.claude/skills/
```

Then ask for things like "build a service page in Elementor" or "restyle the hero section", and the
skills load automatically.

## Core principles

1. **Native Elementor only.** If the client can't click it and edit it, it's wrong.
2. **Design system first.** Colours, fonts and buttons go in the global kit; pages inherit them.
3. **Responsive by settings, not duplicates.** One section, per-device widths/sizes.
4. **% widths + gaps < 100%**, or Elementor wraps your columns.
5. **Never invent facts** (reviews, ratings, prices, years).
6. **Back up, change only what was asked, verify with screenshots.**

## License

MIT
