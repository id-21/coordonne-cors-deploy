# Option 2 Implementation Guide: Self-Hosted CORS Proxy for Wix

## Overview

Complete guide to implementing a self-hosted CORS proxy to embed coordonne.com on your Wix website.

**Total Time**: 30-45 minutes
**Technical Level**: Beginner-Intermediate
**Cost**: Free (using free tiers)

---

## Why Option 2 for Wix?

### Perfect Match
- **No backend required** - Wix doesn't allow custom server code
- **Serverless hosting** - Deploy proxy on external platform
- **Simple integration** - Just add iframe code to Wix
- **Quick setup** - Under 1 hour from start to finish

### How It Works
```
Your Wix Site → Self-Hosted Proxy → Coordonne.com
     ↓                   ↓                  ↓
  (iframe)      (strips headers)    (actual content)
```

---

## Stage 1: Deploy Your Proxy Server

**Time**: 15-20 minutes

### Option A: Deploy to Vercel (Recommended)

#### Prerequisites
- GitHub account (free)
- Vercel account (free) - [vercel.com](https://vercel.com)

#### Steps

1. **Fork CORS Anywhere Repository**
   - Go to: [https://github.com/Rob--W/cors-anywhere](https://github.com/Rob--W/cors-anywhere)
   - Click "Fork" button (top right)
   - Fork to your GitHub account

2. **Connect Vercel to GitHub**
   - Sign up/login to [vercel.com](https://vercel.com)
   - Click "Add New" → "Project"
   - Connect your GitHub account
   - Grant Vercel access to repositories

3. **Deploy the Proxy**
   - Select your forked `cors-anywhere` repository
   - Click "Import"
   - Keep default settings
   - Click "Deploy"
   - Wait 1-2 minutes for deployment

4. **Get Your Proxy URL**
   - Vercel provides URL like: `https://cors-anywhere-xyz.vercel.app`
   - Copy this URL - you'll need it later
   - Test it: Visit `https://your-proxy.vercel.app/https://coordonne.com`

#### Vercel Limits (Free Tier)
- 100GB bandwidth/month
- Unlimited requests
- More than enough for testing and small sites

---

### Option B: Deploy to Cloudflare Workers (Alternative)

#### Prerequisites
- Cloudflare account (free) - [cloudflare.com](https://cloudflare.com)

#### Steps

1. **Access Cloudflare Workers**
   - Login to Cloudflare dashboard
   - Go to "Workers & Pages"
   - Click "Create Application" → "Create Worker"

2. **Deploy CORSflare**
   - Visit: [CORSflare GitHub](https://github.com/Zibri/cloudflare-cors-anywhere)
   - Copy the worker code from repository
   - Paste into Cloudflare Worker editor
   - Click "Save and Deploy"

3. **Get Your Worker URL**
   - URL format: `https://your-worker.your-subdomain.workers.dev`
   - Test: `https://your-worker.workers.dev/?https://coordonne.com`

#### Cloudflare Limits (Free Tier)
- 100,000 requests/day
- Excellent performance
- Global CDN

---

### Option C: Quick Test with Public Proxy

**For testing only** - Not recommended for production

Use existing public proxy:
```
https://corsproxy.io/?https://coordonne.com
```

**Warning**: Public proxies can:
- Shut down without notice
- Have strict rate limits
- See all your traffic
- Be blocked by target sites

---

## Stage 2: Configure Your Proxy

**Time**: 5 minutes

### Security Configuration

#### For CORS Anywhere (Vercel)

Create/edit `server.js` or config file:

```javascript
var cors_proxy = require('cors-anywhere');

cors_proxy.createServer({
    // Whitelist your Wix domain
    originWhitelist: [
        'https://yoursite.wixsite.com',
        'https://www.yourdomain.com'  // If you have custom domain
    ],

    // Require origin header
    requireHeader: ['origin'],

    // Remove these headers from response
    removeHeaders: [
        'x-frame-options',
        'content-security-policy',
        'cross-origin-embedder-policy',
        'cross-origin-resource-policy'
    ],

    // Rate limiting (optional)
    redirectSameOrigin: true,

    // Headers to strip
    httpProxyOptions: {
        xfwd: false
    }
}).listen(process.env.PORT || 8080);
```

Commit changes to GitHub, Vercel auto-deploys.

#### For CORSflare (Cloudflare Workers)

Add CORS headers in worker code:

```javascript
const ALLOWED_ORIGINS = [
    'https://yoursite.wixsite.com',
    'https://www.yourdomain.com'
];

addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request))
});

async function handleRequest(request) {
    const origin = request.headers.get('Origin');

    // Check if origin is allowed
    if (!ALLOWED_ORIGINS.includes(origin)) {
        return new Response('Forbidden', { status: 403 });
    }

    // Proxy logic here...
}
```

---

## Stage 3: Embed in Your Wix Site

**Time**: 10 minutes

### Method 1: HTML iFrame Element (Simplest)

1. **In Wix Editor**
   - Click "Add" (+) button
   - Go to "Embed" section
   - Select "HTML iframe"

2. **Add Code**
   ```html
   <iframe
     src="https://your-proxy.vercel.app/https://coordonne.com/collections/artisan-by-bodo-sperlein"
     width="100%"
     height="800px"
     frameborder="0"
     style="border: none; overflow: hidden;"
     sandbox="allow-scripts allow-same-origin allow-popups"
     loading="lazy"
   ></iframe>
   ```

3. **Customize**
   - Adjust `height` to fit content
   - Change target URL as needed
   - Modify `sandbox` attributes based on needs

#### Sandbox Attributes Explained
- `allow-scripts` - Allow JavaScript execution
- `allow-same-origin` - Allow same-origin access
- `allow-popups` - Allow popups (for links)
- `allow-forms` - Allow form submission (add if needed)

---

### Method 2: Wix Velo (Custom Element)

If you need dynamic behavior:

1. **Enable Wix Velo**
   - In Wix Editor, enable "Dev Mode"
   - This activates Wix Velo (their coding platform)

2. **Add HTML Element**
   - Add → Embed → Custom Element
   - Give it ID: `customIframe`

3. **Add Code to Page**
   - Open Page Code editor
   - Add this code:

   ```javascript
   import wixWindow from 'wix-window';

   $w.onReady(function () {
       const proxyUrl = 'https://your-proxy.vercel.app';
       const targetUrl = 'https://coordonne.com/collections/artisan-by-bodo-sperlein';

       // Set iframe source
       $w('#customIframe').src = `${proxyUrl}/${targetUrl}`;

       // Optional: Adjust height dynamically
       $w('#customIframe').height = wixWindow.viewMode === 'Mobile' ? 600 : 800;
   });
   ```

4. **Add Loading State**
   ```javascript
   $w.onReady(function () {
       // Show loading spinner
       $w('#loadingSpinner').show();
       $w('#customIframe').hide();

       const proxyUrl = 'https://your-proxy.vercel.app';
       const targetUrl = 'https://coordonne.com/collections/artisan-by-bodo-sperlein';

       $w('#customIframe').src = `${proxyUrl}/${targetUrl}`;

       // Hide loading when iframe loads
       $w('#customIframe').onLoad(() => {
           $w('#loadingSpinner').hide();
           $w('#customIframe').show();
       });
   });
   ```

---

### Method 3: Custom HTML Embed with Loading

Add via Wix HTML component:

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid #3498db;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .iframe-container {
            position: relative;
            width: 100%;
            height: 800px;
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
    </style>
</head>
<body>
    <div class="iframe-container">
        <div class="loader" id="loader"></div>
        <iframe
            id="contentFrame"
            src="https://your-proxy.vercel.app/https://coordonne.com"
            onload="document.getElementById('loader').style.display='none';"
            sandbox="allow-scripts allow-same-origin allow-popups"
        ></iframe>
    </div>
</body>
</html>
```

---

## Stage 4: Test & Troubleshoot

**Time**: 10 minutes

### Testing Checklist

- [ ] **Proxy URL works directly**
  - Visit: `https://your-proxy.vercel.app/https://coordonne.com`
  - Should show Coordonne website

- [ ] **Embedded content loads in Wix preview**
  - Click "Preview" in Wix Editor
  - Check if content appears

- [ ] **No console errors**
  - Open browser DevTools (F12)
  - Check Console tab for errors

- [ ] **Content is interactive**
  - Test clicking links
  - Check if images load

- [ ] **Mobile responsive**
  - Test on Wix mobile preview
  - Adjust height if needed

- [ ] **Loading speed acceptable**
  - Should load within 3-5 seconds

- [ ] **HTTPS secure**
  - Ensure proxy URL is HTTPS
  - Check for mixed content warnings

---

### Common Issues & Solutions

#### Issue 1: Blank iFrame

**Symptoms**: iFrame appears but shows nothing

**Solutions**:
1. Check browser console for errors
2. Verify proxy URL works directly in browser
3. Check if Wix is blocking the proxy domain
4. Try different sandbox attributes

**Debug code**:
```javascript
$w('#customIframe').onLoad(() => {
    console.log('iFrame loaded successfully');
});

$w('#customIframe').onError((error) => {
    console.error('iFrame error:', error);
});
```

---

#### Issue 2: Mixed Content Warning

**Symptoms**: Console shows "Mixed Content" error

**Cause**: Proxy URL using HTTP instead of HTTPS

**Solution**:
- Ensure proxy URL starts with `https://`
- Vercel and Cloudflare provide HTTPS by default

---

#### Issue 3: CORS Error

**Symptoms**: "Access to fetch... has been blocked by CORS policy"

**Cause**: Proxy not properly configured or origin not whitelisted

**Solution**:
1. Check proxy configuration
2. Add your Wix domain to `originWhitelist`
3. Ensure origin headers are being sent
4. Redeploy proxy after config changes

---

#### Issue 4: Slow Loading

**Symptoms**: Takes >10 seconds to load

**Causes**:
- Coordonne.com is slow
- Proxy has cold start (serverless)
- Too many resources loading

**Solutions**:
1. Add loading spinner (user experience)
2. Use `loading="lazy"` attribute
3. Consider caching strategy
4. Optimize iframe height to reduce reflows

**Loading optimization**:
```html
<iframe
    src="your-url-here"
    loading="lazy"
    importance="low"
></iframe>
```

---

#### Issue 5: Cloudflare Blocking Proxy

**Symptoms**: 403 Forbidden from Coordonne

**Cause**: Coordonne's Cloudflare detecting proxy

**Solutions**:
1. Add realistic User-Agent headers in proxy
2. Respect rate limits
3. Consider if embedding violates their ToS

**Proxy configuration** (for CORS Anywhere):
```javascript
httpProxyOptions: {
    headers: {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
    }
}
```

---

#### Issue 6: Sandbox Restrictions

**Symptoms**: Features not working (forms, links, etc.)

**Cause**: Too restrictive sandbox attributes

**Solution**: Add necessary sandbox permissions

```html
<!-- Minimal restrictions -->
<iframe sandbox="allow-scripts allow-same-origin allow-popups allow-forms allow-modals"></iframe>

<!-- If still issues, try without sandbox (less secure) -->
<iframe></iframe>
```

---

## Performance Optimization

### 1. Caching Strategy

Add caching headers in proxy:

```javascript
// Cache responses for 1 hour
response.headers['Cache-Control'] = 'public, max-age=3600';
```

### 2. Lazy Loading

Only load iframe when user scrolls to it:

```javascript
$w.onReady(function () {
    $w('#customIframe').onViewportEnter(() => {
        if (!$w('#customIframe').src) {
            $w('#customIframe').src = 'https://your-proxy.vercel.app/https://coordonne.com';
        }
    });
});
```

### 3. Preconnect

Speed up DNS lookup:

```html
<link rel="preconnect" href="https://your-proxy.vercel.app">
<link rel="dns-prefetch" href="https://coordonne.com">
```

---

## Security Best Practices

### 1. Whitelist Your Domain

**Critical**: Always restrict proxy to your domain only

```javascript
originWhitelist: ['https://yoursite.wixsite.com']
```

### 2. Rate Limiting

Prevent abuse:

```javascript
// Example rate limit config
rateLimit: {
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // limit each IP to 100 requests per windowMs
}
```

### 3. Monitor Usage

Check Vercel/Cloudflare analytics:
- Track bandwidth usage
- Monitor error rates
- Watch for abuse patterns

### 4. Environment Variables

Store sensitive config in environment variables (Vercel):

```javascript
const ALLOWED_ORIGINS = process.env.ALLOWED_ORIGINS.split(',');
```

Set in Vercel dashboard: Settings → Environment Variables

---

## Cost & Limits

### Vercel Free Tier
- **Bandwidth**: 100GB/month
- **Builds**: 6,000 minutes/month
- **Serverless Function Execution**: 100GB-hours
- **Perfect for**: Small to medium websites

**When you'll hit limits**:
- ~10,000 page views/month (assuming 10MB per load)
- Upgrade to Pro: $20/month for 1TB bandwidth

### Cloudflare Workers Free Tier
- **Requests**: 100,000/day
- **CPU Time**: 10ms per request
- **Perfect for**: High-traffic sites with light processing

**When you'll hit limits**:
- ~3 million requests/month
- Upgrade to Paid: $5/month + $0.50 per million requests

---

## Maintenance & Monitoring

### Weekly Checks
- [ ] Verify proxy still works
- [ ] Check Vercel/Cloudflare dashboard for errors
- [ ] Monitor bandwidth usage

### Monthly Review
- [ ] Review analytics and usage patterns
- [ ] Update dependencies (if any)
- [ ] Check for security updates

### Update Procedure
1. Make changes in GitHub repo
2. Vercel auto-deploys (or manually deploy in Cloudflare)
3. Test in Wix preview
4. Publish Wix site

---

## Complete Example: Production-Ready Setup

### 1. Vercel Deployment with Security

**server.js**:
```javascript
const cors_proxy = require('cors-anywhere');

// Environment variables
const PORT = process.env.PORT || 8080;
const ALLOWED_ORIGINS = (process.env.ALLOWED_ORIGINS || '').split(',');

cors_proxy.createServer({
    originWhitelist: ALLOWED_ORIGINS,
    requireHeader: ['origin'],
    removeHeaders: [
        'x-frame-options',
        'content-security-policy',
        'cross-origin-embedder-policy',
        'cross-origin-resource-policy'
    ],
    httpProxyOptions: {
        xfwd: false
    }
}).listen(PORT, () => {
    console.log(`CORS Anywhere running on port ${PORT}`);
});
```

### 2. Wix Implementation with Loading State

```javascript
import wixWindow from 'wix-window';

const PROXY_URL = 'https://your-proxy.vercel.app';
const TARGET_URL = 'https://coordonne.com/collections/artisan-by-bodo-sperlein';

$w.onReady(function () {
    // Initial state
    $w('#loadingSpinner').show();
    $w('#errorMessage').hide();
    $w('#customIframe').hide();

    // Set responsive height
    const height = wixWindow.viewMode === 'Mobile' ? 600 : 800;
    $w('#customIframe').height = height;

    // Load iframe
    $w('#customIframe').src = `${PROXY_URL}/${TARGET_URL}`;

    // Handle load
    $w('#customIframe').onLoad(() => {
        $w('#loadingSpinner').hide();
        $w('#customIframe').show();
    });

    // Handle error
    $w('#customIframe').onError((error) => {
        console.error('Failed to load:', error);
        $w('#loadingSpinner').hide();
        $w('#errorMessage').show();
    });

    // Timeout fallback (10 seconds)
    setTimeout(() => {
        if ($w('#loadingSpinner').shown) {
            $w('#loadingSpinner').hide();
            $w('#errorMessage').show();
        }
    }, 10000);
});
```

---

## Next Steps

### After Successful Implementation

1. **Monitor performance**
   - Use Vercel Analytics
   - Track user engagement with embedded content

2. **Consider alternatives**
   - Reach out to Coordonne for official embed widget
   - Ask if they have an API

3. **Legal compliance**
   - Review Coordonne's Terms of Service
   - Ensure your usage is permitted

4. **User experience**
   - Gather feedback on loading times
   - Test on different devices/browsers

---

## Support Resources

### Documentation
- [CORS Anywhere GitHub](https://github.com/Rob--W/cors-anywhere)
- [Vercel Documentation](https://vercel.com/docs)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Wix Velo Reference](https://www.wix.com/velo/reference/api-overview)

### Troubleshooting
- Vercel Community: [vercel.com/support](https://vercel.com/support)
- Wix Forum: [wix.com/forum](https://www.wix.com/forum)
- Stack Overflow: Tag with `cors`, `vercel`, `wix`

---

## Summary

**Option 2 is the ideal solution for Wix** because:
- No backend management required
- Quick 30-minute setup
- Free tier sufficient for most use cases
- Production-ready with minimal configuration
- Easy to maintain and update

**Your proxy URL will look like**:
```
https://your-proxy.vercel.app/https://coordonne.com
```

**Your Wix embed code**:
```html
<iframe src="https://your-proxy.vercel.app/https://coordonne.com" width="100%" height="800px"></iframe>
```

---

**Ready to implement?** Start with Stage 1 and you'll be embedding Coordonne on your Wix site in under an hour!

---

**Date**: 2025-12-07
**Option**: 2 - Self-Hosted CORS Proxy
**Platform**: Wix + Vercel/Cloudflare
**Target**: https://coordonne.com
