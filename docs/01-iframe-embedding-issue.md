# IFrame Embedding Issue: Coordonne.com

## Initial Request

Check if coordonne.com can be embedded in a website using iframes.

## Investigation

Used `curl` command to examine HTTP headers:

```bash
curl -I https://coordonne.com
```

## Response Analysis

### Status Code
- **HTTP/2 403** - Cloudflare bot protection blocking curl requests
- Indicates aggressive security measures in place

### Key Headers Blocking Embedding

#### 1. X-Frame-Options: SAMEORIGIN
```
x-frame-options: SAMEORIGIN
```
- **Impact**: Site can only be embedded in iframes on pages from the same domain (coordonne.com)
- **Result**: Blocks cross-origin embedding on any other domain

#### 2. Cross-Origin Resource Policy
```
cross-origin-resource-policy: same-origin
```
- **Impact**: Reinforces that resources can only be loaded from the same origin
- **Result**: Additional layer preventing cross-origin access

#### 3. Cross-Origin Embedder Policy
```
cross-origin-embedder-policy: require-corp
```
- **Impact**: Requires cross-origin resources to explicitly opt-in to being loaded
- **Result**: Further restricts embedding capabilities

### Additional Security Headers

```
cross-origin-opener-policy: same-origin
permissions-policy: accelerometer=(),browsing-topics=(),camera=()...
referrer-policy: same-origin
x-content-type-options: nosniff
```

## Conclusion

**Direct iframe embedding of coordonne.com is NOT possible** on external domains due to:

1. Security headers explicitly preventing cross-origin embedding
2. Cloudflare bot protection
3. Strict CORS policies

## Why Notion Works

Despite these restrictions, Notion successfully embeds the site by:

1. **Server-side fetching** - Notion's servers fetch content on the backend
2. **Bypassing browser restrictions** - X-Frame-Options only applies to client-side iframes
3. **Proper headers** - Notion's servers send legitimate browser headers that pass Cloudflare
4. **Proxy approach** - Notion acts as a middleman, not a direct iframe

## Alternative Approaches Needed

To embed coordonne.com on your own website, you'll need to implement a similar proxy-based solution rather than using a simple `<iframe>` tag.

---

**Date**: 2025-12-07
**Target Site**: https://coordonne.com
**Issue**: X-Frame-Options: SAMEORIGIN blocking cross-origin embedding
