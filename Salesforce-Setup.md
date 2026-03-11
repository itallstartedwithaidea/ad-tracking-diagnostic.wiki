# Salesforce Setup Guide

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Google Ads Admin access | |
| Auto-tagging enabled | Ads → Settings → Account Settings → Auto-tagging |
| Salesforce Admin / custom field rights | |
| Dedicated Salesforce login for integration | Don't use a shared admin |
| Production org | **Sandbox not supported** |
| API access | Setup → Company Settings → API |

---

## Step 1 — GCLID Field on Lead

1. Setup → Object Manager → **Lead** → Fields & Relationships → **New**
2. Type: **Text**, Length: **255**, Field Label: `GCLID`, Field Name: `GCLID`
3. Set read-only for all profiles
4. Save (API name becomes `GCLID__c`)

## Step 2 — GCLID Field on Opportunity

Repeat Step 1 on the **Opportunity** object.

## Step 3 — Map Lead → Opportunity

**Critical:** Without this, GCLID on the Lead will not carry over when it converts to an Opportunity.

1. Setup → **Lead Field Mapping**
2. Find Lead `GCLID__c` in left column → map to Opportunity `GCLID__c`
3. Save

## Step 4 — Field History Tracking

1. Object Manager → Lead → **Set History Tracking** → enable **Lead Status**
2. Object Manager → Opportunity → **Set History Tracking** → enable **Stage**

Data Manager detects conversions from these field changes.

## Step 5 — Deploy GTM Script

See [GTM Deployment](GTM-Deployment). Find your field names first:
```javascript
// Console on your form page
Array.from(document.querySelectorAll('input[type=hidden]'))
  .forEach(i => console.log('name:', i.name, 'id:', i.id));
```

Update `GCLID_FIELDS` in `scripts/salesforce.js`.

## Step 6 — Link in Google Ads Data Manager

1. Google Ads → **Tools** → **Data Manager** → From Google → Salesforce
2. Click **Details** → **Link Salesforce** → **Salesforce Direct Linking**
3. Login popup appears (disable popup blocker first)
4. Log in with dedicated Salesforce credentials → **Allow**
5. Select object: **Lead** → configure field mapping → Save
6. **Repeat for Opportunity** (separate connection)

---

## The Marketo Problem

Standard Google script uses `getElementById()` — fails silently on Marketo because Marketo hidden fields have **no id attribute**, only `name`.

```javascript
// ❌ Standard script — fails on Marketo
document.getElementById('GCLID__c')

// ✅ This repo's fix
document.querySelector('[name="Gclid__c"]')
```

Confirmed working on Marketo formid 4237, fields `Gclid__c` and `btURLGclid`.

---

## Key Limits

| Limit | Detail |
|-------|--------|
| 90-day cutoff | Conversions >90 days after ad click permanently rejected |
| 4–6 hour delay | After creating conversion action |
| 14-day lookback | First-ever import only |
| No auto-retry | Check Data Manager regularly |
| 1 object/connection | Lead and Opportunity each need their own |
| Production only | Sandbox not supported |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| GCLID blank in Lead | Field name in script ≠ form field `name` attr (case-sensitive) |
| GCLID blank in Opp | Lead→Opp field mapping not set up (Step 3) |
| 0 conversions imported | Check 90-day window, field history tracking, GCLID format |
| Sandbox not supported error | Must use production org |
| Popup blocked on linking | Disable popup blocker, retry |
