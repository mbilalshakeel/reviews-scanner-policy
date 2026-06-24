# Privacy Policy — Reviews Scanner

**Last updated:** June 2026

## Overview

Reviews Scanner ("the Extension") is a browser extension that helps users identify
potentially fake or manipulated reviews on websites they visit. This policy explains
what data the Extension accesses and how it is used.

## What the Extension Does

The Extension scans the text content of web pages you visit to detect review-like
content (star ratings, review text, reviewer names) and analyzes that text using
on-device rules to estimate whether each review looks genuine or fake. It then
displays a badge next to each detected review.

## Data We Access

- **Page content:** The Extension reads visible text on the web pages you open, in
  order to detect and analyze reviews. This happens only on your device.
- **Extension settings:** Whether the Extension is turned on/off, and the result of
  your most recent scan, are stored locally using the browser's storage API.

## Data We Do NOT Collect

- We do not collect, transmit, or store your browsing history.
- We do not send page content to any external server. All analysis happens locally
  in your browser.
- We do not collect personally identifiable information (name, email, IP address).
- We do not use cookies or third-party trackers.
- We do not sell or share any data with third parties, because no data leaves your device.

## Permissions Explained

| Permission | Why it's needed |
|---|---|
| `storage` | To remember your on/off preference and the last scan result, locally on your device. |
| `activeTab` | To allow the popup to trigger a rescan of the page you're currently viewing. |
| `scripting` | To inject the review-scanning logic into the page when you click "Rescan." |
| `host_permissions: <all_urls>` | The Extension works on any shopping or review website (Amazon, Daraz, Google Maps, etc.), not just a fixed list — so it needs permission to run on pages you choose to visit. It only reads page text for review detection; it does not track or log which sites you visit. |

## Contact

Questions about this policy can be sent to: **bilalshakeel.tech@gmail.com**
