# WCAG 2.1 AA — Detailed Check Reference

For WordPress + Elementor sites. Each entry covers: what the criterion requires, how to check it in this stack, pass/fail determination, and the fix pattern if auto-fixable.

Throughout, `PAGE_ID` is the post ID of the page being audited, `HEADER_ID`/`FOOTER_ID` are Elementor header/footer template IDs (where used), and `BASE_URL` is the site root. See `SKILL.md` → **Configuration** for how to resolve these.

---

## 1 Perceivable

### 1.1.1 Non-text Content (Level A)

**Requires:** All non-text content has a text alternative serving the same purpose.

**In Elementor:** Every `image` widget has either:
- A non-empty `settings.image_alt` → informational image, alt describes the content
- An explicitly empty `settings.image_alt = ''` → decorative image, screen reader skips it
- A missing/null `image_alt` key → FAIL — ambiguous, must be resolved

Purely decorative illustrations (e.g. stock SVG art that reinforces copy without adding unique information) should be marked `alt=""`.

**Audit PHP:**
```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
function wcag_alt(&$els, &$out) {
    foreach ($els as &$el) {
        if (($el['widgetType'] ?? '') === 'image') {
            $s = $el['settings'] ?? [];
            $alt = array_key_exists('image_alt', $s) ? $s['image_alt'] : '__MISSING__';
            $out[] = ['id'=>$el['id'], 'url'=>basename($s['image']['url']??''), 'alt'=>$alt];
        }
        if (!empty($el['elements'])) wcag_alt($el['elements'], $out);
    }
}
$r=[]; wcag_alt($d,$r); echo json_encode($r, JSON_PRETTY_PRINT);
```

**Pass:** Every image has the `image_alt` key present (even if empty `""`).
**Fail:** `image_alt` is missing, or contains an auto-generated filename as alt.

**Fix (decorative):** `$el['settings']['image_alt'] = '';`
**Fix (informational):** `$el['settings']['image_alt'] = 'Descriptive text here';`

---

### 1.3.1 Info and Relationships (Level A)

**Requires:** Structure and relationships conveyed through presentation can be programmatically determined.

**In Elementor:** Heading widgets (`widgetType: heading`) must use semantic levels (`header_size: h1/h2/h3`), not visual styling. Text that looks like a heading but is a plain `text-editor` widget fails this.

**Audit PHP:**
```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
function wcag_semantic(&$els, &$out) {
    foreach ($els as &$el) {
        $t = $el['widgetType'] ?? '';
        $s = $el['settings'] ?? [];
        if ($t === 'heading')
            $out['headings'][] = ['id'=>$el['id'], 'level'=>$s['header_size']??'h2', 'text'=>substr(strip_tags($s['title']??''),0,50)];
        if ($t === 'text-editor' && preg_match('/<(h[1-6])[^>]*>/', $s['editor']??'', $m))
            $out['inline_headings'][] = ['id'=>$el['id'], 'tag'=>$m[1]];
        if (!empty($el['elements'])) wcag_semantic($el['elements'], $out);
    }
}
$r=['headings'=>[],'inline_headings'=>[]]; wcag_semantic($d,$r); echo json_encode($r, JSON_PRETTY_PRINT);
```

**Pass:** Section titles use the `heading` widget with appropriate `header_size`; no structural headings buried in `text-editor` HTML.
**Fix:** No auto-fix — changing widget type requires recreating the element.

---

### 1.3.2 Meaningful Sequence (Level A)

**Requires:** When sequence affects meaning, the correct reading order is programmatically determinable.

**In Elementor Flexbox:** Visual order = DOM order when `flex_direction: row`. CSS `order` tricks, `row-reverse`, or absolute positioning can break this. Tab through the page and confirm focus follows the visual order.

**Fix:** Reorder elements in the Elementor data array to match intended reading order.

---

### 1.4.1 Use of Color (Level A)

**Requires:** Color is not the only means of conveying information.

**Check:** Body links underlined or otherwise distinguishable beyond color; form errors carry an icon or text label, not just red; category/eyebrow labels don't rely on color alone. Visual inspection only — no PHP check.

---

### 1.4.3 Contrast (Minimum) — Level AA

**Requires:** Text ≥ 4.5:1 against its background; large text (≥ 18px regular / ≥ 14px bold) ≥ 3:1.

**Method:** Build the site's palette table (see `SKILL.md` → Configuration), compute each foreground/background ratio, and list the failing hexes. Then scan the Elementor data for those hexes in text fields:

