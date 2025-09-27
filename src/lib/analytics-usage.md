# Google Analytics Integration Guide

## Overview
Your website now has Google Analytics (G-T1724B90H7) fully integrated with automatic page view tracking and custom event tracking capabilities.

## What's Already Set Up

### 1. Automatic Page View Tracking
- Page views are automatically tracked when users navigate between routes
- No additional setup required

### 2. Custom Hook (`useGoogleAnalytics`)
Located in `src/hooks/use-google-analytics.ts`
- Automatically tracks page views on route changes
- Provides `trackEvent` and `trackConversion` functions

### 3. Analytics Utility Functions
Located in `src/lib/analytics.ts`
- `trackPageView(pageName, pagePath?)` - Track custom page views
- `trackEvent(eventName, parameters?)` - Track custom events
- `trackFormSubmission(formName, success?)` - Track form submissions
- `trackButtonClick(buttonName, location?)` - Track button clicks
- `trackExternalLink(url, linkText?)` - Track external link clicks
- `trackScrollDepth(depth)` - Track scroll depth
- `trackTimeOnPage(timeInSeconds, pageName?)` - Track time on page

## How to Use

### Basic Event Tracking
```typescript
import { trackButtonClick, trackEvent } from '@/lib/analytics';

// Track button clicks
const handleClick = () => {
  trackButtonClick('contact_form_submit', 'contact_page');
  // Your button logic here
};

// Track custom events
const handleCustomAction = () => {
  trackEvent('video_play', {
    video_title: 'Investment Guide',
    video_duration: 120
  });
};
```

### Form Tracking
```typescript
import { trackFormSubmission } from '@/lib/analytics';

const handleFormSubmit = async (formData) => {
  try {
    // Your form submission logic
    await submitForm(formData);
    trackFormSubmission('contact_form', true);
  } catch (error) {
    trackFormSubmission('contact_form', false);
  }
};
```

### External Link Tracking
```typescript
import { trackExternalLink } from '@/lib/analytics';

const handleExternalClick = (url) => {
  trackExternalLink(url, 'Learn More Button');
  window.open(url, '_blank');
};
```

## Example Implementation
Check `src/components/Hero.tsx` for a real example of how analytics tracking is implemented.

## Testing Your Analytics
1. Open your website in a browser
2. Open Developer Tools (F12)
3. Go to the Network tab
4. Look for requests to `google-analytics.com` or `googletagmanager.com`
5. You can also check the Console for any analytics-related logs

## Google Analytics Dashboard
Visit [Google Analytics](https://analytics.google.com) to view your data. It may take a few hours for data to appear in the dashboard.

## Troubleshooting
- Make sure your Google Analytics tag (G-T1724B90H7) is correct
- Check browser console for any JavaScript errors
- Verify that the analytics script is loading in the Network tab
- Ensure you're not using ad blockers that might block analytics
