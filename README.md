# Xgo Network Triage Helper v1000.0

Original defensive, educational app to help you triage your **own** home network problems: pick a symptom, work a guided checklist, log ping numbers you type in yourself, check IP/subnet details with a calculator, look up common ports in a plain-English glossary, keep incident notes, export a report for your ISP, and test yourself with a short quiz.

## How to use — step by step
1. Open `index.html` (preview link first — nothing goes live until moelzy approves).
2. In Triage, pick the symptom that fits: no internet, slow, drops, one device, or DNS/sites will not load. Work its guided checklist top to bottom, one change at a time, ticking steps as you go. The restart-order, Wi-Fi channel/interference and DNS cards explain the why in plain words.
3. In Ping, type ping times from a tool you already trust (write `timeout` for lost replies) to see average, median, jitter and loss with a plain-English reading.
4. In IP help, enter an IPv4 address with CIDR (e.g. `192.168.1.10/24`) to see private/public range, netmask, network/broadcast and usable hosts.
5. In Ports, search the defensive glossary by number, name or keyword before changing any router setting.
6. In Notes, record title, timing, devices, lights/error wording and what you tried; export the report as `.txt` or JSON, or copy it for your ISP.
7. In Quiz, answer eight network-basics questions and check your score.

## Honest limits
- This app does **not** scan, probe, ping or capture packets, and it does not parse PCAP files. No hacking, no password guessing, no bypassing anything — defensive and educational only, for your own network.
- Manual entry only: ping numbers, addresses and notes are typed by you. Calculators and statistics run locally on those numbers.
- No cloud, no account, no tracking, no external links, scripts or network calls in the page. Entries stay in localStorage on this device/browser; clearing browser/site data can delete them, so export a report to keep a copy. Do not put passwords in your notes.
- It cannot diagnose line faults, ISP outages or faulty hardware. If the checklist points outside your home, contact your ISP or a qualified professional and give them your exported report.
- Single-file app, phone-first, left scrolling spacey 3D nebula icon rail, dark terminal style. Works offline once loaded.
- Preview before going live: moelzy checks the local `index.html` preview first; nothing is published, pushed to GitHub or offered by subscription until he approves.

## Price
Subscription A$20/month. By Joel Garland / Xgo.

## Permission to code
Ask first: open an issue, pull request only, at least one approval from moelzy, moelzy merges himself. All Rights Reserved.

## Tests
Run `node test.js` (structural checks plus pure-logic checks extracted between the LOGIC markers).

## Style + picture guide
- Big transparent 3D realistic icon (`icon.webp`, AI-generated illustration) behind the title writing, embedded as favicon and watermark, spacey 3D icon buttons, smaller clearer font (15.5px, 15px on phone).
- Labelled SVG picture diagram in Guide, "How it works — picture guide": Pick symptom → Follow checklist → Log ping & notes → Export report, with an honest caption that the app does not scan, probe or capture packets and makes no network calls.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (18 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `CONTRIBUTING.md` · `icon.webp` · `index.html` · `LICENSE` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Network Triage Helper uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Demo / starter limits apply — see package page.
