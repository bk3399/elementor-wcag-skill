# Elementor WCAG 2.1 AA Skill

A [Claude Code](https://claude.com/claude-code) / Agent skill that audits and remediates **WCAG 2.1 Level AA** accessibility issues on WordPress sites built with **Elementor**.

It works directly against Elementor's page data (`_elementor_data` post meta), so it can find and fix issues at the source — not just report them from the rendered HTML.

## What it does

The skill runs in three phases:

1. **Audit** (read-only) — scans every configured page for alt text, heading hierarchy, color contrast, focus visibility, skip links, page titles, link purpose, language, SVG/ARIA, form labels, and 320px reflow.
2. **Fix** (auto-apply safe fixes) — injects a skip-to-content link, a global focus ring, `#main-content` anchors, decorative `alt=""`, and SEO page titles. Brand-color changes are **never** applied automatically — they are flagged for a design decision.
3. **Verify** — screenshots each page at desktop / tablet / mobile / 320px and confirms the fixes persisted.

It produces a structured audit report split into **Critical (design decision)**, **Auto-Fixed**, **Manual Action Required**, and a per-criterion **PASS/FAIL** matrix.

## Coverage

26 WCAG 2.1 success criteria across all four principles (Perceivable, Operable, Understandable, Robust). See [`skills/elementor-wcag/references/WCAG-CHECKS.md`](skills/elementor-wcag/references/WCAG-CHECKS.md) for the full per-criterion reference: what each requires, how it's checked in this stack, pass/fail rules, and the fix pattern.

## Requirements

- WordPress 6.x with Elementor (Free or Pro)
- A way to run PHP inside the WordPress runtime — any of:
  - **WP-CLI** (`wp eval` / `wp eval-file`)
  - an **MCP server** exposing an `execute-php` ability
  - a temporary **must-use plugin** in `wp-content/mu-plugins/`
- **Playwright CLI** for screenshots (`npx playwright screenshot`)

## Install

### Claude Code

Copy the skill into your Claude Code skills directory:

```bash
# project-level
mkdir -p .claude/skills
cp -r skills/elementor-wcag .claude/skills/

# or user-level (available in every project)
cp -r skills/elementor-wcag ~/.claude/skills/
```

Then invoke it with `/elementor-wcag` (see the invocation table in the skill).

### Other agent runtimes

`skills/elementor-wcag/SKILL.md` is a self-contained Markdown skill. Point any agent that supports Markdown skills/instructions at that file and its `references/` folder.

## Configure

Before the first run, open `SKILL.md` and fill in the **Configuration** section:

- `BASE_URL`, `HEADER_ID`, `FOOTER_ID`
- the **page registry** (one row per page, with post IDs)
- the **brand palette** table and the list of failing hex colors for the contrast scan

The skill includes PHP one-liners to resolve page IDs from slugs.

## Usage

```
/elementor-wcag             # full audit + auto-fix on all configured pages
/elementor-wcag audit       # read-only audit, produces the report
/elementor-wcag fix         # apply auto-fixes
/elementor-wcag verify      # screenshots at all breakpoints + 320px reflow
/elementor-wcag contrast    # contrast sub-audit only
/elementor-wcag <slug>      # single page
```

## Safety notes

- The skill always **decodes → modifies → re-encodes** Elementor JSON in a single execution and `wp_slash()`es before saving, to avoid partial/corrupt writes.
- It **never changes brand colors automatically** — contrast failures are reported with remediation options for you to approve.
- Test on staging first. Back up your database before running the Fix phase on production.

## Disclaimer

This tool automates the mechanical parts of an accessibility audit. It does **not** replace manual testing — keyboard navigation, screen-reader testing (NVDA/VoiceOver), and text-spacing checks still require a human. Passing the automated checks is necessary but not sufficient for full WCAG 2.1 AA conformance.

## License

[MIT](LICENSE)
