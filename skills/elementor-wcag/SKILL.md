---
name: elementor-wcag
description: WCAG 2.1 Level AA compliance auditor and auto-fixer for WordPress sites built with Elementor. Audits every page for accessibility violations, auto-fixes what can be fixed programmatically, and reports what requires a design decision or manual intervention.
compatibility: "WordPress 6.x, Elementor (Free or Pro), a PHP-execution bridge (e.g. WP-CLI `wp eval`, an MCP server, or a must-use plugin), Playwright CLI"
license: MIT
---

# Elementor WCAG 2.1 AA Compliance Agent

Audit and remediate accessibility issues across a WordPress + Elementor site against WCAG 2.1 Level AA standards. Execute in three phases: **Audit** (read-only), **Fix** (auto-apply safe fixes), **Verify** (screenshots + confirmation).

This skill reads and writes Elementor page data, which is stored as JSON in the `_elementor_data` post meta field. All checks and fixes operate on that structure.

---

## Configuration

Before running, set these values for the target site. Replace every `PAGE_ID`, slug, and URL placeholder below with the real values.

```
BASE_URL   = https://example.com          # site root (use the local/staging URL when developing)
HEADER_ID  = <header template post ID>     # Elementor header template (Theme Builder) — or omit if theme renders header
FOOTER_ID  = <footer template post ID>     # Elementor footer template — or omit
```

**Page registry** — fill in one row per page you want audited:

| Page | Slug | Post ID |
|---|---|---|
| Home | `/` | `<id>` |
| … | … | `<id>` |

Resolve an unknown ID from its slug:
```php
$p = get_page_by_path('your-slug'); echo $p->ID;
```

List all published pages and their IDs:
```php
foreach (get_posts(['post_type'=>'page','numberposts'=>-1,'post_status'=>'publish']) as $p) {
    echo $p->ID . ' | ' . $p->post_name . ' | ' . $p->post_title . "\n";
}
```

### Brand palette (fill in before the contrast audit)

Contrast checks need the site's real colors. List every text/background/accent color and its hex value, then compute the ratios (or let the audit script flag known-bad hexes). A combination **passes** AA when the ratio is ≥ 4.5:1 for normal text, or ≥ 3:1 for large text (≥ 18px regular / ≥ 14px bold) and for UI/graphics.

| Foreground | Background | Ratio | AA Normal (4.5:1) | AA Large (3:1) |
|---|---|---|---|---|
| `#______` | `#______` | `_._:1` | ? | ? |