```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
$failing = ['#______','#______']; // lowercase hexes that fail on their usual bg
function wcag_colorcheck(&$els, &$out, $failing) {
    foreach ($els as &$el) {
        $s = $el['settings'] ?? [];
        foreach (['color','text_color','button_text_color','heading_color'] as $f)
            if (!empty($s[$f]) && in_array(strtolower($s[$f]), $failing))
                $out[] = ['id'=>$el['id'],'type'=>$el['widgetType']??'','field'=>$f,'value'=>$s[$f]];
        foreach (['html','editor','title'] as $f)
            if (!empty($s[$f])) foreach ($failing as $hex)
                if (stripos($s[$f], $hex) !== false)
                    $out[] = ['id'=>$el['id'],'type'=>$el['widgetType']??'','field'=>"inline:$f",'value'=>$hex];
        if (($el['widgetType']??'')==='button' && !empty($s['background_color']) && in_array(strtolower($s['background_color']), $failing))
            $out[] = ['id'=>$el['id'],'type'=>'button','field'=>'background_color','value'=>'light-bg+white-text'];
        if (!empty($el['elements'])) wcag_colorcheck($el['elements'], $out, $failing);
    }
}
$r=[]; wcag_colorcheck($d,$r,$failing); echo json_encode($r, JSON_PRETTY_PRINT);
```

