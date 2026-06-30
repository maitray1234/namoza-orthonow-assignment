# Namoza Developer Assignment - OrthoNow

This repository contains all three deliverables for the Developer - Position 1 assignment.

## Contents

- `task-01-gtm-event-schema.md` - Complete GTM/GA4 event schema, booking funnel tracking plan, dataLayer JSON snippets, and Google Ads conversion recommendation.
- `index.html` - Single-file HTML/CSS/vanilla JS landing page for the OrthoNow consultation campaign.
- `task-03-integration-design.md` - 300-400 word HubSpot, Karix WhatsApp, and Google Ads integration architecture.
- `pagespeed-screenshot-needed.md` - Checklist for capturing the required PageSpeed Insights screenshot after deployment.

## How to run the landing page

Open `index.html` directly in any browser. No server, build step, or package installation is required.

To verify the GTM event:

1. Open browser DevTools.
2. Run `window.dataLayer = window.dataLayer || []` if needed.
3. Fill the Name and Phone fields.
4. Submit the form.
5. Run `window.dataLayer` in the console and confirm the latest event is `consultation_form_submitted`.

## Submission Notes

The PageSpeed Insights screenshot must be generated from the deployed public URL, because PageSpeed cannot test a local `file://` page. The page has been kept dependency-free and lightweight to support a 90+ mobile score.
