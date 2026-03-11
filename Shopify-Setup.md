# Shopify Setup Guide

## The Domain Problem

Shopify checkout is at `checkout.shopify.com` — a different domain from your store. localStorage **cannot cross domain boundaries**. This means:

- ✅ GCLID captured on `yourstore.com`
- ❌ Cannot read from `checkout.shopify.com`

## Solutions by Conversion Type

### Purchase Conversions (recommended)
**Install the Google & YouTube channel app** from the Shopify App Store.

This is Google's official Shopify integration. It:
- Installs the Google tag automatically
- Tracks purchase conversions natively
- Works with Enhanced Conversions
- No custom scripting required

### Lead Form Conversions (contact pages, newsletter signups on main domain)
Use `scripts/shopify.js` — captures and populates hidden fields on your main domain.

### Checkout URL Forwarding
The script rewrites cart and checkout links to append tracking params to the URL. Shopify's checkout can read these URL params, allowing some attribution even across the domain boundary.

---

## Deployment

### Option A — GTM (if installed on Shopify)
1. Add GTM container to `theme.liquid`
2. Deploy `scripts/shopify.js` via GTM → Custom HTML → All Page Views

### Option B — Direct theme.liquid
1. Online Store → Themes → Edit Code
2. Open `theme.liquid`
3. Paste the script before `</body>`

---

## Shopify + Google Ads — Full Checklist

- [ ] Google & YouTube channel app installed (purchase conversions)
- [ ] Auto-tagging enabled in Google Ads
- [ ] GTM container installed on theme (if using custom scripts)
- [ ] `scripts/shopify.js` deployed for lead form capture
- [ ] Test: visit `?gclid=TEST_123` → add to cart → confirm gclid in checkout URL

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| GCLID lost at checkout | Expected — use Google & YouTube app for purchase conversions |
| Cart links not updating | Check MutationObserver is firing — try direct theme.liquid deploy |
| Google & YouTube app not tracking | Verify auto-tagging is on in Google Ads |
