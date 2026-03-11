# Troubleshooting Guide

## Quick Diagnostic Sequence

Run through these 5 steps before digging into specific issues:

**Step 1 — GCLID arrives in URL**
Visit landing page with `?gclid=TEST_123`. Check console:
```javascript
new URLSearchParams(location.search).get('gclid') // should return "TEST_123"
```

**Step 2 — Script captures to localStorage**
```javascript
JSON.parse(localStorage.getItem('gclid'))
// Expected: { value: "TEST_123", expiryDate: [future number] }
```

**Step 3 — Field exists on form page**
```javascript
document.querySelector('[name="YOUR_FIELD_NAME"]')
// Should return an HTMLInputElement, NOT null
```

**Step 4 — Field gets populated**
After navigating to the form page in the same session:
```javascript
document.querySelector('[name="YOUR_FIELD_NAME"]').value
// Should return "TEST_123"
```

**Step 5 — Submit and check CRM**
Submit a test form. The GCLID field on the new lead record must show `TEST_123`.

---

## Issue Reference

### GCLID blank in CRM
**Cause:** Field name in script ≠ `name` attribute on form (case-sensitive).

Fix:
```javascript
Array.from(document.querySelectorAll('input[type=hidden]'))
  .forEach(i => console.log(`name="${i.name}" id="${i.id}"`));
```
Compare output to your script's GCLID_FIELDS / FIELD_MAP. Must match exactly.

---

### GCLID present on landing page, blank on form page
**Cause:** localStorage doesn't persist across subdomains or different domains.

Examples that break:
- Landing: `www.company.com` → Form: `info.company.com` ❌
- Landing: `company.com` → Form: `company.com/contact` ✅

Fix: Ensure all pages are on the same domain. Or use URL parameter forwarding.

---

### Tag fires but field still blank
Possible causes:
1. **Form loads after script** — form is AJAX-loaded or in a popup
   - Fix: Universal and WordPress scripts use MutationObserver for this
2. **querySelector returned null** — field name mismatch
3. **Multiple forms** — wrong form being filled
   - Fix: `document.querySelector('form.contact-form [name="gclid"]')`

---

### Salesforce: GCLID on Lead but blank on Opportunity
**Cause:** Lead → Opportunity field mapping not configured.

Fix: Setup → Lead Field Mapping → map `GCLID__c` on Lead → `GCLID__c` on Opportunity.
Only affects new conversions — historical records can't be backfilled.

---

### Data Manager: 0 conversions imported
Check in order:
1. Are leads within 90 days of their ad click?
2. Is field history tracking enabled on Lead Status + Opportunity Stage?
3. Is the GCLID value a valid format (no spaces, no test values)?
4. Is connection status "Active"?
5. When did the last import run? Trigger manually if stale.

---

### Shopify: GCLID lost at checkout
Expected behavior — checkout.shopify.com is a different domain.
Solution: Install the Google & YouTube channel app for purchase conversions.

---

### HubSpot: URL pre-population not working
Only fires if user lands directly on the form page.
For multi-page journeys: deploy `scripts/hubspot.js` via GTM.

---

### Popup blocker prevents Salesforce Data Manager link
Fix: Disable browser popup blocker for `ads.google.com` before running the OAuth flow.

---

## Console Debug Kit

```javascript
// Full diagnostic — paste in console on any page
console.group('Ad Tracking Diagnostic');
// 1. URL params
['gclid','utm_source','utm_medium','utm_campaign'].forEach(p => {
  const v = new URLSearchParams(location.search).get(p);
  console.log((v?'✅':'○') + ' URL ' + p + ':', v||'not present');
});
// 2. localStorage (all namespaces)
['','_adt_','hs_','wp_','shp_'].forEach(ns => {
  const raw = localStorage.getItem(ns+'gclid');
  if (!raw) return;
  try {
    const d = JSON.parse(raw);
    const val = d?.v||d?.value;
    const exp = d?.exp||d?.expiryDate;
    console.log('💾 localStorage['+ns+'gclid]:', val, exp > Date.now() ? '(valid)' : '⚠ EXPIRED');
  } catch(e) { console.log('💾 localStorage['+ns+'gclid]:', raw); }
});
// 3. Form fields
Array.from(document.querySelectorAll('input[type=hidden]')).forEach(i => {
  if (/gclid|utm_/i.test(i.name||i.id))
    console.log('📋 Field name:"'+i.name+'" value:"'+(i.value||'(empty)')+'"');
});
console.groupEnd();
```
