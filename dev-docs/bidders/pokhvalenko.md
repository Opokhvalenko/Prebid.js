---
layout: bidder
title: pokhvalenko
description: Pokhvalenko Bidder Adapter (demo)
biddercode: pokhvalenko
tcfeu_supported: false
usp_supported: true
coppa_supported: false
schain_supported: false
dchain_supported: false
media_types: banner
pbjs: true
pbs: false
multiformat_supported: will-bid-on-one
ortb_blocking_supported: false
sidebarType: 1
---

### Note
Demo adapter built during a Prebid.js internship. The endpoint `https://prebid.pokhvalenko.ua/auction` is a placeholder: there is no live server and no real demand behind it.

### Consent
GDPR (`gdprConsent`) and US Privacy (`uspConsent`) data are forwarded to the endpoint as received. The adapter has no GVL id and does not support GPP, schain or Topics.

### Bid Params
| Name | Scope | Description | Example | Type |
|---|---|---|---|---|
| `aid` | required | Account / placement id | `350975` | number |

### Test Ad Unit
```js
{
  code: 'ad-top',
  mediaTypes: { banner: { sizes: [[300,250],[300,600]] } },
  bids: [{ bidder: 'pokhvalenko', params: { aid: 350975 } }]
}
```