**Remediation options (present to user — do NOT auto-apply):**
- **A (usually best):** Darken the *text* color (e.g. to the site's near-black) while keeping the brand background. Highest contrast, least disruptive.
- **B:** Use a darker shade of the brand color, valid for text only if it's consistently ≥ 18px (large-text threshold of 3:1).
- **C:** Replace the brand color entirely — requires owner approval and a design refresh.

---

### 1.4.4 Resize Text (Level AA)

**Requires:** Text resizes to 200% without loss of content or functionality.

**Check:** The viewport meta must NOT include `maximum-scale` or `user-scalable=no`.
```bash
curl -sk BASE_URL | grep -i "viewport"
```
**Fix if found:** Remove those tokens from the theme template (theme file edit).

---

### 1.4.10 Reflow (Level AA)

**Requires:** No loss of content/functionality at 320px width without two-dimensional scrolling.

```bash
npx playwright screenshot --ignore-https-errors --viewport-size="320,568" --full-page "BASE_URL/PAGE-SLUG/" "qa/wcag-PAGE-320.png"
```

Common risk: card grids using `flex: 0 0 calc(33.333% - …)` that only collapse at a 767px breakpoint may still overflow at 320px. **Fix:** add/adjust the breakpoint (e.g. force single column at `max-width:374px`) in the row container's `custom_css`.

---

### 1.4.11 Non-text Contrast (Level AA)

**Requires:** UI components (buttons, inputs, focus rings) and informational graphics ≥ 3:1 against adjacent colors.

**Check:** Button borders/fills vs. their section background; form-input borders on white; low-opacity card borders (e.g. `rgba(0,0,0,0.1)`) often fail. Visual + ratio check.

---

### 1.4.12 Text Spacing (Level AA)

**Requires:** No content loss when line-height ≥ 1.5×, letter-spacing ≥ 0.12×, word-spacing ≥ 0.16×, paragraph spacing ≥ 2× font size are applied.

Inject the test CSS via a browser/bookmarklet, then screenshot and check for clipping:
```css
* { line-height: 1.5 !important; letter-spacing: 0.12em !important; word-spacing: 0.16em !important; }
p { margin-bottom: 2em !important; }
```
**Manual browser test** — not automatable via PHP.

---

## 2 Operable

### 2.1.1 Keyboard (Level A)

**Requires:** All functionality is keyboard-operable. Tab reaches every interactive element; Enter/Space activate them. Covers nav menus/dropdowns, CTA buttons, form fields + submit, modals. **Manual keyboard test** — not automatable.

### 2.1.2 No Keyboard Trap (Level A)

**Requires:** Focus never gets trapped. Highest risk: Elementor nav dropdowns/mega-menus and modals where Escape doesn't close or Tab can't exit. **Manual keyboard test.**

### 2.4.1 Bypass Blocks (Level A)

**Requires:** A mechanism to skip repeated navigation (skip-to-main-content link). **Fix:** inject a visually-hidden skip link as the first focusable element in the header — see `SKILL.md` → Fix 1 and Fix 3 (the matching `#main-content` anchor).
```php
$d = json_decode(get_post_meta(HEADER_ID, '_elementor_data', true), true);
echo strpos(json_encode($d), 'wcag-skip-main') !== false ? 'PASS' : 'FAIL';
```

### 2.4.2 Page Titled (Level A)

**Requires:** Each page has a descriptive, unique title — typically `[Page Name] | [Site Name]`.
```php
foreach ([/* PAGE_IDs */] as $id) {
    $yoast = get_post_meta($id, '_yoast_wpseo_title', true); // adjust key per SEO plugin
    $wp = get_the_title($id); $final = $yoast ?: $wp;
    echo "$id | " . ($yoast ? 'SEO set' : 'WP fallback') . " | $final\n";
}
```

### 2.4.3 Focus Order (Level A)

**Requires:** Focus order preserves meaning and operability. Risk where elements are reordered visually via negative margins or CSS `order`. **Tab-key test.**

### 2.4.4 Link Purpose in Context (Level A)

**Requires:** Each link's purpose is clear from its text (or text + context).
```php
$d = json_decode(get_post_meta(PAGE_ID, '_elementor_data', true), true);
$bad = ['click here','read more','learn more','more','here','click','go','link'];
function wcag_linkpurpose(&$els, &$out, $bad) {
    foreach ($els as &$el) {
        if (($el['widgetType']??'') === 'button') {
            $text = strtolower(trim(strip_tags($el['settings']['text']??'')));
            if (in_array($text, $bad) || strlen($text) < 3)
                $out[] = ['id'=>$el['id'],'text'=>$text,'url'=>$el['settings']['link']['url']??''];
        }
        if (!empty($el['elements'])) wcag_linkpurpose($el['elements'], $out, $bad);
    }
}
$r=[]; wcag_linkpurpose($d,$r,$bad); echo json_encode($r, JSON_PRETTY_PRINT);
```
**Fix:** Make button text self-describing — "Learn more about home insurance" instead of "Learn more".

### 2.4.5 Multiple Ways (Level AA)

**Requires:** More than one way to find a page (except steps in a process). The global nav plus either a site search or a sitemap/footer-links block satisfies this.

### 2.4.6 Headings and Labels (Level AA)

**Requires:** Headings and labels describe topic/purpose. Review extracted heading text (Check B); reject generic ("Section 1"). Also applies to form labels.

### 2.4.7 Focus Visible (Level AA)

**Requires:** A visible focus indicator for all keyboard-operable UI. Elementor defaults are often insufficient.
```php
$kit = get_option('elementor_active_kit');
$settings = get_post_meta($kit, '_elementor_page_settings', true);
echo 'Kit custom_css: ' . (is_array($settings) ? ($settings['custom_css']??'(none)') : '(none)') . "\n";
echo 'Global custom_css: ' . (get_option('elementor_custom_css') ?: '(none)');
```
**Fix:** Inject global focus CSS — see `SKILL.md` → Fix 2.

---

## 3 Understandable

### 3.1.1 Language of Page (Level A)

**Requires:** `<html lang="…">` identifies the primary language.
```bash
curl -sk BASE_URL | grep -o '<html[^>]*>'
```
Expected `<html lang="en-US" …>` (or the site's language). Missing → theme must call `language_attributes()`. Fallback: `update_option('WPLANG', 'en_US');`

### 3.2.3 Consistent Navigation (Level AA)

**Requires:** Navigation appears in the same relative order across pages. Using one shared header/footer template guarantees this.
```php
echo 'Header last modified: ' . get_post(HEADER_ID)->post_modified;
```

### 3.2.4 Consistent Identification (Level AA)

**Requires:** Same-function components are identified consistently (all primary CTAs use the same label; all phone links use `tel:+…`).
```php
$btns = [];
foreach ([/* PAGE_IDs */] as $id) {
    $d = json_decode(get_post_meta($id,'_elementor_data',true),true);
    function collect_btns(&$els,&$out,$pid){foreach($els as &$el){if(($el['widgetType']??'')==='button')$out[]=[$pid,strip_tags($el['settings']['text']??''),$el['settings']['link']['url']??''];if(!empty($el['elements']))collect_btns($el['elements'],$out,$pid);}}
    collect_btns($d,$btns,$id);
}
echo json_encode($btns, JSON_PRETTY_PRINT);
```

### 3.3.1 Error Identification (Level A)

**Requires:** Input errors are identified and described in text (name the field, describe the error — not color alone). Submit the form empty, screenshot, verify messages name the field. **Fix:** configure the form plugin's inline validation.

### 3.3.2 Labels or Instructions (Level A)

**Requires:** Inputs have visible, associated `<label>` elements (`for`/`id` or wrapping). Placeholders are not labels.
```bash
npx playwright screenshot --ignore-https-errors --viewport-size="1440,900" --full-page "BASE_URL/contact" "qa/wcag-contact-forms.png"
```

---

## 4 Robust

### 4.1.1 Parsing (Level A)

**Requires:** No duplicate IDs in the markup. Elementor IDs are unique, but form plugins/theme parts may collide.
```bash
curl -sk BASE_URL/PAGE-SLUG/ | grep -oP 'id="[^"]*"' | sort | uniq -d
```
**Fix:** resolve at the source (plugin settings, theme template).

### 4.1.2 Name, Role, Value (Level A)

**Requires:** UI components expose name, role, and state. High-risk on Elementor sites:

1. **Icon-only links** (social icons without text) — need `aria-label`.
2. **SVG illustrations** — `aria-hidden="true"` if decorative; `role="img"` + label if informational.
3. **Mobile nav toggle** (hamburger) — needs `aria-expanded` / `aria-controls`.

```php
$d = json_decode(get_post_meta(FOOTER_ID, '_elementor_data', true), true);
function wcag_icons(&$els, &$out) {
    foreach ($els as &$el) {
        if (($el['widgetType']??'') === 'icon') {
            $s = $el['settings'] ?? [];
            if (!empty($s['link']['url']) && empty($s['aria_label'] ?? ''))
                $out[] = ['id'=>$el['id'],'icon'=>$s['icon']['value']??'','url'=>$s['link']['url']??''];
        }
        if (!empty($el['elements'])) wcag_icons($el['elements'], $out);
    }
}
$r=[]; wcag_icons($d,$r); echo json_encode($r, JSON_PRETTY_PRINT);
```
**Fix (icons):** wrap the icon in an HTML widget with an `aria-label`, or set the widget's `aria_label` setting if available.

### 4.1.3 Status Messages (Level AA)

**Requires:** Status messages (form success/error, result counts) are announced without receiving focus — via `role="status"`, `role="alert"`, or `aria-live`. **Fix:** depends on the form plugin; enable accessible/ARIA messaging in its settings.

---

## Compliance Summary Matrix

| WCAG 2.1 Criterion | Level | Automatable | Auto-Fixable | Manual Required |
|---|---|---|---|---|
| 1.1.1 Non-text Content | A | Partial | Yes (decorative) | Yes (informational alt) |
| 1.3.1 Info and Relationships | A | Partial | No | Yes (structural review) |
| 1.3.2 Meaningful Sequence | A | No | No | Yes (visual review) |
| 1.4.1 Use of Color | A | No | No | Yes (visual review) |
| 1.4.3 Contrast (Minimum) | AA | Yes | No (design decision) | Yes (approval) |
| 1.4.4 Resize Text | AA | Partial | No | Yes (meta viewport) |
| 1.4.10 Reflow | AA | Yes (screenshot) | Partial | Yes (review) |
| 1.4.11 Non-text Contrast | AA | No | No | Yes (visual review) |
| 1.4.12 Text Spacing | AA | No | No | Yes (bookmarklet) |
| 2.1.1 Keyboard | A | No | No | Yes (keyboard test) |
| 2.1.2 No Keyboard Trap | A | No | No | Yes (keyboard test) |
| 2.4.1 Bypass Blocks | A | Yes | Yes (skip nav) | No |
| 2.4.2 Page Titled | A | Yes | Yes (SEO titles) | No |
| 2.4.3 Focus Order | A | No | No | Yes (keyboard test) |
| 2.4.4 Link Purpose | A | Partial | No | Yes (review) |
| 2.4.5 Multiple Ways | AA | No | No | Yes (site structure) |
| 2.4.6 Headings and Labels | AA | Yes | No | Yes (review) |
| 2.4.7 Focus Visible | AA | Yes | Yes (global CSS) | No |
| 3.1.1 Language of Page | A | Yes | Yes (WP locale) | No |
| 3.2.3 Consistent Navigation | AA | Yes | No | No (shared template) |
| 3.2.4 Consistent Identification | AA | Partial | No | Yes (review) |
| 3.3.1 Error Identification | A | No | No | Yes (form plugin) |
| 3.3.2 Labels or Instructions | A | No | No | Yes (form plugin) |
| 4.1.1 Parsing | A | Yes (curl+grep) | No | Minor (per finding) |
| 4.1.2 Name, Role, Value | A | Partial | Partial (aria-hidden) | Yes (icons/menus) |
| 4.1.3 Status Messages | AA | No | No | Yes (form plugin) |
