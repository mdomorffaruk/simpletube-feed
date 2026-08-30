# SimpleTube Feed — Security Review

**Product:** SimpleTube Feed Lite v1.0.0
**Date:** Audited as part of the Lite completion gate.
**Scope:** All PHP source in `lite/` plus the standalone test suite in `tests/`.

This document records an explicit line-by-line review surface. The plugin
was designed from the start as security-sensitive; the controls below are
implemented and verified by automated tests where noted.

---

## Trust boundaries

The plugin **never trusts** any of the following without validation:

1. Shortcode attributes (`STF_Shortcode::normalize_attributes`).
2. Admin settings (`STF_Settings::sanitize_settings`).
3. URL query/GET parameters.
4. POST data.
5. External feed data (YouTube Atom feed content).
6. External image/host values from the feed.

---

## Controls by threat

### XSS (reflected, stored, DOM)
- All output is escaped with `esc_html`, `esc_attr`, or `esc_url`
  (`STF_Renderer`, `STF_Settings::render_page`).
- Feed titles/descriptions are sanitized with `sanitize_text_field` at parse
  time (`STF_Feed_Parser::extract_entry`).
- Settings echoed in the admin are escaped before render.
- **Verified by:** automated tests `renderer escapes output safely`.

### CSRF
- Both privileged admin actions (`stf_save_settings`, `stf_clear_cache`) are
  gated by `check_admin_referer()` + `wp_nonce_field()`.
- **Verified by:** tests `mismatched nonce is denied`.

### Privilege escalation / missing capability checks
- Admin actions check `current_user_can('manage_options')` before acting.
- **Verified by:** tests `settings save without capability is denied`,
  `clear cache without capability is denied`.

### Unsafe / malformed options
- Settings are sanitized (regex for channel, integer capping for limit,
  whitelist for layout, boolean coercion for toggles) before `update_option`.
- Options stored with `autoload = false`.

### Arbitrary HTTP requests / SSRF
- Outbound requests are restricted to the fixed, documented endpoint
  `https://www.youtube.com/feeds/videos.xml?channel_id=<validated>`.
  The host is hard-coded; only a validated channel id is interpolated
  (regex `[A-Za-z0-9_-]{6,64}`, then `rawurlencode`).
- `redirection` is capped to 2 to avoid following open redirects.
- Thumbnail URLs are restricted to `i.ytimg.com` / `img.youtube.com`
  (`is_yt_cdn_url`); otherwise a safe standard thumbnail is used.
- **Verified by:** test `fetch returns items on success with HTTPS-only URL`
  asserts the request URL is the official HTTPS endpoint.

### Unsafe redirects
- Only `wp_safe_redirect` is used, to local admin URLs.

### Path traversal / insecure file operations
- No file read/write operations exist in the plugin.

### Unsafe deserialization
- No `unserialize()` on untrusted input. Caches store only arrays/strings
  through WordPress transients (handled safely by core).

### SQL injection
- The single direct query (`STF_Cache::clear_all`) uses `$wpdb->prepare`
  with `$wpdb->esc_like`. The table name comes from WordPress core.
- **Verified by:** code inspection.

### Command execution
- None. `eval`, `exec`, `system`, `shell_exec`, `popen`, `proc_open` are
  absent (automated scan returned none).

### Unsafe shortcode handling
- All attributes pass through `shortcode_atts` then explicit normalization:
  channel regex, limit capped 1–50, layout whitelist, booleans coerced.
- **Verified by:** test `shortcode normalizes unsafe attributes`.

### XXE / malformed external XML
- Parsing uses `LIBXML_NONET` and `libxml_use_internal_errors`.
  External entities are not expanded.
- **Verified by:** test `parser rejects XXE entity expansion`.

### Unescaped output
- Every field that reaches the DOM is escaped at the point of output.

### Nonce misuse
- Nonces are action-specific and verified before state changes.

### AJAX / REST authorization
- The plugin exposes **no** AJAX or REST endpoints, eliminating that
  surface entirely. All admin actions use `admin-post.php` + nonces +
  capability checks.

---

## Result

All items on the required security checklist were reviewed and are either
mitigated by design or verified by automated tests. No outstanding issues.
