# Vercel Web Analytics Setup Guide

This document describes the implementation of Vercel Web Analytics for the GUCCI fashion website.

## Overview

Vercel Web Analytics has been integrated into this project to track visitor behavior and page views. This guide explains what was done and what next steps are required to fully enable analytics.

## What Was Implemented

### 1. Analytics Script Added to HTML

The following script has been added to the `<head>` section of `index.html`:

```html
<!-- Vercel Web Analytics -->
<script>
    window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

This implementation is suitable for **plain HTML sites** and allows the project to track:
- ✅ Visitor count
- ✅ Page views
- ✅ User interactions
- ✅ Performance metrics

## Prerequisites Completed

- ✅ Analytics script added to HTML
- ⏳ Vercel account required (you need one)
- ⏳ Vercel project required (needs to be created)

## Next Steps to Enable Analytics

### Step 1: Enable Web Analytics in Vercel Dashboard
1. Go to the [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your GUCCI project
3. Click the **Analytics** tab
4. Click **Enable** from the dialog

> **Note:** Enabling Web Analytics will add new routes (scoped at `/_vercel/insights/*`) after your next deployment.

### Step 2: Deploy Your App to Vercel

Deploy the updated app using the Vercel CLI or by connecting your Git repository:

```bash
# Using Vercel CLI
vercel deploy
```

Or connect your GitHub/GitLab repository to Vercel for automatic deployments.

### Step 3: Verify Analytics Are Working

After deployment:
1. Visit your deployed site at `https://gucci-six.vercel.app/`
2. Open your browser's Developer Tools (F12 or Cmd+Option+I)
3. Go to the **Network** tab
4. Look for a request to `/_vercel/insights/view` when you load any page
5. This confirms analytics are tracking correctly

### Step 4: View Your Data in Dashboard

Once your site has received some visitor traffic:
1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your GUCCI project
3. Click the **Analytics** tab
4. After a few days of visitors, you'll see analytics panels with data about:
   - Visitor count
   - Page views
   - Geographic distribution
   - Device information
   - Browser information

## Important Notes

### For Plain HTML Implementation
- ✅ **No additional packages needed** - the script works directly in plain HTML
- ⚠️ **No route support** - route detection is not available with this implementation
- ✅ **Automatic page tracking** - page views are tracked automatically

### Privacy & Compliance
Vercel Web Analytics respects user privacy and complies with major data protection standards including GDPR and CCPA. See [Privacy and Compliance Documentation](https://vercel.com/docs/analytics/privacy-policy) for more information.

## Technical Details

### How It Works

1. **Script Initialization**: The `window.va` function is created as a queue that collects analytics events
2. **Deferred Loading**: The `/_vercel/insights/script.js` script loads after the page is rendered (using `defer` attribute)
3. **Event Tracking**: The script automatically tracks page views and sends data to Vercel's servers

### Network Request

When analytics are working, you should see a Network request similar to:
- **URL**: `/_vercel/insights/view`
- **Method**: POST or GET
- **Status**: 200 or 204 (No Content)

## Troubleshooting

If analytics are not working:

1. **Check Deployment**: Ensure the site is deployed to Vercel, not just running locally
2. **Verify Script**: Open DevTools Network tab and look for `/_vercel/insights/view` request
3. **Check Analytics Tab**: Confirm you've enabled analytics in the Vercel Dashboard
4. **Wait for Data**: It may take a few hours for data to appear in the dashboard
5. **Check Browser Console**: Look for any errors related to analytics scripts

## Further Reading

- [Getting Started with Vercel Web Analytics](https://vercel.com/docs/analytics)
- [Learn more about the @vercel/analytics package](https://vercel.com/docs/analytics/package)
- [Custom Events Documentation](https://vercel.com/docs/analytics/custom-events)
- [Filtering Data](https://vercel.com/docs/analytics/filtering)
- [Limits and Pricing](https://vercel.com/docs/analytics/limits-and-pricing)
- [Troubleshooting Guide](https://vercel.com/docs/analytics/troubleshooting)

## Questions or Issues?

For more information or troubleshooting, refer to:
- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Support](https://vercel.com/support)
- [Vercel Community](https://github.com/vercel/next.js/discussions)
