# Overview

**Module Name**: Pokhvalenko Bidder Adapter
**Module Type**: Bidder Adapter
**Maintainer**: [Opokhvalenko](https://github.com/Opokhvalenko) on GitHub

# Description

Demo banner-only bidder adapter built during a Prebid.js internship.
It sends one POST request with all valid bids to `https://prebid.pokhvalenko.ua/auction`
and maps the JSON response to Prebid bids. The endpoint is a placeholder:
there is no live server and no real demand behind it.

- Media types: banner
- Required param: `aid` (number)
- GDPR and US Privacy data are forwarded as received; no GVL id, no GPP, schain or Topics support
- Unit tests: `test/spec/modules/pokhvalenkoBidAdapter_spec.js`

# Test Parameters
```js
var adUnits = [
  {
    code: 'ad-top',
    mediaTypes: {
      banner: {
        sizes: [[300, 250], [300, 600]]
      }
    },
    bids: [{
      bidder: 'pokhvalenko',
      params: {
        aid: 350975
      }
    }]
  }
];
```