> Common failure mode: a bright/pastel brand color (mint, lime, sky, amber) used as **text or as a button background with white text**. These almost always fail 4.5:1. The fix is usually to darken the text color (e.g. to the site's near-black) rather than change the brand color. **Never auto-change a brand color without explicit user approval** — flag it and present remediation options.

---

## Invocation

```
/elementor-wcag             → full audit + auto-fix all configured pages
/elementor-wcag audit       → Phase 1 only (read-only, produces report table)
/elementor-wcag fix         → Phase 2 only (apply auto-fixes to previously-audited issues)
/elementor-wcag verify      → Phase 3 only (screenshots at all breakpoints + 320px reflow)
/elementor-wcag <slug>      → audit + fix a single page
/elementor-wcag contrast    → color contrast sub-audit only (all pages)
/elementor-wcag headings    → heading hierarchy sub-audit only (all pages)
/elementor-wcag images      → alt text sub-audit only (all pages)
/elementor-wcag aria        → ARIA / keyboard sub-audit only (all pages)
/elementor-wcag forms       → form accessibility sub-audit only
```

---

## Running PHP against the site

Every PHP snippet below assumes a way to execute PHP inside the WordPress runtime. Any of these work — pick whatever the project already has:

- **WP-CLI:** `wp eval-file script.php` or `wp eval '<code>'`
- **An MCP server** that exposes an `execute-php` ability
- **A temporary must-use plugin** dropped in `wp-content/mu-plugins/`

### Execution rules (learned the hard way)

- If your bridge runs code in an **already-open PHP context** (most `execute-php` abilities do), **omit the `<?php` tag** — adding it causes a parse error. Standalone files passed to `wp eval-file` **do** need `<?php`.
- **Always `wp_slash()` before saving** Elementor data: `update_post_meta($id, '_elementor_data', wp_slash($json))` — without it WordPress strips the backslashes and corrupts the JSON.
- **Always encode with** `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — Elementor expects clean JSON.
- **Flush the CSS cache after every save:**
  ```php
  delete_post_meta($id, '_elementor_css');
  Elementor\Plugin::$instance->files_manager->clear_cache();
  wp_update_post(['ID' => $id, 'post_modified' => current_time('mysql')]);
  ```
- If your bridge passes code as a JSON string, **escape namespace separators** — write `Elementor\\Plugin`, not `Elementor\Plugin`. A lone `\P` is an invalid JSON escape.
- If your bridge truncates or fails on large payloads, keep each block small and write longer fix scripts to a file first, then include them.
- **Decode → modify → re-encode in a single execution** to avoid partial saves.

A recursive patch helper keeps element edits safe and readable:
```php
function patch_el(&$els, $id, $fn) {
    foreach ($els as &$el) {
        if (($el['id'] ?? '') === $id) { $fn($el); return true; }
        if (!empty($el['elements']) && patch_el($el['elements'], $id, $fn)) return true;
    }
    return false;
}
```

---

## Phase 1 — Audit (Read-Only)

Run all checks across all configured pages. Use PHP for data checks and Playwright CLI for visual checks.

### Check A — Alt Text (1.1.1)

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
function wcag_images(&$els, &$out) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'image') {
            $s = $el['settings'] ?? [];
            $alt = $s['image_alt'] ?? $s['image']['alt'] ?? '';
            $out[] = ['id'=>$el['id'], 'url'=>$s['image']['url']??'(none)', 'alt'=>$alt, 'ok'=>($alt !== '')];
        }
        if (!empty($el['elements'])) wcag_images($el['elements'], $out);
    }
}
$imgs = []; wcag_images($d, $imgs);
echo json_encode($imgs, JSON_PRETTY_PRINT);
```

Flag any image where `ok` is `false`. Decide separately whether each is **decorative** (set `alt=""` explicitly) or **informational** (needs descriptive alt text).

### Check B — Heading Hierarchy (1.3.1, 2.4.6)

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
function wcag_headings(&$els, &$out) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'heading') {
            $s = $el['settings'] ?? [];
            $out[] = ['id'=>$el['id'], 'tag'=>$s['header_size']??'h2', 'text'=>substr(strip_tags($s['title']??''),0,60)];
        }
        if (!empty($el['elements'])) wcag_headings($el['elements'], $out);
    }
}
$h=[]; wcag_headings($d,$h); echo json_encode($h, JSON_PRETTY_PRINT);
```

Rules: exactly one `h1` per page; no skipped levels (h1 → h3 with no h2); headings in logical document order.

### Check C — Color Contrast in Content (1.4.3)

Fill `$failing` with the lowercase hex codes that fail AA on their typical backgrounds (from the palette table above).

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
$failing = ['#______','#______']; // e.g. brand pastels that fail on white
function wcag_contrast(&$els, &$out, $failing) {
    foreach ($els as &$el) {
        $s = $el['settings'] ?? [];
        $t = $el['widgetType'] ?? $el['elType'] ?? '';
        foreach (['color','text_color','button_text_color','heading_color'] as $f) {
            if (!empty($s[$f]) && in_array(strtolower($s[$f]), $failing))
                $out[] = ['id'=>$el['id'],'type'=>$t,'field'=>$f,'value'=>$s[$f]];
        }
        foreach (['html','editor','title'] as $f) {
            if (!empty($s[$f])) foreach ($failing as $hex)
                if (stripos($s[$f], $hex) !== false)
                    $out[] = ['id'=>$el['id'],'type'=>$t,'field'=>"inline:$f",'value'=>$hex];
        }
        if ($t==='button' && !empty($s['background_color']) && in_array(strtolower($s['background_color']), $failing))
            $out[] = ['id'=>$el['id'],'type'=>'button','field'=>'background_color','value'=>'light-bg-with-white-text'];
        if (!empty($el['elements'])) wcag_contrast($el['elements'], $out, $failing);
    }
}
$c=[]; wcag_contrast($d,$c,$failing); echo json_encode($c, JSON_PRETTY_PRINT);
```

### Check D — Focus Visible (2.4.7)

```php
$kit_id  = get_option('elementor_active_kit');
$kit_css = get_post_meta($kit_id, '_elementor_page_settings', true);
$css     = is_array($kit_css) ? ($kit_css['custom_css'] ?? '') : '';
echo (strpos($css, 'focus') !== false) ? "focus CSS in kit\n" : "NO focus CSS in kit\n";
echo 'Global custom_css: ' . (get_option('elementor_custom_css') ?: '(empty)');
```

### Check E — Skip Navigation (2.4.1)

```php
$d = json_decode(get_post_meta(HEADER_ID, '_elementor_data', true), true);
echo strpos(json_encode($d), 'skip') !== false ? 'Skip link found' : 'NO skip link — needs injection';
```

If the header is rendered by the theme (not an Elementor template), check the rendered HTML instead:
```bash
curl -sk BASE_URL | grep -i "skip"
```

