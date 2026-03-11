# Console Debugging

Open browser DevTools (F12) → Console tab, then paste any of these snippets.

---

## Check everything at once
```javascript
// Universal diagnostic — run on any page
['gclid','utm_source','utm_medium','utm_campaign','utm_content','utm_term'].forEach(p => {
  const url = new URLSearchParams(location.search).get(p);
  const ls  = ['','_adt_','hs_','wp_','shp_'].reduce((acc,ns) => {
    if (acc) return acc;
    try { const d = JSON.parse(localStorage.getItem(ns+p)); return d?.v||d?.value||null; }
    catch(e) { return null; }
  }, null);
  console.log((url||ls?'✅':'❌'), p+':', url?`URL:${url}`:ls?`LS:${ls}`:'NOT FOUND');
});
```

## Find hidden form fields
```javascript
Array.from(document.querySelectorAll('input[type=hidden]'))
  .map(i => ({name:i.name||'(none)',id:i.id||'(none)',value:i.value||'(empty)'}))
  .forEach((i,n) => console.log('['+n+']', JSON.stringify(i)));
```

## Inject GCLID (all namespaces)
```javascript
const fake = 'TEST_' + Math.random().toString(36).substr(2,9).toUpperCase();
const exp  = Date.now() + 90*24*60*60*1000;
['','_adt_','hs_','wp_','shp_'].forEach(ns =>
  localStorage.setItem(ns+'gclid', JSON.stringify(ns===''?{value:fake,expiryDate:exp}:{v:fake,exp}))
);
console.log('Injected:', fake);
```

## Clear all tracking data
```javascript
const removed = Object.keys(localStorage)
  .filter(k => /gclid|utm_|_adt_|hs_|wp_|shp_|msclkid|fbclid/i.test(k));
removed.forEach(k => localStorage.removeItem(k));
console.log('Cleared', removed.length, 'keys:', removed);
```

## Check if GTM is loaded
```javascript
console.log('GTM:', !!window.google_tag_manager ? Object.keys(window.google_tag_manager) : 'NOT found');
console.log('dataLayer length:', (window.dataLayer||[]).length);
```

## Check HubSpot form state
```javascript
// After HubSpot form renders
window.addEventListener('message', e => {
  if (e.data?.type === 'hsFormCallback')
    console.log('HubSpot form event:', e.data.eventName, e.data);
});
```

## Shopify debug
```javascript
console.log('Shopify:', window.Shopify?.shop);
const checkoutLinks = document.querySelectorAll('a[href*="/checkout"], a[href*="/cart"]');
checkoutLinks.forEach(a => console.log('Checkout link:', a.href));
```
