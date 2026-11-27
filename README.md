<p align="center"><img src="screenshots/feature-graphic.png" alt="Mithai Mania" width="720"/></p>

<h1 align="center">🍬 Mithai Mania: Match · Build · Serve</h1>
<p align="center"><b>A match-3 puzzle game about running a South Asian sweet shop, built with Flutter for Android</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/Riverpod-00A8E8?style=flat-square" alt="Riverpod"/>
  <img src="https://img.shields.io/badge/Google_Play_Billing-414141?style=flat-square&logo=googleplay&logoColor=white" alt="Play Billing"/>
  <img src="https://img.shields.io/badge/AdMob-EA4335?style=flat-square&logo=google&logoColor=white" alt="AdMob"/>
</p>

🌐 **Website:** https://umarnasrullah.github.io/mithai-mania/ · 🔒 **Privacy policy:** https://umarnasrullah.github.io/mithai-mania/privacy.html

> This repository hosts the game's **website and privacy policy** (GitHub Pages) and a showcase of the game.
> 🔒 The game's source code is private.

---

## 📸 Screenshots

| | | |
|---|---|---|
| ![](screenshots/screen-1.jpg) | ![](screenshots/screen-2.jpg) | ![](screenshots/screen-3.jpg) |
| ![](screenshots/screen-4.jpg) | ![](screenshots/screen-5.jpg) | ![](screenshots/screen-6.jpg) |

## 🎮 Gameplay

Customers come to your mithai shop with orders. Match the sweets they asked for within a move limit,
deliver the order, and earn coins, XP and reputation. Then spend your coins building up the shop.

- **Customer-order core loop:** briefing card, live order panel (e.g. *Gulab Jamun 6/10*), and an animated delivery in a box, basket or wedding tray
- **8 customer types:** Regular, Family, Business, Restaurant Owner, Festival, Wedding, VIP and Mystery, each with its own lines and reward multipliers
- **300 levels in 10 chapters:** from *Sweet Beginnings* to *Master Chef Kingdom*, with Normal, Premium, Bulk, VIP and Festival orders
- **Obstacles & specials:** syrup glaze, boxes, spreading chocolate, special sweets, boosters and the *Garam Tawa* combo
- **3 difficulty levels** (Easy / Medium / Hard) and no timers
- **Build your shop:** upgrade from a corner shop to a sweet empire
- **27-tip interactive tutorial** in Chapter 1

## 🛠️ Engineering

- **Flutter + Dart**, state management with **Riverpod**, versioned local saves
- **Data-driven design:** levels and customers defined in JSON (`levels.json`, `customers.json`)
- Custom-drawn characters and SVG sweet artwork, with sound effects and music
- **Monetization:** Google Play Billing coin packs (with purchase verification) and AdMob rewarded / interstitial ads with Google UMP consent
- Automated tests and static analysis run before every build
- Release pipeline: signed App Bundle (AAB) for the Google Play Console

## 📄 About this repo

| File / folder | Purpose |
|---|---|
| `index.html` | Game landing page |
| `privacy.html` | Privacy policy (required for the Google Play listing) |
| `store/` | Store listing graphics |
| `screenshots/` | Game screenshots for this page |

## 👤 Author

**M. Umar Nasrullah**, game design and development
[GitHub](https://github.com/umarnasrullah) · [LinkedIn](https://www.linkedin.com/in/muhammad-umar-nasrullah-657418264)

---

© 2026 M. Umar Nasrullah. All rights reserved. See [LICENSE](LICENSE).
