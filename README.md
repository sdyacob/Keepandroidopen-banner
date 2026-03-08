# 🔓 Keep Android Open — Countdown Banner

A lightweight, embeddable countdown banner to raise awareness about Google's **Android Developer Verification** policy, which takes effect in **September 2026**.

---

## 📌 What Is This?

In August 2025, Google announced that from September 2026, only apps from **verified developers** will be installable on certified Android devices — including sideloaded apps. This threatens:

- Independent developers who share apps outside the Play Store
- Open-source app stores like **F-Droid**
- Consumer rights to install software freely on their own devices

This banner helps spread awareness by displaying a **live countdown** to the deadline on your website.

---

## 🚀 Quick Start

### Embed on Your Website (One Line)

```html
<!-- Keep Android Open countdown banner -->
<script src="https://keepandroidopen.org/banner/banner.js"></script>
```

Place this tag at the top of your `<body>` to display the banner on your site.

---

## 🛠️ Local Setup

### Prerequisites

- A modern web browser
- A local HTTP server (optional, for development)

### Run Locally

```bash
# Clone the repository
git clone https://github.com/keepandroidopen/keepandroidopen.github.io.git
cd keepandroidopen.github.io

# Install dependencies (Astro-based site)
npm install

# Start local dev server
npm run dev
# → Opens at http://localhost:4321/
```

---

## 📁 File Structure

```
keepandroidopen-banner/
├── keepandroidopen-banner.html   # Standalone banner preview & embed demo
├── README.md                     # This file
```

### Banner Features

| Feature | Description |
|---|---|
| Live Countdown | Ticks down to September 1, 2026 in real time |
| Scan Line Animation | Animated urgency effect |
| Dismiss Button | Users can close the banner |
| Take Action CTA | Links directly to keepandroidopen.org |
| One-line Embed | Copy-paste `<script>` tag for any website |
| Zero Dependencies | Pure HTML, CSS, and vanilla JS |
| No Tracking | No cookies, no user logging |

---

## ✊ How to Contribute

### 1. Oppose the Policy (Developers)
Do **not** sign up for Google's early access program or accept invitations to the Android Developer Console.

### 2. Spread Awareness
- Share [keepandroidopen.org](https://keepandroidopen.org) on social media
- Add this banner to your website or app
- Write blog posts and link to the campaign

### 3. Add the FreeDroidWarn Library to Your App
```gradle
// Add to your Android project
implementation 'io.github.woheller69:freedroidwarn:1.0'
```

### 4. Contact Regulators

**India:**
- Email the Competition Commission of India: [cci‑chairman@nic.in](mailto:cci-chairman@nic.in)
- Visit: [cci.gov.in](https://www.cci.gov.in/)

**European Union:**
- Email the Digital Markets Act team: [EC-DMA@ec.europa.eu](mailto:EC-DMA@ec.europa.eu)

**United States:**
- File a report: [DOJ Antitrust Report](https://www.justice.gov/atr/webform/submit-your-antitrust-report-online)
- File a complaint: [FTC Antitrust Complaints](https://www.ftc.gov/advice-guidance/competition-guidance/antitrust-complaint-intake)

### 5. Contribute to the Website
- Fork the repo on GitHub
- Add translations (human translations only — no AI-generated translations)
- Submit a Pull Request

---

## 🔗 Resources

| Resource | Link |
|---|---|
| Campaign Site | [keepandroidopen.org](https://keepandroidopen.org) |
| GitHub Repo | [github.com/keepandroidopen](https://github.com/keepandroidopen/keepandroidopen.github.io) |
| FreeDroidWarn Library | [github.com/woheller69/FreeDroidWarn](https://github.com/woheller69/FreeDroidWarn) |
| F-Droid (Alternative App Store) | [f-droid.org](https://f-droid.org) |
| Sign the Petition | [change.org petition](https://www.change.org/p/stop-google-from-limiting-apk-file-usage/) |
| Google's Official Policy Page | [developer.android.com/developer-verification](https://developer.android.com/developer-verification) |

---

## 📣 Follow the Campaign

- Mastodon: [@keepandroidopen@techhub.social](https://techhub.social/@keepandroidopen)
- BlueSky: [@keepandroidopen.bsky.social](https://bsky.app/profile/keepandroidopen.bsky.social)
- Twitter/X: [@AlteredDeal](https://x.com/AlteredDeal)
- LinkedIn: [keepandroidopen](https://linkedin.com/company/keepandroidopen)
- Email: [info@keepandroidopen.org](mailto:info@keepandroidopen.org)

---

## 📄 License

**Copyright: None.** This work is marked [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — free to use, share, and modify without restriction.

---

> *"It is only through developer acquiescence and capitulation that their takeover plan can possibly succeed."*
> — keepandroidopen.org