### Check F — Page Titles (2.4.2)

```php
$pages = [/* PAGE_IDs */];
foreach ($pages as $id) {
    $wp_title = get_the_title($id);
    $yoast    = get_post_meta($id, '_yoast_wpseo_title', true); // adjust meta key for your SEO plugin
    echo "ID $id | WP: $wp_title | SEO: " . ($yoast ?: '(none)') . "\n";
}
```

Pass: each page has a unique, descriptive title. Fail: duplicate or generic titles.

### Check G — Link Purpose (2.4.4)

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
$generic = ['click here','read more','learn more','more','here','click','submit','link','go'];
function wcag_links(&$els, &$out, $generic) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'button') {
            $text = strtolower(trim(strip_tags($el['settings']['text'] ?? '')));
            if (in_array($text, $generic) || strlen($text) < 3)
                $out[] = ['id'=>$el['id'],'text'=>$text,'url'=>$el['settings']['link']['url']??''];
        }
        if (!empty($el['elements'])) wcag_links($el['elements'], $out, $generic);
    }
}
$l=[]; wcag_links($d,$l,$generic); echo json_encode($l, JSON_PRETTY_PRINT);
```

### Check H — HTML Lang Attribute (3.1.1)

```bash
curl -sk BASE_URL | grep -o '<html[^>]*>'
```
Expected: `<html lang="en-US" …>` (or the site's real language). WordPress emits this via `language_attributes()`; a missing lang means a theme template fix.

### Check I — SVG Images / ARIA (4.1.2)

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
function wcag_svg(&$els, &$out) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'image') {
            $url = $el['settings']['image']['url'] ?? '';
            if (strpos($url, '.svg') !== false) {
                $alt = $el['settings']['image_alt'] ?? $el['settings']['image']['alt'] ?? '';
                $out[] = ['id'=>$el['id'],'url'=>$url,'alt'=>$alt,'ok'=>($alt!=='')];
            }
        }
        if (!empty($el['elements'])) wcag_svg($el['elements'], $out);
    }
}
$s=[]; wcag_svg($d,$s); echo json_encode($s, JSON_PRETTY_PRINT);
```

### Check J — Form Labels (3.3.2, 2.4.6)

Screenshot the contact/lead page and visually confirm every input has a **visible** `<label>` (placeholders do not count). Check the rendered form markup for `<label for>`/`id` pairing.

```bash
npx playwright screenshot --ignore-https-errors --viewport-size="1440,900" --full-page "BASE_URL/contact" "qa/wcag-contact-labels.png"
```

### Check K — Reflow at 320px (1.4.10)

Screenshot every page at 320px. No horizontal scrolling; no lost content or functionality.

```bash
npx playwright screenshot --ignore-https-errors --viewport-size="320,568" --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-320.png"
```

---

## Phase 2 — Auto-Fixes

Apply only after reporting audit results and receiving approval. **Never auto-change brand colors without explicit user sign-off.**

### Fix 1 — Skip Navigation Link

Prepend a visually-hidden skip link as the first focusable element in the header. It becomes visible on keyboard focus. (If the theme renders the header, add this via a theme/child-theme template or a `wp_body_open` hook instead.)

```php
$id = HEADER_ID;
$d = json_decode(get_post_meta($id, '_elementor_data', true), true);
$skip = [
    'id' => 'wcagskipnav',
    'elType' => 'widget',
    'widgetType' => 'html',
    'settings' => [
        'html' => '<a class="wcag-skip-main" href="#main-content">Skip to main content</a>',
        'custom_css' => '.wcag-skip-main{position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden;}.wcag-skip-main:focus{position:fixed;top:0;left:0;width:auto;height:auto;padding:12px 24px;background:#111;color:#fff;font-size:16px;font-weight:600;z-index:99999;text-decoration:none;border-radius:0 0 4px 0;}',
    ],
    'elements' => [],
];
if (!empty($d[0]['elements'])) array_unshift($d[0]['elements'], $skip);
else array_unshift($d, $skip);
$j = json_encode($d, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
update_post_meta($id, '_elementor_data', wp_slash($j));
delete_post_meta($id, '_elementor_css');
Elementor\Plugin::$instance->files_manager->clear_cache();
wp_update_post(['ID'=>$id,'post_modified'=>current_time('mysql')]);
echo 'skip nav injected';
```

### Fix 2 — Focus Visible CSS (2.4.7)

