# Atee’s Enterprise Website

Static, responsive website for **Atee’s Enterprise** (Health & Medical Equipment and Contact Adhesive Glue supply in Ghana), hosted on GitHub Pages.

## Structure

- `index.html` — Single-file markup, design tokens, styles, product data, quote form, and assistant widget.
- `images/` — Optimized unbranded studio photographs for both divisions and all 8 sample products (~395 KB total).
- `.nojekyll` — Disables Jekyll processing for fast static GitHub Pages serving.

## Customizing

Search `index.html` for `CUSTOMIZE` to update:

1. **Phone / WhatsApp number & hours:** `SITE_CONFIG` in the inline `<script>`.
2. **Products, SKUs, prices & photos:** `PRODUCTS` array in the inline `<script>` (replace any file in `images/` or change `imageUrl`).
3. **Shop address & email:** `#contact-address`, `#contact-email`, and the matching footer line.
