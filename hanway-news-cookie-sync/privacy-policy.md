# hanway_news cookie sync — Privacy Policy

Last updated: 14 October 2026

hanway_news cookie sync ("the extension") is a browser extension for Korean Air
employees. It reads your own signed-in session cookie for the Korean Air
community forum (`forum.koreanair.com`) and forwards it to **your own** Google
Apps Script Web App, so that your personal daily news-digest email can be
generated. This policy explains exactly what data the extension touches and
where it goes.

## The short version
* The extension has **no backend server of its own** and performs **no analytics
  or tracking**. The developer does **not** receive, store, or have access to any
  of your data.
* Your forum cookie is sent **only** to the Google Apps Script Web App that **you**
  configure (on `script.google.com`), over HTTPS.
* Your data is **never sold or shared** for advertising or any purpose unrelated
  to the extension's single function.

## What data the extension accesses, and why

### 1. Your forum session (cookies)

To let your digest job read the forum, the extension reads your existing
signed-in session cookies for `forum.koreanair.com` using the `chrome.cookies`
API. The forum is protected by Okta SSO with HttpOnly cookies, which a normal
page script cannot read — only the extension can. The cookie value is sent
**only** to the Apps Script Web App URL that you enter in the extension's
settings. It is **not** sent to the developer or to any other third party.

### 2. Your configuration (settings)

The extension stores, locally in the browser (`chrome.storage.sync`), the two
values you enter in Settings: your Apps Script Web App URL and a shared secret
used to authorize the upload. It also records the timestamp of the last
successful push (`chrome.storage.local`) to show status in the popup. These
values stay in your browser and are never sent to the developer.

### 3. The daily automatic push (alarms)

If left enabled, the extension schedules one background task per day that
repeats the same cookie push automatically, so you do not have to click the
button manually. No additional data is accessed for this; it reuses the same
cookie read and the same destination described in section 1.

## Where the cookie goes

The cookie is transmitted over HTTPS to the Google Apps Script endpoint you
configure:
* `https://script.google.com/...` (and Google's `script.googleusercontent.com`,
  which serves the endpoint's response).

That endpoint is your own Apps Script project, under your own Google account and
control. The extension sends the cookie nowhere else.

## Data storage and retention

The only data stored on your device (via the browser's extension storage) is
your Web App URL, your shared secret, and the last-push timestamp. This data
never leaves your browser except as described above, and it is removed when you
uninstall the extension or clear its storage. The cookie itself is not retained
by the extension beyond the moment it is sent; it is held by your own Apps
Script (which you control) and overwritten on each push.

## Data we do *not* collect

The extension does not collect or transmit your browsing history, page content,
keystrokes, mouse activity, device location, health data, financial or payment
data, or personal communications. It accesses cookies only for
`forum.koreanair.com` — no other site's cookies are read.

## Third-party services

Requests made to provide the feature above are subject to the privacy policies
of those services:
* Korean Air community forum (`forum.koreanair.com`)
* Google Apps Script / Google Cloud — [https://policies.google.com/privacy][1]

## Changes to this policy

If this policy changes, the "Last updated" date above will be revised.

## Contact

Questions about this policy or the extension's data handling can be sent to
Ankylos at ankylos.bernie@gmail.com.

[1]: https://policies.google.com/privacy