```php
$existing = get_option('elementor_custom_css', '');
$focus = "\n/* WCAG 2.1 AA — 2.4.7 Focus Visible */\n*:focus-visible{outline:3px solid #111!important;outline-offset:3px!important;border-radius:2px!important;}\na:focus-visible,button:focus-visible,.elementor-button:focus-visible{outline:3px solid #111!important;outline-offset:3px!important;}";
if (strpos($existing, 'focus-visible') === false) {
    update_option('elementor_custom_css', $existing . $focus);
    echo 'Focus CSS injected';
} else echo 'Focus CSS already present';
```
Use a focus-ring color that has ≥ 3:1 contrast against your section backgrounds.

### Fix 3 — `main-content` Anchor (2.4.1)

The skip-link target needs a matching `id="main-content"`. Prepend this to each page's first content section (`$d[0]['elements']`, **not** the header template):

```php
$anchor = [
    'id' => 'wcagmainanchor',
    'elType' => 'widget',
    'widgetType' => 'html',
    'settings' => ['html' => '<span id="main-content" aria-hidden="true" style="position:absolute;top:0;"></span>'],
    'elements' => [],
];
```

### Fix 4 — Decorative SVG / Image alt="" (1.1.1, 4.1.2)

```php
function wcag_fix_svg_alt(&$els) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'image') {
            $url = $el['settings']['image']['url'] ?? '';
            if (strpos($url, '.svg') !== false && !array_key_exists('image_alt', $el['settings'])) {
                $el['settings']['image_alt'] = ''; // decorative illustration
            }
        }
        if (!empty($el['elements'])) wcag_fix_svg_alt($el['elements']);
    }
}
```
For informational images, set a descriptive string instead of `''`.

### Fix 5 — Page Titles (2.4.2)

```php
$titles = [
    /* PAGE_ID => 'Page Name | Site Name', */
];
foreach ($titles as $id => $title) {
    if (empty(get_post_meta($id, '_yoast_wpseo_title', true))) { // adjust meta key for your SEO plugin
        update_post_meta($id, '_yoast_wpseo_title', $title);
        echo "Set title for ID $id\n";
    } else echo "ID $id already has a title\n";
}
```

### Fix 6 — HTML Lang (3.1.1)

Verify `<html lang>` via curl. If missing, it is a theme issue — confirm the theme calls `language_attributes()` in `<html>`. As a fallback, set the WordPress locale:
```php
update_option('WPLANG', 'en_US');
```

---

## Phase 3 — Verify

Screenshot every modified page at four breakpoints:

```bash
npx playwright screenshot --ignore-https-errors --viewport-size="1440,900" --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-desktop.png"  # Desktop
npx playwright screenshot --ignore-https-errors --viewport-size="1024,768" --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-tablet.png"   # Tablet
npx playwright screenshot --ignore-https-errors --viewport-size="390,844"  --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-mobile.png"   # Mobile
npx playwright screenshot --ignore-https-errors --viewport-size="320,568"  --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-320.png"      # Reflow (1.4.10)
```

Confirm: skip link hidden at rest (visible on focus), focus ring visible when tabbing, no horizontal overflow at 320px, `#main-content` present in source.

Confirm fixes persisted:
```php
$d = json_decode(get_post_meta(HEADER_ID, '_elementor_data', true), true);
echo strpos(json_encode($d), 'wcag-skip-main') !== false ? 'PASS: skip nav present' : 'FAIL: skip nav missing';
```

> The `--ignore-https-errors` flag is required for local/staging sites with self-signed certificates. The Playwright **MCP** browser cannot bypass those certs — use the **CLI** for local sites.

---

## Output Format

```
## WCAG 2.1 AA Audit Report — [Date]

### CRITICAL — Requires Design Decision
| Issue | Affected Elements | Pages | Current Ratio | Required | Remediation Options |
|---|---|---|---|---|---|

### Auto-Fixed
| Fix | Criterion | Pages Affected | Count |
|---|---|---|---|

### Manual Action Required
| Criterion | Page | Element ID | Issue | Action |
|---|---|---|---|---|

### PASS/FAIL Summary
| Criterion | Level | Status | Notes |
|---|---|---|---|
```

See `references/WCAG-CHECKS.md` for the full per-criterion reference: what each criterion requires, how to check it in this stack, pass/fail determination, and the fix pattern.

---

## What This Skill Does NOT Auto-Fix

Requires human judgment or is outside programmatic reach:

- **Color contrast remediation** — design decision; needs client/owner approval
- **Keyboard navigation order & traps** — requires a live Tab-key test
- **Animation / motion / seizure risk** — flag if video or animation is added
- **Form error messages & status roles** — depends on the active form plugin (CF7, WPForms, Gravity Forms…)
- **Custom dropdown / mega-menu ARIA** — manual review
- **Screen reader testing** — must be done with NVDA / VoiceOver
- **1.4.12 Text Spacing** — needs a browser bookmarklet/extension
