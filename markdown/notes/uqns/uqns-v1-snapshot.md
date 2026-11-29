# UQNS V1 Snapshot

Generated: 2026-11-29 14:45:36.030761

## Purpose

Complete archival snapshot of the original UQNS V1 implementation.

This document preserves the structure, source code and assets for historical reference, future migration and architecture review.

## Source Directory

`/root/source/repo/uqns/src/test/uqns-v1`

## Directory Tree

```text
uqns-v1
├── assets
│   ├── css
│   │   ├── install.css
│   │   ├── mushaf.css
│   │   ├── reader.css
│   │   ├── styles.css
│   │   └── styles1.css
│   ├── fonts
│   │   └── qpc-hafs.woff2
│   ├── icons
│   │   ├── apple-touch-icon.png
│   │   ├── favicon-32.png
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   └── maskable-512.png
│   ├── js
│   │   ├── app.js
│   │   ├── bottom-nav.js
│   │   ├── bottom-nav1.js
│   │   ├── data-loader.js
│   │   ├── home-quotes.js
│   │   ├── i18n.copy.js
│   │   ├── i18n.js
│   │   ├── i18n1.js
│   │   ├── mushaf.js
│   │   ├── reader.js
│   │   ├── search.js
│   │   ├── share-install.js
│   │   └── share-install1.js
│   ├── logo
│   │   ├── logo-color.png
│   │   ├── logo-white.png
│   │   └── wordmark-color.png
│   └── share
│       ├── og-image.png
│       └── qr.svg
├── favicon.ico
├── index.html
├── manifest.webmanifest
├── mushaf.html
├── reader.html
├── README.md
├── robots.txt
├── sitemap.xml
└── sw.js
```

---

# File Inventory

## README.md

**Purpose:** Documentation

### Metadata

- Filename: `README.md`
- Extension: `.md`
- Size: `10.05 KB`
- SHA256: `163ece2bf20a13cafa68ad630973319888570b7a468a56f5aae7e2b63da7b18c`

### Full Content

```markdown
# Universal Quran Navigation System (UQNS)

> এটি শুধু একটি Quran Reader Project নয়, বরং একটি Universal Quran Navigation Ecosystem (UQNE)-এর ভিত্তি।

---

## Navigation 

- Table of Contents
  - Layers
    - [01 — Foundation Layer](#layer-01--foundation-layer)
    - [02 — Quran Content Universe](#layer-02--quran-content-universe)
    - [03 — Navigation Universe](#layer-03--navigation-universe)
    - [04 — Quran Page Universe](#layer-04--quran-page-universe)
    - [05 — Quran Structure Database](#layer-05--quran-structure-database)
    - [06 — Localization System](#layer-06--localization-system)
    - [07 — Search Universe](#layer-07--search-universe)
    - [08 — Reader Universe](#layer-08--reader-universe)
    - [09 — Audio Universe](#layer-09--audio-universe)
    - [10 — Study Universe](#layer-10--study-universe)
    - [11 — User Profile Universe](#layer-11--user-profile-universe)
    - [12 — Analytics Universe](#layer-12--analytics-universe)
    - [13 — API Universe](#layer-13--api-universe)
    - [14 — Apps Universe](#layer-14--apps-universe)
    - [15 — Documentation Universe](#layer-15--documentation-universe)
    - [16 — Governance Universe](#layer-16--governance-universe)
  - [Language Expansion Roadmap](#language-expansion-roadmap)
  - [Long-Term Vision](#long-term-vision)
  - [Branding Layer](#branding-layer)
  - [Task](#task)

---

## Vision

```text
One Quran
Many Languages
Many Learning Styles
Many Devices
One Navigation System
```

[⬆️ উপরে ফিরে যান](#top)

---

## Ultimate Tree

```text
quran-navigation/

├── assets/
├── content/
├── data/
├── localization/
├── navigation/
├── search/
├── reader/
├── audio/
├── study/
├── analytics/
├── api/
├── apps/
├── profiles/
├── documentation/
└── governance/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 01 — Foundation Layer

```text
quran-navigation/

├── assets/
├── content/
├── data/
├── localization/
├── search/
├── navigation/
├── reader/
├── audio/
├── study/
├── analytics/
├── api/
├── apps/
├── documentation/
└── governance/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 02 — Quran Content Universe

```text
content/

├── arabic/
├── english/
├── bangla/
└── multilingual/
```

Arabic

```text
content/arabic/

├── quran-text/
├── quran-font/
├── quran-metadata/
├── tajweed/
└── manjumah/
```

English

```text
content/english/

├── sahih-international/
├── the-clear-quran/
├── pickthall/
├── yusuf-ali/
└── transliteration/
```

Bangla

```text
content/bangla/

├── transliteration/
└── simplified/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 03 — Navigation Universe

```text
navigation/

├── page-navigation/
├── surah-navigation/
├── juz-navigation/
├── hizb-navigation/
├── rukuh-navigation/
├── ayah-navigation/
├── sajdah-navigation/
├── topic-navigation/
└── bookmark-navigation/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 04 — Quran Page Universe

604 PNG Pages এখানে থাকবে:

```text
data/

└── quran-pages/

    ├── 001.png
    ├── 002.png
    ...
    └── 604.png
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 05 — Quran Structure Database

```text
data/quran/

├── surahs.json
├── juz.json
├── hizb.json
├── rub.json
├── rukuh.json
├── sajdah.json
├── pages.json
├── ayahs.json
└── topics.json
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 06 — Localization System

প্রাথমিক পর্যায়ে তিন ভাষা:

```text
localization/

├── ar/
├── en/
└── bn/
```

প্রতিটি ভাষার ফোল্ডারে:

```text
localization/ar/   (একই কাঠামো en/ ও bn/-তেও)

├── common.json
├── menu.json
├── reader.json
├── search.json
└── settings.json
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 07 — Search Universe

```text
search/

├── global-search/
├── surah-search/
├── ayah-search/
├── page-search/
├── topic-search/
├── translation-search/
└── semantic-search/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 08 — Reader Universe

```text
reader/

├── page-reader/
├── mushaf-reader/
├── ayah-reader/
├── translation-reader/
├── comparison-reader/
└── dark-mode-reader/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 09 — Audio Universe

```text
audio/

├── reciters/
├── streaming/
└── playlists/
```

Reciters

```text
audio/reciters/

├── mishaby/
├── ali-jaber/
├── jebryl/
├── husary/
├── hujyfi/
└── basit/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 10 — Study Universe

```text
study/

├── tafsir/
├── notes/
├── highlights/
├── bookmarks/
├── lessons/
├── classroom/
└── personal-library/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 11 — User Profile Universe

```text
profiles/

├── students/
├── teachers/
├── admins/
└── guests/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 12 — Analytics Universe

ML.NET Vision-এর জন্য:

```text
analytics/

├── reading-progress/
├── habits/
├── streaks/
├── completion/
├── recommendations/
└── predictions/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 13 — API Universe

```text
api/

├── quran/
├── navigation/
├── search/
├── translation/
├── audio/
└── analytics/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 14 — Apps Universe

```text
apps/

├── web/
├── pwa/
├── android/
├── ios/
├── desktop/
└── kiosk/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 15 — Documentation Universe

```text
documentation/

├── architecture/
├── branding/
├── governance/
├── api/
├── database/
├── onboarding/
└── tutorials/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Layer 16 — Governance Universe

> এটি হচ্ছে Vision-এর সবচেয়ে গুরুত্বপূর্ণ অংশ।

```text
governance/

├── constitution/
├── stewardship/
├── policies/
├── ethics/
├── branding/
├── security/
└── inheritance/
```

[⬆️ উপরে ফিরে যান](#top)

---

## Language Expansion Roadmap

Phase 1:

```text
ar = Arabic
en = English
bn = Bangla
```

Phase 2:

```text
ur = Urdu
hi = Hindi
id = Indonesian
tr = Turkish
```

Phase 3:

```text
fr = French
de = German
es = Spanish
ru = Russian
zh = Chinese
```

[⬆️ উপরে ফিরে যান](#top)

---

## Long-Term Vision

> Quran Navigation is a multilingual, multi-device, governance-driven Quran knowledge infrastructure that enables page, surah, juz, ayah, topic, translation, audio, study, and learning navigation through a unified stewardship-oriented ecosystem.

[⬆️ উপরে ফিরে যান](#top)

---

## Branding Layer

```text
assets/branding/logos/
├── identity
├── brand-guidelines
├── manifest
├── open-graph
├── social
├── favicon
├── app-icons
├── responsive
├── seal
├── source
└── ...
```

[⬆️ উপরে ফিরে যান](#top)

---

## Task

`2026-11-05`

- **Phase-01:** Foundation Layer Structure Setup

`quran-navigation/`
- [ ] assets/
- [ ] content/
- [ ] data/
- [ ] localization/
- [ ] search/
- [ ] navigation/
- [ ] reader/
- [ ] audio/
- [ ] study/
- [ ] analytics/
- [ ] api/
- [ ] apps/
- [ ] documentation/
- [ ] governance/

- **Pash-02:** 

> Keyboard shortcuts: **Cmd/Ctrl + B** bold · **Cmd/Ctrl + I** italic · **Cmd/Ctrl + K** link · **Cmd/Ctrl + S** download.

[⬆️ উপরে ফিরে যান](#top)

---

### Ongoing Projects

<details open>
<summary>Quraner Fariwala</summary>

A global Qur’anic knowledge, education, research and human development infrastructure.

### Development Areas

- Digital Mushaf Infrastructure
- Qur'an Navigation Systems
- Advanced Arabic Search
- Multilingual Search
- Multi-source Tafseer Integration
- Thematic Exploration
- Knowledge Mapping
- Research Infrastructure
- Learning Platforms
- Human Development Systems

</details>

---

<details>
<summary>Qur'an Navigation Platform</summary>

A next-generation Qur'anic navigation and research environment.

### Features

- Vector Mushaf
- Ayah Navigation
- Surah Navigation
- Juz Navigation
- Hizb Navigation
- Ruku Navigation
- Semantic Search
- Root Word Search
- Cross References
- Audio Synchronization
- Multi Language Translation
- Research Workspace

</details>

---

<details>
<summary>Quran Memorize Ecosystem</summary>

Educational Management Infrastructure.

### Components

- Student Portal
- Teacher Portal
- Supervisor Dashboard
- Principal Dashboard
- Analytics Engine
- Reporting System
- Attendance System
- Academic Tracking
- Governance Framework

</details>

---

### Knowledge Infrastructure

<details>
<summary>Documentation Systems</summary>

- Markdown Documentation
- Knowledge Base
- Wiki Systems
- Governance Documents
- Public Archives

</details>

<details>
<summary>Research Systems</summary>

- Qur'anic Research
- Knowledge Mapping
- Analytics
- AI Research
- Human Development Studies

</details>

<details>
<summary>Artificial Intelligence</summary>

- ML.NET
- Educational Analytics
- Prediction Systems
- AI Assisted Learning
- Knowledge Discovery

</details>

```

---

## assets/css/install.css

**Purpose:** CSS styling

### Metadata

- Filename: `install.css`
- Extension: `.css`
- Size: `6.41 KB`
- SHA256: `c3a1901eb7628791cafc7d0199803d76f0d60cd6bceb9c59535730f7f0d4c375`

### Full Content

```css
/* UQNS — Install & share page (install.html). Uses the tokens from styles.css, so both themes work. */

.ip-body {
  background: radial-gradient(ellipse 90% 440px at 50% 60px, var(--glow), transparent 70%) no-repeat, var(--bg);
}
.ip-spacer { flex: 1; }

.ip {
  width: min(640px, 100% - 32px);
  margin-inline: auto;
  padding: 104px 0 var(--s7);
}

/* shared small icon style */
.ip svg {
  width: 20px; height: 20px; flex: none;
  fill: none; stroke: currentColor; stroke-width: 1.8;
  stroke-linecap: round; stroke-linejoin: round;
}

.ip h1 { font-size: clamp(26px, 7.2vw, 36px); line-height: 1.3; font-weight: 700; }
.ip h2 { font-size: 22px; line-height: 1.35; color: var(--accent); }
.ip-lead { color: var(--muted); font-size: 17px; margin: var(--s3) auto 0; max-width: 34em; }
.ip-lead-sm { margin-inline: 0; margin-top: var(--s2); font-size: 16px; }

/* ---------- Hero ---------- */
.ip-hero {
  text-align: center;
  position: relative;
  padding-bottom: var(--s6);
}
.ip-icon {
  width: 108px; height: 108px; margin: 0 auto var(--s4);
  border-radius: 27px; background: #000;
  box-shadow: 0 0 0 1px var(--line), 0 18px 48px var(--glow);
}
.ip-icon img { width: 100%; height: 100%; border-radius: inherit; }

.ip-cta { margin-top: var(--s5); display: flex; justify-content: center; }
.ip-install { min-height: 52px; padding-inline: var(--s5); font-size: 17px; gap: 10px; }
.ip-install svg { width: 22px; height: 22px; stroke-width: 2.2; }

.ip-done {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 10px 18px 10px 12px; border-radius: 999px;
  border: 1px solid var(--line); background: var(--glow);
  color: var(--text); font-weight: 500;
}
.ip-done svg {
  width: 26px; height: 26px; padding: 5px; border-radius: 50%;
  background: var(--gold); color: var(--on-gold); stroke-width: 2.6;
}

/* Perks: one bordered group, hairlines between the cells */
.ip-perks {
  list-style: none; margin: var(--s5) 0 0; padding: 0;
  display: grid; grid-template-columns: repeat(2, 1fr); gap: 1px;
  background: var(--line); border: 1px solid var(--line);
  border-radius: 18px; overflow: hidden; text-align: start;
}
.ip-perks li {
  display: flex; align-items: center; gap: 12px;
  padding: 14px 16px; background: var(--surface);
  font-size: 15px; line-height: 1.4;
}
.ip-perks svg { color: var(--accent); }

/* ---------- Manual install steps ---------- */
.ip-steps { padding-bottom: var(--s6); }
.ip-seg {
  display: inline-flex; margin-top: var(--s3);
  border: 1px solid var(--gold); border-radius: 999px; overflow: hidden;
}
.ip-seg button {
  min-height: 40px; padding: 0 var(--s4); border: 0; background: transparent;
  color: var(--accent); font-weight: 600; font-size: 15px; cursor: pointer;
}
.ip-seg button[aria-pressed="true"] { background: var(--gold); color: var(--on-gold); }

.ip-list {
  list-style: none; margin: var(--s4) 0 0; padding: 0;
  counter-reset: ip;
}
.ip-list li {
  counter-increment: ip; position: relative;
  padding: 4px 0 var(--s4); padding-inline-start: 52px;
  min-height: 40px; line-height: 1.6;
}
.ip-list li::before {
  content: counter(ip); position: absolute; inset-inline-start: 0; top: 0;
  width: 36px; height: 36px; border-radius: 50%;
  display: grid; place-items: center;
  background: var(--gold); color: var(--on-gold); font-weight: 700; font-size: 15px;
}
.ip-list li::after {
  content: ""; position: absolute; inset-inline-start: 17px; top: 42px; bottom: 6px;
  width: 2px; background: var(--line);
}
.ip-list li:last-child { padding-bottom: 0; }
.ip-list li:last-child::after { display: none; }

/* ---------- Share ---------- */
.ip-share { border-top: 1px solid var(--line); padding-top: var(--s6); }
.ip-panel {
  margin-top: var(--s4); padding: var(--s3);
  background: var(--surface); border: 1px solid var(--line); border-radius: 22px;
}

.ip-link {
  display: flex; align-items: center; gap: 10px;
  padding: 6px 6px 6px 14px; border-radius: 999px;
  background: var(--surface-input); border: 1px solid var(--line);
}
html[dir="rtl"] .ip-link { padding: 6px 14px 6px 6px; }
.ip-link > svg { color: var(--accent); }
.ip-url {
  flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  font-weight: 500; font-size: 15px; font-family: var(--font-ui);
}
.ip-copy {
  display: inline-flex; align-items: center; gap: 8px; flex: none;
  min-height: 44px; padding: 0 16px; border-radius: 999px;
  border: 1px solid var(--gold); background: transparent; color: var(--accent);
  font-weight: 600; font-size: 14px; cursor: pointer; transition: background .2s;
}
.ip-copy:hover { background: var(--btn-hover); }
.ip-copy svg { width: 18px; height: 18px; }

.ip-status { margin: 0; padding-inline: 14px; font-size: 14px; color: var(--accent); }
.ip-status:not(:empty) { margin-top: 8px; }

.ip-native { width: 100%; min-height: 52px; margin-top: var(--s1); gap: 10px; font-size: 17px; }
.ip-native svg { width: 22px; height: 22px; }

.ip-apps {
  display: grid; grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 4px; margin-top: var(--s3);
}
.ip-app {
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  padding: 6px 0; font-size: 12px; line-height: 1.4; color: var(--muted); text-align: center;
  transition: color .2s;
}
.ip-ico {
  width: 48px; height: 48px; border-radius: 50%;
  display: grid; place-items: center;
  border: 1px solid var(--line); background: var(--surface-input); color: var(--accent);
  transition: border-color .2s, background .2s;
}
.ip-ico svg { width: 24px; height: 24px; }
.ip-app:hover, .ip-app:focus-visible { color: var(--accent); }
.ip-app:hover .ip-ico, .ip-app:focus-visible .ip-ico { border-color: var(--gold); background: var(--glow); }

/* QR: the one place a white tile is needed, so phones can scan it in either theme */
.ip-qr {
  display: flex; align-items: center; gap: var(--s4);
  margin-top: var(--s4); padding-top: var(--s4); border-top: 1px solid var(--line);
}
.ip-qr-tile {
  flex: none; width: 148px; padding: 8px; border-radius: 16px; background: #fff;
  box-shadow: 0 0 0 1px var(--line);
}
.ip-qr-tile img { width: 100%; height: auto; border-radius: 8px; }
.ip-qr-text h3 { font-size: 17px; line-height: 1.4; }
.ip-qr-text p { margin-top: 6px; color: var(--muted); font-size: 15px; line-height: 1.6; }

.ip-back { margin-top: var(--s6); text-align: center; }

@media (max-width: 400px) {
  .ip-qr { flex-direction: column; text-align: center; }
  .ip-copy span { display: none; }
  .ip-copy { padding: 0 14px; }
}
@media (min-width: 801px) {
  .ip { padding-top: 124px; }
}

```

---

## assets/css/mushaf.css

**Purpose:** CSS styling

### Metadata

- Filename: `mushaf.css`
- Extension: `.css`
- Size: `7.21 KB`
- SHA256: `2eee9fc34e1866d438e0cc9717b6d2ce4555bbd22955a76280e97d840a10828b`

### Full Content

```css
/* UQNS — Mushaf viewer. Full-height reading layout for phones; page images are shown
   on a paper-coloured stage like a printed Mushaf. Tokens come from styles.css. */

html, body.m-body { height: 100%; }
body.m-body {
  display: flex; flex-direction: column; overflow: hidden;
  background: var(--bg);
  height: 100vh; height: 100dvh;
}

/* ---- Top bar ----------------------------------------------------------------- */
.m-top {
  flex: 0 0 auto; display: flex; align-items: center; gap: var(--s2);
  min-height: 52px; padding: var(--s1) var(--s3);
  padding-top: calc(var(--s1) + env(safe-area-inset-top, 0px));
  background: var(--surface); border-bottom: 1px solid var(--line);
  transition: transform .25s ease, opacity .25s ease;
}
.m-home { flex: 0 0 auto; display: flex; }
.m-info {
  flex: 1; min-width: 0; display: flex; flex-wrap: wrap; align-items: baseline;
  gap: 2px var(--s2); font-size: 14px; line-height: 1.3;
}
.m-juz { color: var(--gold-text); font-weight: 600; white-space: nowrap; }
.m-surah { color: var(--text); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 100%; }
.m-starts { color: var(--muted); font-size: 12px; width: 100%; }
.m-tools { display: flex; align-items: center; gap: var(--s1); flex: 0 0 auto; }
.m-icon {
  min-height: 36px; min-width: 36px; padding: 0 var(--s2); display: inline-flex; align-items: center; justify-content: center;
  border: 1px solid var(--line); border-radius: 999px; font-size: 13px; color: var(--gold-text); background: transparent;
}
.m-tools .theme-toggle { width: 36px; height: 36px; }
.m-tools .lang-toggle button { min-height: 36px; padding: var(--s1) var(--s2); font-size: 12px; }

/* ---- Stage (page) --------------------------------------------------------------- */
.m-stage {
  position: relative; flex: 1 1 auto; min-height: 0;
  display: flex; align-items: center; justify-content: center;
  background: #EFE5CB; touch-action: pan-y; overflow: hidden;
  padding: var(--s2) 0;
}
[data-theme="dark"] .m-stage { background: #15130E; }
.m-page { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; }
#pageImg {
  max-width: 100%; max-height: 100%; width: auto; height: auto;
  object-fit: contain; user-select: none; -webkit-user-drag: none;
  box-shadow: 0 2px 14px rgba(60, 40, 10, .22);
  border-radius: 2px; cursor: pointer;
}
.m-missing { color: var(--muted); text-align: center; padding: var(--s4); }

/* Page turn: "next" is on the left (Mushaf is read right to left), "prev" on the right */
.m-arrow {
  position: absolute; top: 50%; transform: translateY(-50%); z-index: 2;
  width: 44px; height: 64px; border: 0; border-radius: 10px;
  background: rgba(0, 0, 0, .28); color: #fff; font-size: 30px; line-height: 1; cursor: pointer;
  opacity: .75;
}
.m-arrow:hover, .m-arrow:focus-visible { opacity: 1; }
.m-arrow-next { inset-inline-start: var(--s1); }
.m-arrow-prev { inset-inline-end: var(--s1); }

/* ---- Bottom bar -------------------------------------------------------------------- */
.m-bottom {
  flex: 0 0 auto; display: grid; gap: var(--s2);
  padding: var(--s2) var(--s3) calc(var(--s2) + env(safe-area-inset-bottom, 0px));
  background: var(--surface); border-top: 1px solid var(--line);
  transition: transform .25s ease, opacity .25s ease;
}
.m-row { display: flex; align-items: center; justify-content: space-between; gap: var(--s2); }
.m-counter { font-size: 14px; color: var(--muted); font-variant-numeric: tabular-nums; }
.m-jump { display: flex; gap: var(--s1); align-items: center; }
.m-jump input {
  width: 84px; min-height: 40px; background: var(--bg); color: var(--text);
  border: 1px solid var(--line); border-radius: 10px; padding: 0 var(--s2); font-size: 16px;
}
.m-slider { width: 100%; accent-color: var(--gold); }
.m-actions { justify-content: stretch; }
.m-actions .m-btn { flex: 1; }

.m-btn {
  min-height: 44px; min-width: 44px; padding: var(--s2) var(--s3); cursor: pointer;
  border: 1px solid var(--gold); border-radius: 12px; background: transparent; color: var(--gold-text);
  font-size: 15px; font-weight: 600;
}
.m-btn-primary { background: var(--gold); color: var(--on-gold); }
.m-btn:disabled { opacity: .4; }
.m-wide { width: 100%; margin-top: var(--s2); }

/* Tap the page to hide both bars for a full-page view */
[data-chrome].m-hidden { transform: translateY(100%); opacity: 0; pointer-events: none; position: absolute; }
.m-top.m-hidden { transform: translateY(-100%); }
.m-bottom.m-hidden { transform: translateY(100%); }

/* ---- Juz panel and audio panel (bottom sheets) ---------------------------------- */
.m-sheet {
  position: fixed; inset-inline: 0; bottom: 0; z-index: 60;
  max-height: 78vh; overflow-y: auto; -webkit-overflow-scrolling: touch;
  background: var(--surface); border-top: 1px solid var(--gold); border-radius: 18px 18px 0 0;
  padding: var(--s3) var(--s3) calc(var(--s4) + env(safe-area-inset-bottom, 0px));
  box-shadow: 0 -12px 40px rgba(0, 0, 0, .35);
}
.m-sheet-head { display: flex; align-items: center; justify-content: space-between; gap: var(--s2); margin-bottom: var(--s3); }
.m-sheet-head h2 { font-size: 18px; color: var(--gold-text); }
.m-juz-list { display: grid; grid-template-columns: repeat(2, 1fr); gap: var(--s2); }
.m-juz-item {
  display: grid; gap: 2px; text-align: start; padding: var(--s2) var(--s3); min-height: 60px;
  border: 1px solid var(--line); border-radius: 12px; background: var(--bg); color: var(--text); cursor: pointer;
}
.m-juz-item b { color: var(--gold-text); }
.m-juz-item span { font-size: 13px; color: var(--muted); }
.m-juz-item:hover, .m-juz-item:focus-visible { border-color: var(--gold); }
.m-juz-surah { font-size: 12px; }

.m-now { font-weight: 600; font-size: 17px; text-align: center; }
.m-now-text { font-family: "QPC Hafs", "Noto Naskh Arabic", serif; text-align: center; font-size: 22px; line-height: 1.9; margin: var(--s2) 0; min-height: 2em; color: var(--text); direction: rtl; }
.m-status { text-align: center; color: var(--muted); min-height: 1.4em; font-size: 14px; }
.m-controls { display: flex; align-items: center; justify-content: center; gap: var(--s3); margin: var(--s2) 0; }
.m-controls .m-btn { min-width: 56px; min-height: 56px; font-size: 22px; border-radius: 999px; }
.m-play { min-width: 96px !important; font-size: 17px !important; }

.m-settings { display: grid; grid-template-columns: 1fr 1fr; gap: var(--s2) var(--s3); margin-top: var(--s4); }
.m-settings label { display: grid; gap: 4px; font-size: 13px; color: var(--muted); }
.m-settings label span { color: var(--gold-text); font-weight: 600; }
.m-settings select {
  min-height: 44px; width: 100%; border-radius: 10px; border: 1px solid var(--line);
  background: var(--bg); color: var(--text); padding: 0 var(--s2); font-size: 15px;
}
.m-settings select:disabled { opacity: .5; }

/* ---- Wider screens: centre the sheets and widen the page area ----------------- */
@media (min-width: 900px) {
  .m-sheet { inset-inline: auto; left: 50%; transform: translateX(-50%); width: min(640px, 100% - 32px); border-radius: 18px; bottom: var(--s4); }
  .m-juz-list { grid-template-columns: repeat(3, 1fr); }
}
@media (max-width: 380px) {
  .m-settings { grid-template-columns: 1fr; }
  .m-juz-list { grid-template-columns: 1fr; }
  .m-tools .theme-toggle .icon-sun, .m-tools .theme-toggle .icon-moon { width: 16px; height: 16px; }
}

```

---

## assets/css/reader.css

**Purpose:** CSS styling

### Metadata

- Filename: `reader.css`
- Extension: `.css`
- Size: `5.62 KB`
- SHA256: `04d0f407d047c6b264d891324c9c8d2cd19d0d5f663ceea1f17b2e1c9775d39a`

### Full Content

```css
/* UQNS reader. Uses only the colour tokens from styles.css, so the dark/light theme
   switch and RTL (Arabic UI) apply automatically. */

.reader { padding-top: 68px; min-height: 70vh; }
html { scroll-padding-top: 0; } /* offsets here come from scroll-margin-top on verses */
.primary-nav a.is-current { color: var(--accent); }

select {
  font: inherit; color: var(--text);
  background: var(--surface-input);
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: var(--s2) var(--s4);
  min-height: 44px;
  max-width: 100%;
  cursor: pointer;
}
select:focus-visible { border-color: var(--gold); }
select option, select optgroup { color: var(--text); background: var(--surface-input); }

/* ---- Navigation bar ---- */
.reader-bar {
  position: sticky; top: 68px; z-index: 40;
  background: var(--header-bg);
  backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.reader-bar-inner {
  display: flex; align-items: center; justify-content: space-between;
  gap: var(--s3); padding: var(--s2) 0; flex-wrap: wrap;
}

.seg { display: inline-flex; border: 1px solid var(--gold); border-radius: 999px; overflow: hidden; flex-shrink: 0; }
.seg button {
  background: transparent; border: 0; padding: var(--s1) var(--s3);
  color: var(--accent); cursor: pointer; font-size: 15px; font-weight: 600; min-height: 40px;
}
.seg button[aria-pressed="true"] { background: var(--gold); color: var(--on-gold); }

.pager { display: flex; align-items: center; gap: var(--s2); min-width: 0; }
.pager .pg-select { flex: 1; min-width: 0; width: min(320px, 100%); }
.pg-btn {
  display: inline-flex; align-items: center; gap: var(--s1);
  min-height: 44px; padding: var(--s1) var(--s3);
  border: 1px solid var(--gold); border-radius: 999px;
  background: transparent; color: var(--accent); cursor: pointer;
  font-size: 15px; white-space: nowrap;
  transition: background .2s;
}
.pg-btn:hover:not(:disabled) { background: var(--btn-hover); }
.pg-btn:disabled { opacity: .35; cursor: default; }
.chev { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
html[dir="rtl"] .chev { transform: scaleX(-1); }

/* ---- Options ---- */
.reader-opts {
  display: flex; flex-wrap: wrap; align-items: center; gap: var(--s3) var(--s4);
  padding: var(--s3) 0 var(--s2);
}
.opt { display: inline-flex; align-items: center; gap: var(--s2); color: var(--muted); font-size: 14px; }
.reader-info { margin-inline-start: auto; color: var(--muted); font-size: 14px; }

/* ---- Reading area ---- */
.reader-wrap { max-width: 860px; padding-bottom: var(--s7); }
.reader-status { text-align: center; color: var(--muted); padding: var(--s8) 0; }
.reader-status .btn { margin-top: var(--s3); }

.sura-head {
  text-align: center; margin: var(--s7) 0 var(--s4);
  padding: var(--s4) var(--s3);
  border-block: 1px solid var(--gold);
  background: radial-gradient(ellipse at 50% 0%, var(--glow), transparent 70%);
  scroll-margin-top: 150px;
}
.reader-wrap > #readerBody > .sura-head:first-child { margin-top: var(--s4); }
.sura-no { color: var(--accent); font-size: 14px; letter-spacing: .06em; }
.sura-ar { font-family: var(--font-quran); font-size: clamp(32px, 6vw, 52px); font-weight: 400; color: var(--accent); line-height: 1.6; margin-top: var(--s1); }
.sura-sub { color: var(--text); margin-top: var(--s1); }
.sura-meta { color: var(--muted); font-size: 14px; margin-top: var(--s1); }
.basmala {
  font-family: var(--font-quran); direction: rtl; text-align: center;
  font-size: clamp(26px, 4vw, 34px); line-height: 2; color: var(--text);
  margin: 0 0 var(--s3);
}
.basmala.is-simple, .ayah-ar.is-simple { font-family: "Amiri", "Noto Naskh Arabic", "Scheherazade New", serif; }

.ayah {
  padding: var(--s4) var(--s2);
  border-bottom: 1px solid var(--line);
  scroll-margin-top: 150px;
}
.ayah.is-target { background: var(--glow); border-radius: 12px; }
.ayah-meta { display: flex; align-items: center; gap: var(--s2); margin-bottom: var(--s2); }
.ayah-no {
  display: inline-flex; align-items: center; justify-content: center;
  min-width: 36px; height: 36px; padding: 0 var(--s2);
  border: 1px solid var(--gold); border-radius: 999px;
  color: var(--accent); font-size: 14px; font-weight: 600;
}
.ayah-no:hover { background: var(--btn-hover); }
.ayah-tag { color: var(--accent); font-size: 13px; border: 1px dashed var(--line); border-radius: 999px; padding: 0 var(--s2); }
.ayah-ar {
  font-family: var(--font-quran); direction: rtl; text-align: start;
  font-size: clamp(28px, 4.2vw, 40px); line-height: 2.2; color: var(--text);
  margin: 0;
}
.ayah-tr { color: var(--muted); margin-top: var(--s2); font-size: 17px; line-height: 1.8; text-align: start; }
.ayah-tr[lang="bn"] { font-family: var(--font-bn); line-height: 1.9; }
.ayah-tr[lang="ar"] { font-family: var(--font-ar-ui); font-size: 20px; line-height: 2; }

.pager-bottom { justify-content: space-between; margin-top: var(--s5); }
.reader-credit { color: var(--faint); font-size: 13px; margin-top: var(--s4); text-align: center; }
.reader-credit a { color: var(--accent); text-decoration: underline; }

@media (max-width: 800px) {
  .reader-bar { position: static; }
  .reader-bar-inner { flex-direction: column; align-items: stretch; }
  .seg { align-self: stretch; }
  .seg button { flex: 1; }
  .pager { width: 100%; }
  .pg-btn span { display: none; }
  .pg-btn { padding-inline: var(--s3); }
  .pager-bottom .pg-btn span { display: inline; }
  .reader-opts { flex-direction: column; align-items: stretch; }
  .opt { justify-content: space-between; }
  .opt select { max-width: 65%; }
  .reader-info { margin-inline-start: 0; }
  .sura-head, .ayah { scroll-margin-top: 20px; }
}

```

---

## assets/css/styles.css

**Purpose:** CSS styling

### Metadata

- Filename: `styles.css`
- Extension: `.css`
- Size: `14.19 KB`
- SHA256: `7d161468b5308129e7df7910ccb020de92c7ce07f400abcc5e12010d636fc52d`

### Full Content

```css
/* UQNS base styles — brand: Gold #DDB441 · Black #000 · White #FFF (brand guideline v1.0.0)
   Surface #141414 and text #F5F5F5 follow the UQNS proposal. Spacing: 8px base unit.

   THEMES: colors are tokens. Default is dark; html[data-theme="light"] switches the palette.
   Gold #DDB441 is used for fills, borders and buttons in both themes. For gold TEXT on a
   white background, a darker gold (--accent in light mode) keeps the contrast readable. */

@font-face {
  font-family: "QPC Hafs";
  src: url("../fonts/qpc-hafs.woff2") format("woff2");
  font-display: swap;
}

:root {
  /* Dark theme (default) */
  --gold: #DDB441;
  --gold-hover: #E9C65A;
  --on-gold: #000000;
  --bg: #000000;
  --surface: #141414;
  --surface-input: #000000;
  --text: #F5F5F5;
  --muted: #B8B8B8;
  --faint: #777777;
  --placeholder: #8A8A8A;
  --accent: #DDB441;
  --line: rgba(221, 180, 65, .22);
  --glow: rgba(221, 180, 65, .16);
  --header-bg: rgba(0, 0, 0, .85);
  --btn-hover: rgba(221, 180, 65, .1);
  color-scheme: dark;

  --s1: 4px; --s2: 8px; --s3: 16px; --s4: 24px; --s5: 32px; --s6: 48px; --s7: 64px; --s8: 96px;

  --font-ui: "Inter", "Segoe UI", Arial, sans-serif;
  --font-bn: "Noto Sans Bengali", "Hind Siliguri", "Kalpurush", sans-serif;
  --font-ar-ui: "Amiri", "Noto Naskh Arabic", "Scheherazade New", serif;
  --font-quran: "QPC Hafs", "Amiri", serif;
  --font: var(--font-ui);
}

/* Light theme */
:root[data-theme="light"] {
  --gold-hover: #C9A338;
  --on-gold: #000000;
  --bg: #FFFFFF;
  --surface: #F6F3EA;
  --surface-input: #FFFFFF;
  --text: #141414;
  --muted: #4D4D4D;
  --faint: #6B6B6B;
  --placeholder: #7A7A7A;
  --accent: #7A5C0E;
  --line: rgba(122, 92, 14, .25);
  --glow: rgba(221, 180, 65, .22);
  --header-bg: rgba(255, 255, 255, .92);
  --btn-hover: rgba(122, 92, 14, .08);
  color-scheme: light;
}

/* Language-specific typography */
html[lang="bn"] { --font: var(--font-bn); }
html[lang="ar"] { --font: var(--font-ui); }

* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-padding-top: 88px; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: var(--font);
  font-size: 16px;
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
  transition: background .3s, color .3s;
}
html[lang="bn"] body { line-height: 1.8; }
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
h1, h2, h3 { margin: 0; line-height: 1.25; font-weight: 600; }
p, blockquote, figure { margin: 0; }
button, input { font: inherit; color: inherit; }
:focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }

.container { width: min(1120px, 100% - 32px); margin-inline: auto; }
.narrow { max-width: 720px; }
.center { text-align: center; }
.eyebrow {
  color: var(--accent);
  font-size: 14px;
  letter-spacing: .08em;
  text-transform: uppercase;
  margin-bottom: var(--s2);
}
html[lang="bn"] .eyebrow, html[lang="ar"] .eyebrow { letter-spacing: 0; text-transform: none; }
.display { font-size: clamp(32px, 5vw, 48px); margin-bottom: var(--s3); }
.headline { font-size: clamp(28px, 4vw, 40px); margin-bottom: var(--s4); }
.lead { font-size: 18px; color: var(--muted); margin-top: var(--s3); max-width: 60ch; }
.center .lead { margin-inline: auto; }
.call { font-size: 20px; color: var(--accent); margin-top: var(--s2); }
.verbs { color: var(--accent); letter-spacing: .04em; margin-top: var(--s3); }

/* Sections */
.s { padding: var(--s8) 0; border-top: 1px solid var(--line); }
.s-message { border-top: 0; padding-top: 136px; background:
  radial-gradient(ellipse at 50% 0%, var(--glow), transparent 60%), var(--bg); }
.s-network { background: var(--surface); }
.s-search { background: var(--surface); }
.s-final {
  background: radial-gradient(ellipse at 50% 30%, var(--glow), transparent 65%), var(--bg);
}
.s-stats { background: var(--bg); }

.arabic-display, .arabic {
  font-family: var(--font-quran);
  direction: rtl;
  color: var(--accent);
}
.arabic-display { font-size: clamp(40px, 7vw, 72px); margin: var(--s4) 0 var(--s2); }
.arabic { font-size: clamp(26px, 3.6vw, 36px); line-height: 2; }

/* Quotes */
.quote {
  border-inline-start: 2px solid var(--gold);
  padding: var(--s2) var(--s4);
  margin: var(--s4) 0;
  text-align: start;
}
.quote figcaption {
  color: var(--accent);
  font-size: 14px;
  margin-bottom: var(--s2);
}
.quote blockquote { font-size: 18px; color: var(--text); }
.translation { color: var(--muted); margin-top: var(--s2); font-size: 16px; }
.quote-pair { display: grid; gap: var(--s3); margin-top: var(--s5); grid-template-columns: 1fr 1fr; text-align: start; }

/* Layout helpers */
.split { display: grid; gap: var(--s5); grid-template-columns: 1fr 1fr; align-items: start; }
.split-wide { grid-template-columns: 1.1fr .9fr; align-items: center; }
.cards { display: grid; gap: var(--s3); margin-top: var(--s5); }
.cards-3 { grid-template-columns: repeat(3, 1fr); }
.card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: var(--s4);
  transition: border-color .2s, transform .2s;
}
.card:hover { border-color: var(--gold); transform: translateY(-2px); }
.card h3 { color: var(--accent); margin-bottom: var(--s2); font-size: 20px; }
.card p { color: var(--muted); }

.features { list-style: none; padding: 0; margin: var(--s4) 0 0; display: grid; gap: var(--s2); }
.features li::before { content: "◆"; color: var(--gold); margin-inline-end: var(--s2); font-size: 12px; }

.graph { width: 100%; height: auto; }
.graph line { stroke: var(--gold); stroke-opacity: .35; stroke-width: 1; }
.graph circle { fill: var(--gold); }
.graph .nodes circle:not(:first-child) { fill: var(--text); opacity: .85; }
.graph .nodes circle:first-child { animation: pulse 3s ease-in-out infinite; transform-origin: center; }
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: .55; } }

.chips { display: flex; flex-wrap: wrap; gap: var(--s2); margin-top: var(--s4); justify-content: center; }
.chips span, .chips button {
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: var(--s1) var(--s3);
  color: var(--muted);
  font-size: 15px;
  background: transparent;
}
.chips button { cursor: pointer; transition: border-color .2s, color .2s; }
.chips button:hover { border-color: var(--gold); color: var(--accent); }

/* Buttons */
.actions { display: flex; flex-wrap: wrap; gap: var(--s2); justify-content: center; margin-top: var(--s5); }
.btn {
  display: inline-flex; align-items: center; justify-content: center;
  min-height: 44px;
  padding: var(--s2) var(--s4);
  border: 1px solid var(--gold);
  border-radius: 999px;
  color: var(--accent);
  background: transparent;
  cursor: pointer;
  transition: background .2s, color .2s;
}
.btn:hover { background: var(--btn-hover); }
.btn-primary { background: var(--gold); color: var(--on-gold); font-weight: 600; }
.btn-primary:hover { background: var(--gold-hover); color: var(--on-gold); }

/* Search */
.big-search {
  display: flex; gap: var(--s2); margin-top: var(--s4);
  background: var(--surface-input); border: 1px solid var(--line); border-radius: 999px;
  padding: var(--s1); align-items: center;
}
.big-search input {
  flex: 1; min-width: 0; background: transparent; border: 0; outline: none;
  padding: var(--s3) var(--s4); font-size: 18px;
}
.big-search input::placeholder, .header-search input::placeholder { color: var(--placeholder); }
.big-search input:focus { box-shadow: none; }
.search-status { min-height: 1.7em; color: var(--accent); }

/* Stats */
.stats { display: grid; grid-template-columns: repeat(5, 1fr); gap: var(--s3); text-align: center; }
.stats div { padding: var(--s4) var(--s2); border-top: 1px solid var(--gold); }
.stats strong { display: block; color: var(--accent); font-size: clamp(28px, 4vw, 44px); font-weight: 700; }
.stats span { color: var(--muted); font-size: 15px; }
.note { text-align: center; color: var(--muted); margin-top: var(--s4); font-size: 15px; }

/* Final CTA */
.final-mark { margin: 0 auto var(--s4); opacity: .95; }

/* Header */
.site-header {
  position: fixed; inset-inline: 0; top: 0; z-index: 50;
  background: var(--header-bg);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.header-inner {
  width: min(1200px, 100% - 24px); margin-inline: auto;
  display: flex; align-items: center; gap: var(--s3);
  height: 68px;
}
.brand { display: flex; align-items: center; gap: var(--s2); flex-shrink: 0; }
.brand img { width: 40px; height: 40px; }
.brand-name { font-weight: 700; color: var(--accent); letter-spacing: .06em; }
.primary-nav { display: flex; gap: var(--s3); margin-inline-start: auto; font-size: 15px; }
.primary-nav a { color: var(--muted); white-space: nowrap; }
.primary-nav a:hover { color: var(--accent); }
.header-search { position: relative; }
.header-search input {
  width: 200px; background: var(--surface); border: 1px solid var(--line);
  border-radius: 999px; padding: var(--s2) var(--s3); outline: none;
}
.header-search input:focus { border-color: var(--gold); }

.theme-toggle {
  width: 40px; height: 40px; flex-shrink: 0;
  display: inline-flex; align-items: center; justify-content: center;
  border: 1px solid var(--gold); border-radius: 999px;
  background: transparent; color: var(--accent); cursor: pointer;
  transition: background .2s;
}
.theme-toggle:hover { background: var(--btn-hover); }
.theme-toggle svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
html[data-theme="dark"] .theme-toggle .icon-moon { display: none; }
html[data-theme="light"] .theme-toggle .icon-sun { display: none; }

.lang-toggle {
  display: inline-flex; border: 1px solid var(--gold); border-radius: 999px; overflow: hidden; flex-shrink: 0;
}
.lang-toggle button {
  background: transparent; border: 0; padding: var(--s1) var(--s3);
  color: var(--accent); cursor: pointer; font-size: 14px; font-weight: 600; min-height: 36px;
}
.lang-toggle button[aria-pressed="true"], .lang-toggle button.active { background: var(--gold); color: var(--on-gold); }

/* Splash */
.splash {
  position: fixed; inset: 0; z-index: 100;
  background: var(--bg);
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: var(--s3); padding: var(--s4); text-align: center;
  transition: opacity .8s ease, visibility .8s;
  animation: splash-in 1.2s ease both;
}
.splash.hide { opacity: 0; visibility: hidden; pointer-events: none; }
.splash-logo { width: 96px; height: 96px; animation: glow 2.4s ease-in-out infinite alternate; }
.splash-name { color: var(--accent); font-size: 22px; }
.splash-tagline { color: var(--muted); letter-spacing: .04em; }
.splash-ayah { color: var(--text); max-width: 46ch; font-size: 17px; margin-top: var(--s2); opacity: 0; animation: fade-in 1.6s ease .9s forwards; }
.splash-skip {
  margin-top: var(--s4); background: transparent; border: 1px solid var(--line);
  border-radius: 999px; padding: var(--s1) var(--s3); color: var(--muted); cursor: pointer; min-height: 36px;
}
@keyframes splash-in { from { opacity: 0; } to { opacity: 1; } }
@keyframes fade-in { to { opacity: 1; } }
@keyframes glow { from { filter: drop-shadow(0 0 0 rgba(221,180,65,0)); } to { filter: drop-shadow(0 0 22px rgba(221,180,65,.45)); } }

/* Footer */
.site-footer { border-top: 1px solid var(--line); padding: var(--s6) 0; background: var(--bg); }
.footer-inner { display: flex; gap: var(--s3); align-items: flex-start; }
.footer-name { color: var(--accent); font-weight: 600; }
.footer-motto { color: var(--muted); font-size: 15px; margin-top: var(--s1); }
.footer-rights { color: var(--faint); font-size: 13px; margin-top: var(--s2); }
.footer-credit { color: var(--faint); font-size: 13px; margin-top: var(--s1); }
.footer-credit a { color: var(--accent); text-decoration: underline; }

/* Right-to-left (Arabic) — logical properties handle most flips; these cover the rest */
html[dir="rtl"] .primary-nav { margin-inline-start: auto; }
html[dir="rtl"] .lead { margin-inline: auto; }
html[dir="rtl"] .features li::before { content: "◆"; }
html[dir="rtl"] .quote blockquote { font-family: var(--font-ar-ui); }

/* Responsive */
@media (max-width: 1024px) {
  .primary-nav { display: none; }
  .header-search input { width: 150px; }
}
@media (max-width: 800px) {
  .split, .split-wide, .quote-pair, .cards-3 { grid-template-columns: 1fr; }
  .stats { grid-template-columns: repeat(2, 1fr); }
  .header-search { display: none; }
  .s { padding: var(--s7) 0; }
  .s-message { padding-top: 120px; }
  .big-search { flex-direction: column; border-radius: var(--s3); }
  .big-search input { width: 100%; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; scroll-behavior: auto !important; }
  .splash { animation: none; }
}

/* ---- Search results (index.html #search) ------------------------------------ */
.search-results { text-align: start; max-width: 760px; margin: var(--s4) auto 0; }
.search-results .small-head { font-size: 18px; color: var(--gold-text); margin: var(--s5) 0 var(--s2); }
.search-direct { margin: var(--s4) 0 0; text-align: center; }
.search-results .refs { list-style: none; padding: 0; margin: 0; display: grid; gap: var(--s2); }
.search-results .refs li { padding: var(--s2) var(--s3); border: 1px solid var(--line); border-radius: 10px; background: var(--surface); }
.search-results .refs a { color: var(--text); }
.search-results .refs a:hover { color: var(--gold-text); }
.search-hits { list-style: none; padding: 0; margin: 0; display: grid; gap: var(--s2); }
.search-hits li { border: 1px solid var(--line); border-radius: 10px; background: var(--surface); }
.search-hits a { display: grid; gap: var(--s1); padding: var(--s3); color: var(--text); }
.search-hits a:hover { border-color: var(--gold); }
.search-hits .ref { color: var(--gold-text); font-size: 13px; font-variant-numeric: tabular-nums; }
.search-hits .hit-ar { font-size: 20px; line-height: 1.9; direction: rtl; font-family: var(--font-quran); }
.search-hits .hit-tr { color: var(--muted); font-size: 15px; }

/* ---------- Utilities ---------- */
[hidden] { display: none !important; }
.footer-install { color: var(--accent); font-weight: 500; }
.footer-install:hover { text-decoration: underline; }
.footer-bottom p { margin: 0; color: var(--faint); font-size: 13px; }
.footer-bottom .footer-copy { color: var(--muted); font-size: 14px; }


```

---

## assets/css/styles1.css

**Purpose:** CSS styling

### Metadata

- Filename: `styles1.css`
- Extension: `.css`
- Size: `14.73 KB`
- SHA256: `0f7791a51bfe6af724090a8dcbe68522f48a4bbd810e69c11ba9783623ff1e68`

### Full Content

```css
/* UQNS base styles — brand: Gold #DDB441 · Black #000 · White #FFF (brand guideline v1.0.0)
   Surface #141414 and text #F5F5F5 follow the UQNS proposal. Spacing: 8px base unit.

   THEMES: colors are tokens. Default is dark; html[data-theme="light"] switches the palette.
   Gold #DDB441 is used for fills, borders and buttons in both themes. For gold TEXT on a
   white background, a darker gold (--accent in light mode) keeps the contrast readable. */

@font-face {
  font-family: "QPC Hafs";
  src: url("../fonts/qpc-hafs.woff2") format("woff2");
  font-display: swap;
}

:root {
  /* Dark theme (default) */
  --gold: #DDB441;
  --gold-hover: #E9C65A;
  --on-gold: #000000;
  --bg: #000000;
  --surface: #141414;
  --surface-input: #000000;
  --text: #F5F5F5;
  --muted: #B8B8B8;
  --faint: #777777;
  --placeholder: #8A8A8A;
  --accent: #DDB441;
  --line: rgba(221, 180, 65, .22);
  --glow: rgba(221, 180, 65, .16);
  --header-bg: rgba(0, 0, 0, .85);
  --btn-hover: rgba(221, 180, 65, .1);
  color-scheme: dark;

  --s1: 4px; --s2: 8px; --s3: 16px; --s4: 24px; --s5: 32px; --s6: 48px; --s7: 64px; --s8: 96px;

  --font-ui: "Inter", "Segoe UI", Arial, sans-serif;
  --font-bn: "Noto Sans Bengali", "Hind Siliguri", "Kalpurush", sans-serif;
  --font-ar-ui: "Amiri", "Noto Naskh Arabic", "Scheherazade New", serif;
  --font-quran: "QPC Hafs", "Amiri", serif;
  --font: var(--font-ui);
}

/* Light theme */
:root[data-theme="light"] {
  --gold-hover: #C9A338;
  --on-gold: #000000;
  --bg: #FFFFFF;
  --surface: #F6F3EA;
  --surface-input: #FFFFFF;
  --text: #141414;
  --muted: #4D4D4D;
  --faint: #6B6B6B;
  --placeholder: #7A7A7A;
  --accent: #7A5C0E;
  --line: rgba(122, 92, 14, .25);
  --glow: rgba(221, 180, 65, .22);
  --header-bg: rgba(255, 255, 255, .92);
  --btn-hover: rgba(122, 92, 14, .08);
  color-scheme: light;
}

/* Language-specific typography */
html[lang="bn"] { --font: var(--font-bn); }
html[lang="ar"] { --font: var(--font-ui); }

* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-padding-top: 88px; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: var(--font);
  font-size: 16px;
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
  transition: background .3s, color .3s;
}
html[lang="bn"] body { line-height: 1.8; }
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
h1, h2, h3 { margin: 0; line-height: 1.25; font-weight: 600; }
p, blockquote, figure { margin: 0; }
button, input { font: inherit; color: inherit; }
:focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }

.container { width: min(1120px, 100% - 32px); margin-inline: auto; }
.narrow { max-width: 720px; }
.center { text-align: center; }
.eyebrow {
  color: var(--accent);
  font-size: 14px;
  letter-spacing: .08em;
  text-transform: uppercase;
  margin-bottom: var(--s2);
}
html[lang="bn"] .eyebrow, html[lang="ar"] .eyebrow { letter-spacing: 0; text-transform: none; }
.display { font-size: clamp(32px, 5vw, 48px); margin-bottom: var(--s3); }
.headline { font-size: clamp(28px, 4vw, 40px); margin-bottom: var(--s4); }
.lead { font-size: 18px; color: var(--muted); margin-top: var(--s3); max-width: 60ch; }
.center .lead { margin-inline: auto; }
.call { font-size: 20px; color: var(--accent); margin-top: var(--s2); }
.verbs { color: var(--accent); letter-spacing: .04em; margin-top: var(--s3); }

/* Sections */
.s { padding: var(--s8) 0; border-top: 1px solid var(--line); }
.s-message { border-top: 0; padding-top: 136px; background:
  radial-gradient(ellipse at 50% 0%, var(--glow), transparent 60%), var(--bg); }
.s-network { background: var(--surface); }
.s-search { background: var(--surface); }
.s-final {
  background: radial-gradient(ellipse at 50% 30%, var(--glow), transparent 65%), var(--bg);
}
.s-stats { background: var(--bg); }

.arabic-display, .arabic {
  font-family: var(--font-quran);
  direction: rtl;
  color: var(--accent);
}
.arabic-display { font-size: clamp(40px, 7vw, 72px); margin: var(--s4) 0 var(--s2); }
.arabic { font-size: clamp(26px, 3.6vw, 36px); line-height: 2; }

/* Quotes */
.quote {
  border-inline-start: 2px solid var(--gold);
  padding: var(--s2) var(--s4);
  margin: var(--s4) 0;
  text-align: start;
}
.quote figcaption {
  color: var(--accent);
  font-size: 14px;
  margin-bottom: var(--s2);
}
.quote blockquote { font-size: 18px; color: var(--text); }
.translation { color: var(--muted); margin-top: var(--s2); font-size: 16px; }
.quote-pair { display: grid; gap: var(--s3); margin-top: var(--s5); grid-template-columns: 1fr 1fr; text-align: start; }

/* Layout helpers */
.split { display: grid; gap: var(--s5); grid-template-columns: 1fr 1fr; align-items: start; }
.split-wide { grid-template-columns: 1.1fr .9fr; align-items: center; }
.cards { display: grid; gap: var(--s3); margin-top: var(--s5); }
.cards-3 { grid-template-columns: repeat(3, 1fr); }
.card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: var(--s4);
  transition: border-color .2s, transform .2s;
}
.card:hover { border-color: var(--gold); transform: translateY(-2px); }
.card h3 { color: var(--accent); margin-bottom: var(--s2); font-size: 20px; }
.card p { color: var(--muted); }

.features { list-style: none; padding: 0; margin: var(--s4) 0 0; display: grid; gap: var(--s2); }
.features li::before { content: "◆"; color: var(--gold); margin-inline-end: var(--s2); font-size: 12px; }

.graph { width: 100%; height: auto; }
.graph line { stroke: var(--gold); stroke-opacity: .35; stroke-width: 1; }
.graph circle { fill: var(--gold); }
.graph .nodes circle:not(:first-child) { fill: var(--text); opacity: .85; }
.graph .nodes circle:first-child { animation: pulse 3s ease-in-out infinite; transform-origin: center; }
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: .55; } }

.chips { display: flex; flex-wrap: wrap; gap: var(--s2); margin-top: var(--s4); justify-content: center; }
.chips span, .chips button {
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: var(--s1) var(--s3);
  color: var(--muted);
  font-size: 15px;
  background: transparent;
}
.chips button { cursor: pointer; transition: border-color .2s, color .2s; }
.chips button:hover { border-color: var(--gold); color: var(--accent); }

/* Buttons */
.actions { display: flex; flex-wrap: wrap; gap: var(--s2); justify-content: center; margin-top: var(--s5); }
.btn {
  display: inline-flex; align-items: center; justify-content: center;
  min-height: 44px;
  padding: var(--s2) var(--s4);
  border: 1px solid var(--gold);
  border-radius: 999px;
  color: var(--accent);
  background: transparent;
  cursor: pointer;
  transition: background .2s, color .2s;
}
.btn:hover { background: var(--btn-hover); }
.btn-primary { background: var(--gold); color: var(--on-gold); font-weight: 600; }
.btn-primary:hover { background: var(--gold-hover); color: var(--on-gold); }

/* Search */
.big-search {
  display: flex; gap: var(--s2); margin-top: var(--s4);
  background: var(--surface-input); border: 1px solid var(--line); border-radius: 999px;
  padding: var(--s1); align-items: center;
}
.big-search input {
  flex: 1; min-width: 0; background: transparent; border: 0; outline: none;
  padding: var(--s3) var(--s4); font-size: 18px;
}
.big-search input::placeholder, .header-search input::placeholder { color: var(--placeholder); }
.big-search input:focus { box-shadow: none; }
.search-status { min-height: 1.7em; color: var(--accent); }

/* Stats */
.stats { display: grid; grid-template-columns: repeat(5, 1fr); gap: var(--s3); text-align: center; }
.stats div { padding: var(--s4) var(--s2); border-top: 1px solid var(--gold); }
.stats strong { display: block; color: var(--accent); font-size: clamp(28px, 4vw, 44px); font-weight: 700; }
.stats span { color: var(--muted); font-size: 15px; }
.note { text-align: center; color: var(--muted); margin-top: var(--s4); font-size: 15px; }

/* Final CTA */
.final-mark { margin: 0 auto var(--s4); opacity: .95; }

/* Header */
.site-header {
  position: fixed; inset-inline: 0; top: 0; z-index: 50;
  background: var(--header-bg);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.header-inner {
  width: min(1200px, 100% - 24px); margin-inline: auto;
  display: flex; align-items: center; gap: var(--s3);
  height: 68px;
}
.brand { display: flex; align-items: center; gap: var(--s2); flex-shrink: 0; }
.brand img { width: 40px; height: 40px; }
.brand-name { font-weight: 700; color: var(--accent); letter-spacing: .06em; }
.primary-nav { display: flex; gap: var(--s3); margin-inline-start: auto; font-size: 15px; }
.primary-nav a { color: var(--muted); white-space: nowrap; }
.primary-nav a:hover { color: var(--accent); }
.header-search { position: relative; }
.header-search input {
  width: 200px; background: var(--surface); border: 1px solid var(--line);
  border-radius: 999px; padding: var(--s2) var(--s3); outline: none;
}
.header-search input:focus { border-color: var(--gold); }

.theme-toggle {
  width: 40px; height: 40px; flex-shrink: 0;
  display: inline-flex; align-items: center; justify-content: center;
  border: 1px solid var(--gold); border-radius: 999px;
  background: transparent; color: var(--accent); cursor: pointer;
  transition: background .2s;
}
.theme-toggle:hover { background: var(--btn-hover); }
.theme-toggle svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
html[data-theme="dark"] .theme-toggle .icon-moon { display: none; }
html[data-theme="light"] .theme-toggle .icon-sun { display: none; }

.lang-toggle {
  display: inline-flex; border: 1px solid var(--gold); border-radius: 999px; overflow: hidden; flex-shrink: 0;
}
.lang-toggle button {
  background: transparent; border: 0; padding: var(--s1) var(--s3);
  color: var(--accent); cursor: pointer; font-size: 14px; font-weight: 600; min-height: 36px;
}
.lang-toggle button[aria-pressed="true"], .lang-toggle button.active { background: var(--gold); color: var(--on-gold); }

/* Splash */
.splash {
  position: fixed; inset: 0; z-index: 100;
  background: var(--bg);
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: var(--s3); padding: var(--s4); text-align: center;
  transition: opacity .8s ease, visibility .8s;
  animation: splash-in 1.2s ease both;
}
.splash.hide { opacity: 0; visibility: hidden; pointer-events: none; }
.splash-logo { width: 96px; height: 96px; animation: glow 2.4s ease-in-out infinite alternate; }
.splash-name { color: var(--accent); font-size: 22px; }
.splash-tagline { color: var(--muted); letter-spacing: .04em; }
.splash-ayah { color: var(--text); max-width: 46ch; font-size: 17px; margin-top: var(--s2); opacity: 0; animation: fade-in 1.6s ease .9s forwards; }
.splash-skip {
  margin-top: var(--s4); background: transparent; border: 1px solid var(--line);
  border-radius: 999px; padding: var(--s1) var(--s3); color: var(--muted); cursor: pointer; min-height: 36px;
}
@keyframes splash-in { from { opacity: 0; } to { opacity: 1; } }
@keyframes fade-in { to { opacity: 1; } }
@keyframes glow { from { filter: drop-shadow(0 0 0 rgba(221,180,65,0)); } to { filter: drop-shadow(0 0 22px rgba(221,180,65,.45)); } }

/* Footer */
.site-footer { border-top: 1px solid var(--line); padding: var(--s6) 0; background: var(--bg); }
.footer-inner { display: flex; gap: var(--s3); align-items: flex-start; }
.footer-name { color: var(--accent); font-weight: 600; }
.footer-motto { color: var(--muted); font-size: 15px; margin-top: var(--s1); }
.footer-rights { color: var(--faint); font-size: 13px; margin-top: var(--s2); }
.footer-credit { color: var(--faint); font-size: 13px; margin-top: var(--s1); }
.footer-credit a { color: var(--accent); text-decoration: underline; }

/* Right-to-left (Arabic) — logical properties handle most flips; these cover the rest */
html[dir="rtl"] .primary-nav { margin-inline-start: auto; }
html[dir="rtl"] .lead { margin-inline: auto; }
html[dir="rtl"] .features li::before { content: "◆"; }
html[dir="rtl"] .quote blockquote { font-family: var(--font-ar-ui); }

/* Responsive */
@media (max-width: 1024px) {
  .primary-nav { display: none; }
  .header-search input { width: 150px; }
}
@media (max-width: 800px) {
  .split, .split-wide, .quote-pair, .cards-3 { grid-template-columns: 1fr; }
  .stats { grid-template-columns: repeat(2, 1fr); }
  .header-search { display: none; }
  .s { padding: var(--s7) 0; }
  .s-message { padding-top: 120px; }
  .big-search { flex-direction: column; border-radius: var(--s3); }
  .big-search input { width: 100%; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; scroll-behavior: auto !important; }
  .splash { animation: none; }
}

/* ---- Search results (index.html #search) ------------------------------------ */
.search-results { text-align: start; max-width: 760px; margin: var(--s4) auto 0; }
.search-results .small-head { font-size: 18px; color: var(--gold-text); margin: var(--s5) 0 var(--s2); }
.search-direct { margin: var(--s4) 0 0; text-align: center; }
.search-results .refs { list-style: none; padding: 0; margin: 0; display: grid; gap: var(--s2); }
.search-results .refs li { padding: var(--s2) var(--s3); border: 1px solid var(--line); border-radius: 10px; background: var(--surface); }
.search-results .refs a { color: var(--text); }
.search-results .refs a:hover { color: var(--gold-text); }
.search-hits { list-style: none; padding: 0; margin: 0; display: grid; gap: var(--s2); }
.search-hits li { border: 1px solid var(--line); border-radius: 10px; background: var(--surface); }
.search-hits a { display: grid; gap: var(--s1); padding: var(--s3); color: var(--text); }
.search-hits a:hover { border-color: var(--gold); }
.search-hits .ref { color: var(--gold-text); font-size: 13px; font-variant-numeric: tabular-nums; }
.search-hits .hit-ar { font-size: 20px; line-height: 1.9; direction: rtl; font-family: var(--font-quran); }
.search-hits .hit-tr { color: var(--muted); font-size: 15px; }

/* ---------- Share & install (share-install.js) ---------- */
[hidden] { display: none !important; }
.s-share { background: var(--surface); }
.share-logo { width: 72px; height: 72px; margin: 0 auto var(--s4); border-radius: 18px; }
.share-title { font-size: 20px; color: var(--accent); margin-top: var(--s8); }
.share-row {
  display: flex; flex-wrap: wrap; justify-content: center;
  gap: var(--s3); margin-top: var(--s4);
}
.share-btn {
  display: inline-flex; align-items: center; justify-content: center;
  min-height: 44px; padding: 10px 18px;
  border: 1px solid var(--line); border-radius: 999px;
  background: var(--bg); color: var(--text);
  font: inherit; text-decoration: none; cursor: pointer;
}
.share-btn:hover, .share-btn:focus-visible { border-color: var(--gold); color: var(--accent); }
.share-status { min-height: 1.5em; margin-top: var(--s3); color: var(--muted); }

```

---

## assets/fonts/qpc-hafs.woff2

**Purpose:** Web font

### Metadata

- Filename: `qpc-hafs.woff2`
- Extension: `.woff2`
- Size: `104.35 KB`
- SHA256: `d7ae6b285ca600cffb83751cdda44947b7be47414a598689e1f152a01ba0292a`

---

## assets/icons/apple-touch-icon.png

**Purpose:** Image asset

### Metadata

- Filename: `apple-touch-icon.png`
- Extension: `.png`
- Size: `17.51 KB`
- SHA256: `43dc99c386ac69a06ebc133baec9cedad34d517bb40fa3f59b383542124367cf`

---

## assets/icons/favicon-32.png

**Purpose:** Image asset

### Metadata

- Filename: `favicon-32.png`
- Extension: `.png`
- Size: `7.05 KB`
- SHA256: `4fb94a349d378f3222e1b1634ab7ad838fc0d1f2e4a17bb3d3f9d4c7f55a2a65`

---

## assets/icons/icon-192.png

**Purpose:** Image asset

### Metadata

- Filename: `icon-192.png`
- Extension: `.png`
- Size: `18.29 KB`
- SHA256: `42a1fc02fdb1f0e4ceef3b46a12849cfeef46e11c31df0fcc4602352c4c7ecb5`

---

## assets/icons/icon-512.png

**Purpose:** Image asset

### Metadata

- Filename: `icon-512.png`
- Extension: `.png`
- Size: `48.44 KB`
- SHA256: `7dd0844457808b11685e540de64797c35e901cd82589318b4bb192bc7ddfbd36`

---

## assets/icons/maskable-512.png

**Purpose:** Image asset

### Metadata

- Filename: `maskable-512.png`
- Extension: `.png`
- Size: `36.78 KB`
- SHA256: `54c3d7a94269f27ba5d14ca4d97da27ee451003ddd9e1af121fde9bfc17dfc28`

---

## assets/js/app.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `app.js`
- Extension: `.js`
- Size: `5.44 KB`
- SHA256: `40c1b689829241e6dc97b4be5ca030bd6bfcfaf2ceceec4639ec8365006f6cec`

### Full Content

```javascript
/* UQNS — language toggle (EN | BN | AR), RTL handling, dark/light theme, splash,
   and working search entry points (header search, main search, suggestion chips).
   Copy lives in assets/js/i18n.js; this file only applies it. */
(function () {
  var SUPPORTED_LANGS = ['en', 'bn', 'ar'];
  var THEMES = ['dark', 'light'];
  var LANG_KEY = 'uqns.lang';
  var THEME_KEY = 'uqns.theme';
  var dict = window.UQNS_I18N;

  var currentLang = 'en';
  var currentTheme = 'dark';

  function store(key) {
    try { return localStorage.getItem(key); } catch (e) { return null; }
  }
  function save(key, value) {
    try { localStorage.setItem(key, value); } catch (e) { /* storage unavailable: ignore */ }
  }
  function t(key, lang) {
    var d = dict[lang] || dict.en;
    return d[key] !== undefined ? d[key] : (dict.en[key] || '');
  }

  /* ---------- Theme ---------- */
  function systemTheme() {
    return window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
  }

  function applyTheme(theme) {
    if (THEMES.indexOf(theme) === -1) theme = 'dark';
    currentTheme = theme;
    document.documentElement.setAttribute('data-theme', theme);
    updateThemeButton();
  }

  function updateThemeButton() {
    var btn = document.getElementById('themeToggle');
    if (!btn) return;
    // Label describes the action: in dark mode the button offers light mode, and vice versa
    var label = t(currentTheme === 'dark' ? 'theme.toLight' : 'theme.toDark', currentLang);
    btn.setAttribute('aria-label', label);
    btn.setAttribute('title', label);
  }

  var themeBtn = document.getElementById('themeToggle');
  if (themeBtn) {
    themeBtn.addEventListener('click', function () {
      var next = currentTheme === 'dark' ? 'light' : 'dark';
      applyTheme(next);
      save(THEME_KEY, next); // remember only an explicit choice
    });
  }

  /* ---------- Language ---------- */
  function apply(lang) {
    if (SUPPORTED_LANGS.indexOf(lang) === -1) lang = 'en';
    currentLang = lang;
    var root = document.documentElement;
    root.lang = lang;
    root.dir = lang === 'ar' ? 'rtl' : 'ltr';

    // Text nodes
    document.querySelectorAll('[data-i18n]').forEach(function (el) {
      var text = t(el.getAttribute('data-i18n'), lang);
      el.textContent = text;
      // Hide elements whose translation is intentionally empty (e.g. no AR gloss)
      el.hidden = text === '';
    });

    // Attributes, e.g. data-i18n-attr="placeholder:search.placeholder"
    document.querySelectorAll('[data-i18n-attr]').forEach(function (el) {
      el.getAttribute('data-i18n-attr').split(';').forEach(function (pair) {
        var parts = pair.split(':');
        if (parts.length === 2) el.setAttribute(parts[0].trim(), t(parts[1].trim(), lang));
      });
    });

    // Suggestion chips, e.g. data-i18n-list="s10.chips" — rendered as real buttons
    document.querySelectorAll('[data-i18n-list]').forEach(function (el) {
      var items = t(el.getAttribute('data-i18n-list'), lang).split(/[,،]\s*/);
      el.innerHTML = '';
      items.forEach(function (item) {
        if (!item) return;
        var b = document.createElement('button');
        b.type = 'button';
        b.textContent = item;
        el.appendChild(b);
      });
    });

    // Document title and description
    // Pages can use their own title/description keys, e.g. <body data-title-key="reader.title">
    var titleKey = document.body.getAttribute('data-title-key') || 'meta.title';
    var descKey = document.body.getAttribute('data-desc-key') || 'meta.description';
    document.title = t(titleKey, lang);
    var meta = document.querySelector('meta[name="description"]');
    if (meta) meta.setAttribute('content', t(descKey, lang));

    // Language toggle state
    document.querySelectorAll('[data-lang]').forEach(function (btn) {
      var active = btn.getAttribute('data-lang') === lang;
      btn.setAttribute('aria-pressed', active ? 'true' : 'false');
      btn.classList.toggle('active', active);
    });

    // Keep the search status message in the active language
    updateThemeButton();
    save(LANG_KEY, lang);
    // Let page scripts (e.g. the reader) react to a language switch
    document.dispatchEvent(new CustomEvent('uqns:lang', { detail: { lang: lang } }));
  }

  document.querySelectorAll('[data-lang]').forEach(function (btn) {
    btn.addEventListener('click', function () { apply(btn.getAttribute('data-lang')); });
  });

  /* ---------- Splash: auto-hide after a short moment, or on click/skip ---------- */
  var splash = document.getElementById('splash');
  function hideSplash() {
    if (!splash || splash.classList.contains('hide')) return;
    splash.classList.add('hide');
    splash.setAttribute('aria-hidden', 'true');
  }
  var skip = document.getElementById('splashSkip');
  if (skip) skip.addEventListener('click', hideSplash);
  if (splash) splash.addEventListener('click', hideSplash);
  setTimeout(hideSplash, 3000);

  /* ---------- Initial state ---------- */
  // Theme: saved explicit choice, else the device's light/dark preference, else dark
  var savedTheme = store(THEME_KEY);
  applyTheme(THEMES.indexOf(savedTheme) !== -1 ? savedTheme : systemTheme());

  // Language: saved choice, else browser language (bn/ar), else English
  var initial = store(LANG_KEY);
  if (!initial || SUPPORTED_LANGS.indexOf(initial) === -1) {
    var nav = (navigator.language || 'en').slice(0, 2).toLowerCase();
    initial = SUPPORTED_LANGS.indexOf(nav) !== -1 ? nav : 'en';
  }
  apply(initial);
})();

```

---

## assets/js/bottom-nav.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `bottom-nav.js`
- Extension: `.js`
- Size: `10.49 KB`
- SHA256: `0f233b892aca1c47ff1e531adb87949919bd73083c12a31ab99df742c2f1c0fa`

### Full Content

```javascript
/* UQNS bottom navigation (phones and small tablets): Home · Read · Search · Knowledge Graph · Menu.
   Self-contained: injects its own CSS, follows the site's theme variables and the EN/BN/AR language setting (uqns.lang). */
(function () {
  "use strict";
  var cs = document.currentScript || document.querySelector('script[src*="bottom-nav.js"]');
  var ROOT = new URL("../../", cs.src).href, RP = new URL(ROOT).pathname, P = location.pathname;
  var HOME = P === RP || P === RP + "index.html";
  var BASE = (P.indexOf(RP + "quran-reader/") === 0 || P === RP + "reader.html" || P === RP + "mushaf.html") ? "read" : HOME ? "home" : "";
  var T = {
    en: { bar: { home: "Home", read: "Read", search: "Search", graph: "Graph", menu: "Menu" },
      full: { home: "Home", read: "Read the Qur'an", search: "Search the Qur'an", graph: "Explore Knowledge Graph", menu: "Menu" },
      menu: ["Read the Qur'an", "Mushaf pages", "Navigate", "Discover", "Research & graph", "Tafseer", "Resources", "Community", "Install & share", "About"] },
    bn: { bar: { home: "হোম", read: "পড়ুন", search: "খুঁজুন", graph: "নলেজ গ্রাফ", menu: "মেনু" },
      full: { home: "হোম", read: "কুরআন পড়ুন", search: "কুরআনে খুঁজুন", graph: "নলেজ গ্রাফ দেখুন", menu: "মেনু" },
      menu: ["কুরআন পড়ুন", "মুসহাফের পৃষ্ঠা", "নেভিগেট", "আবিষ্কার", "গবেষণা ও গ্রাফ", "তাফসীর", "রিসোর্স", "কমিউনিটি", "ইনস্টল ও শেয়ার", "পরিচিতি"] },
    ar: { bar: { home: "الرئيسية", read: "اقرأ", search: "ابحث", graph: "المعرفة", menu: "القائمة" },
      full: { home: "الرئيسية", read: "اقرأ القرآن", search: "ابحث في القرآن", graph: "استكشف الرسم المعرفي", menu: "القائمة" },
      menu: ["اقرأ القرآن", "صفحات المصحف", "التصفح", "اكتشف", "البحث والرسم المعرفي", "التفسير", "المصادر", "المجتمع", "التثبيت والمشاركة", "عن المشروع"] }
  };
  var LINKS = ["quran-reader/", "mushaf.html", "#navigate", "#discover", "#research", "#tafseer", "#resources", "#community", "install.html", "#about"];
  var IC = {
    home: '<path d="M3 11.5 12 4l9 7.5"/><path d="M5.5 10v9.5h13V10"/><path d="M10 19.5v-5h4v5"/>',
    read: '<path d="M12 6.5C10.5 5 8 4.5 4 4.5v13c4 0 6.5.5 8 2 1.5-1.5 4-2 8-2v-13c-4 0-6.5.5-8 2z"/><path d="M12 6.5v13"/>',
    search: '<circle cx="10.5" cy="10.5" r="6"/><path d="m15 15 5.5 5.5"/>',
    graph: '<circle cx="6" cy="7" r="2.2"/><circle cx="18" cy="6" r="2.2"/><circle cx="12" cy="18" r="2.2"/><circle cx="19" cy="15" r="1.6"/><path d="m8 7.6 8-1.1M7.2 9l3.7 7M14.2 17.3l3.7-1.4M18.4 8.2l.4 5.3"/>',
    menu: '<path d="M4 7h16M4 12h16M4 17h16"/>'
  };
  var KEYS = ["home", "read", "search", "graph"], cur = BASE;
  var lang = function () { var l = document.documentElement.lang; if (!T[l]) { try { l = localStorage.getItem("uqns.lang"); } catch (e) {} } return T[l] ? l : "en"; };
  var esc = function (s) { return String(s).replace(/[&<>"']/g, function (c) { return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]; }); };
  var smooth = function () { return matchMedia("(prefers-reduced-motion:reduce)").matches ? "auto" : "smooth"; };
  var css = ".uqb,.uqs,.uqp{display:none}@media(max-width:1024px) and (min-height:421px){" +
    ":root{--uqh:64px}html body{box-sizing:border-box;padding-bottom:calc(var(--uqh) + env(safe-area-inset-bottom,0px))!important}" +
    ".uqb{position:fixed;inset-inline:0;bottom:0;z-index:55;display:flex;align-items:stretch;justify-content:space-around;height:calc(var(--uqh) + env(safe-area-inset-bottom,0px));padding:0 4px env(safe-area-inset-bottom,0px);box-sizing:border-box;background:var(--header-bg,var(--bar,#141414));-webkit-backdrop-filter:blur(16px) saturate(1.5);backdrop-filter:blur(16px) saturate(1.5);border-top:1px solid var(--line,#3a3b3f);box-shadow:0 -8px 28px rgba(0,0,0,.22)}" +
    ".uqb a,.uqb button{flex:1 1 0;max-width:104px;min-width:0;height:var(--uqh);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;padding:0 2px;margin:0;background:none;border:0;color:var(--muted,#a29d92);font:600 10.5px/1.15 var(--font,system-ui,sans-serif);text-decoration:none;cursor:pointer;-webkit-tap-highlight-color:transparent;letter-spacing:.01em}" +
    ".uqi{width:56px;height:30px;border-radius:15px;display:grid;place-items:center;transition:background .22s,color .22s,transform .15s}.uqi svg{width:23px;height:23px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;transition:stroke-width .2s}" +
    ".uqt{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.uqb :active .uqi{transform:scale(.9)}" +
    ".uqb [aria-current=page],.uqb [aria-expanded=true]{color:var(--accent,#ddb441);font-weight:700}.uqb [aria-current=page] .uqi,.uqb [aria-expanded=true] .uqi{background:var(--glow,var(--accent-soft,rgba(221,180,65,.16)))}.uqb [aria-current=page] svg,.uqb [aria-expanded=true] svg{stroke-width:2.15}" +
    ".uqb a:focus-visible,.uqb button:focus-visible,.uqp a:focus-visible{outline:2px solid var(--accent,#ddb441);outline-offset:-3px;border-radius:12px}" +
    ".uqs{display:block;position:fixed;inset:0;z-index:53;background:rgba(0,0,0,.5);opacity:0;visibility:hidden;transition:opacity .2s,visibility .2s}" +
    ".uqp{display:block;position:fixed;inset-inline:0;bottom:calc(var(--uqh) + env(safe-area-inset-bottom,0px));z-index:54;max-height:70vh;overflow:auto;box-sizing:border-box;padding:8px 14px 16px;background:var(--surface,var(--bar,#141414));color:var(--text,var(--ink,#f5f5f5));border:1px solid var(--line,#3a3b3f);border-bottom:0;border-radius:22px 22px 0 0;box-shadow:0 -16px 40px rgba(0,0,0,.35);transform:translateY(110%);visibility:hidden;transition:transform .26s ease,visibility .26s;font-family:var(--font,system-ui,sans-serif)}" +
    ".uq-o .uqs{opacity:1;visibility:visible}.uq-o .uqp{transform:none;visibility:visible}.uqg{width:40px;height:4px;border-radius:2px;background:var(--line,#3a3b3f);margin:2px auto 10px}" +
    ".uql{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;max-width:640px;margin:auto}.uql a{display:flex;align-items:center;gap:10px;min-height:48px;padding:10px 12px;border:1px solid var(--line,#3a3b3f);border-radius:14px;color:inherit;text-decoration:none;font-size:15px;line-height:1.3}" +
    ".uql a:before{content:'';flex:none;width:7px;height:7px;border-radius:50%;background:var(--accent,#ddb441)}.uql a:active{background:var(--glow,var(--accent-soft,rgba(221,180,65,.16)))}" +
    "}@media(prefers-reduced-motion:reduce){.uqi,.uqi svg,.uqs,.uqp{transition:none!important}}";
  var st = document.createElement("style"); st.textContent = css; document.head.appendChild(st);
  var box = document.createElement("div");
  box.innerHTML = '<div class="uqs"></div><div class="uqp" id="uqp" role="region"><div class="uqg"></div><div class="uql"></div></div><nav class="uqb" aria-label="Quick"></nav>';
  document.body.appendChild(box);
  var bar = box.querySelector(".uqb"), sheet = box.querySelector(".uqp"), list = box.querySelector(".uql");
  var ico = function (k) { return '<span class="uqi"><svg viewBox="0 0 24 24" aria-hidden="true">' + IC[k] + "</svg></span>"; };
  var HREF = { home: "./", read: "quran-reader/", search: "#search", graph: "#research" };
  bar.innerHTML = KEYS.map(function (k) { return '<a data-k="' + k + '" href="' + esc(new URL(HREF[k], ROOT).href) + '">' + ico(k) + '<span class="uqt"></span></a>'; }).join("") +
    '<button type="button" data-k="menu" aria-expanded="false" aria-controls="uqp">' + ico("menu") + '<span class="uqt"></span></button>';
  function labels() {
    var l = T[lang()];
    bar.querySelectorAll("[data-k]").forEach(function (el) { var k = el.dataset.k; el.querySelector(".uqt").textContent = l.bar[k]; el.setAttribute("aria-label", l.full[k]); el.title = l.full[k]; });
    list.innerHTML = LINKS.map(function (h, i) { return '<a href="' + esc(new URL(h, ROOT).href) + '">' + esc(l.menu[i]) + "</a>"; }).join("");
    sheet.setAttribute("aria-label", l.full.menu);
  }
  function sync() { bar.querySelectorAll("a[data-k]").forEach(function (a) { a.toggleAttribute("aria-current", a.dataset.k === cur); if (a.dataset.k === cur) a.setAttribute("aria-current", "page"); }); }
  function setCur(k) { cur = k; sync(); }
  function open(o, focus) {
    box.classList.toggle("uq-o", o); bar.querySelector("button").setAttribute("aria-expanded", String(o));
    if (o) { var f = list.querySelector("a"); if (f) f.focus({ preventScroll: true }); } else if (focus) bar.querySelector("button").focus();
  }
  bar.addEventListener("click", function (e) {
    var b = e.target.closest("button"); if (b) { open(!box.classList.contains("uq-o"), true); return; }
    var a = e.target.closest("a[data-k]"); if (!a) return; open(false, false);
    if (!HOME) return; var k = a.dataset.k;
    if (k === "home") { e.preventDefault(); scrollTo({ top: 0, behavior: smooth() }); history.replaceState(null, "", location.pathname + location.search); setCur("home"); }
    else if (k === "search" || k === "graph") {
      var t = document.getElementById(k === "search" ? "search" : "research"); if (!t) return;
      e.preventDefault(); t.scrollIntoView({ behavior: smooth() }); history.replaceState(null, "", "#" + t.id); setCur(k);
      var inp = k === "search" && t.querySelector("input"); if (inp) setTimeout(function () { inp.focus({ preventScroll: true }); }, 500);
    }
  });
  box.querySelector(".uqs").addEventListener("click", function () { open(false, true); });
  list.addEventListener("click", function () { open(false, false); });
  document.addEventListener("keydown", function (e) { if (e.key === "Escape" && box.classList.contains("uq-o")) open(false, true); });
  new MutationObserver(labels).observe(document.documentElement, { attributes: true, attributeFilter: ["lang"] });
  if (HOME && "IntersectionObserver" in window) {
    var seen = {}, io = new IntersectionObserver(function (es) {
      es.forEach(function (e) { seen[e.target.id] = e.isIntersecting; });
      var k = seen.search ? "search" : seen.research ? "graph" : "home"; if (k !== cur) setCur(k);
    }, { rootMargin: "-40% 0px -50% 0px" });
    ["search", "research"].forEach(function (id) { var s = document.getElementById(id); if (s) io.observe(s); });
  }
  labels(); sync();
})();

```

---

## assets/js/bottom-nav1.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `bottom-nav1.js`
- Extension: `.js`
- Size: `10.49 KB`
- SHA256: `5e62101af7cadc056dd5c9015e8d9f015f4b65be1f56399d08cbb4791f5ecff0`

### Full Content

```javascript
/* UQNS bottom navigation (phones and small tablets): Home · Read · Search · Knowledge Graph · Menu.
   Self-contained: injects its own CSS, follows the site's theme variables and the EN/BN/AR language setting (uqns.lang). */
(function () {
  "use strict";
  var cs = document.currentScript || document.querySelector('script[src*="bottom-nav.js"]');
  var ROOT = new URL("../../", cs.src).href, RP = new URL(ROOT).pathname, P = location.pathname;
  var HOME = P === RP || P === RP + "index.html";
  var BASE = (P.indexOf(RP + "quran-reader/") === 0 || P === RP + "reader.html" || P === RP + "mushaf.html") ? "read" : HOME ? "home" : "";
  var T = {
    en: { bar: { home: "Home", read: "Read", search: "Search", graph: "Graph", menu: "Menu" },
      full: { home: "Home", read: "Read the Qur'an", search: "Search the Qur'an", graph: "Explore Knowledge Graph", menu: "Menu" },
      menu: ["Read the Qur'an", "Mushaf pages", "Navigate", "Discover", "Research & graph", "Tafseer", "Resources", "Community", "Install & share", "About"] },
    bn: { bar: { home: "হোম", read: "পড়ুন", search: "খুঁজুন", graph: "নলেজ গ্রাফ", menu: "মেনু" },
      full: { home: "হোম", read: "কুরআন পড়ুন", search: "কুরআনে খুঁজুন", graph: "নলেজ গ্রাফ দেখুন", menu: "মেনু" },
      menu: ["কুরআন পড়ুন", "মুসহাফের পৃষ্ঠা", "নেভিগেট", "আবিষ্কার", "গবেষণা ও গ্রাফ", "তাফসীর", "রিসোর্স", "কমিউনিটি", "ইনস্টল ও শেয়ার", "পরিচিতি"] },
    ar: { bar: { home: "الرئيسية", read: "اقرأ", search: "ابحث", graph: "المعرفة", menu: "القائمة" },
      full: { home: "الرئيسية", read: "اقرأ القرآن", search: "ابحث في القرآن", graph: "استكشف الرسم المعرفي", menu: "القائمة" },
      menu: ["اقرأ القرآن", "صفحات المصحف", "التصفح", "اكتشف", "البحث والرسم المعرفي", "التفسير", "المصادر", "المجتمع", "التثبيت والمشاركة", "عن المشروع"] }
  };
  var LINKS = ["quran-reader/", "mushaf.html", "#navigate", "#discover", "#research", "#tafseer", "#resources", "#community", "#get-app", "#about"];
  var IC = {
    home: '<path d="M3 11.5 12 4l9 7.5"/><path d="M5.5 10v9.5h13V10"/><path d="M10 19.5v-5h4v5"/>',
    read: '<path d="M12 6.5C10.5 5 8 4.5 4 4.5v13c4 0 6.5.5 8 2 1.5-1.5 4-2 8-2v-13c-4 0-6.5.5-8 2z"/><path d="M12 6.5v13"/>',
    search: '<circle cx="10.5" cy="10.5" r="6"/><path d="m15 15 5.5 5.5"/>',
    graph: '<circle cx="6" cy="7" r="2.2"/><circle cx="18" cy="6" r="2.2"/><circle cx="12" cy="18" r="2.2"/><circle cx="19" cy="15" r="1.6"/><path d="m8 7.6 8-1.1M7.2 9l3.7 7M14.2 17.3l3.7-1.4M18.4 8.2l.4 5.3"/>',
    menu: '<path d="M4 7h16M4 12h16M4 17h16"/>'
  };
  var KEYS = ["home", "read", "search", "graph"], cur = BASE;
  var lang = function () { var l = document.documentElement.lang; if (!T[l]) { try { l = localStorage.getItem("uqns.lang"); } catch (e) {} } return T[l] ? l : "en"; };
  var esc = function (s) { return String(s).replace(/[&<>"']/g, function (c) { return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]; }); };
  var smooth = function () { return matchMedia("(prefers-reduced-motion:reduce)").matches ? "auto" : "smooth"; };
  var css = ".uqb,.uqs,.uqp{display:none}@media(max-width:1024px) and (min-height:421px){" +
    ":root{--uqh:64px}html body{box-sizing:border-box;padding-bottom:calc(var(--uqh) + env(safe-area-inset-bottom,0px))!important}" +
    ".uqb{position:fixed;inset-inline:0;bottom:0;z-index:55;display:flex;align-items:stretch;justify-content:space-around;height:calc(var(--uqh) + env(safe-area-inset-bottom,0px));padding:0 4px env(safe-area-inset-bottom,0px);box-sizing:border-box;background:var(--header-bg,var(--bar,#141414));-webkit-backdrop-filter:blur(16px) saturate(1.5);backdrop-filter:blur(16px) saturate(1.5);border-top:1px solid var(--line,#3a3b3f);box-shadow:0 -8px 28px rgba(0,0,0,.22)}" +
    ".uqb a,.uqb button{flex:1 1 0;max-width:104px;min-width:0;height:var(--uqh);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;padding:0 2px;margin:0;background:none;border:0;color:var(--muted,#a29d92);font:600 10.5px/1.15 var(--font,system-ui,sans-serif);text-decoration:none;cursor:pointer;-webkit-tap-highlight-color:transparent;letter-spacing:.01em}" +
    ".uqi{width:56px;height:30px;border-radius:15px;display:grid;place-items:center;transition:background .22s,color .22s,transform .15s}.uqi svg{width:23px;height:23px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;transition:stroke-width .2s}" +
    ".uqt{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.uqb :active .uqi{transform:scale(.9)}" +
    ".uqb [aria-current=page],.uqb [aria-expanded=true]{color:var(--accent,#ddb441);font-weight:700}.uqb [aria-current=page] .uqi,.uqb [aria-expanded=true] .uqi{background:var(--glow,var(--accent-soft,rgba(221,180,65,.16)))}.uqb [aria-current=page] svg,.uqb [aria-expanded=true] svg{stroke-width:2.15}" +
    ".uqb a:focus-visible,.uqb button:focus-visible,.uqp a:focus-visible{outline:2px solid var(--accent,#ddb441);outline-offset:-3px;border-radius:12px}" +
    ".uqs{display:block;position:fixed;inset:0;z-index:53;background:rgba(0,0,0,.5);opacity:0;visibility:hidden;transition:opacity .2s,visibility .2s}" +
    ".uqp{display:block;position:fixed;inset-inline:0;bottom:calc(var(--uqh) + env(safe-area-inset-bottom,0px));z-index:54;max-height:70vh;overflow:auto;box-sizing:border-box;padding:8px 14px 16px;background:var(--surface,var(--bar,#141414));color:var(--text,var(--ink,#f5f5f5));border:1px solid var(--line,#3a3b3f);border-bottom:0;border-radius:22px 22px 0 0;box-shadow:0 -16px 40px rgba(0,0,0,.35);transform:translateY(110%);visibility:hidden;transition:transform .26s ease,visibility .26s;font-family:var(--font,system-ui,sans-serif)}" +
    ".uq-o .uqs{opacity:1;visibility:visible}.uq-o .uqp{transform:none;visibility:visible}.uqg{width:40px;height:4px;border-radius:2px;background:var(--line,#3a3b3f);margin:2px auto 10px}" +
    ".uql{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;max-width:640px;margin:auto}.uql a{display:flex;align-items:center;gap:10px;min-height:48px;padding:10px 12px;border:1px solid var(--line,#3a3b3f);border-radius:14px;color:inherit;text-decoration:none;font-size:15px;line-height:1.3}" +
    ".uql a:before{content:'';flex:none;width:7px;height:7px;border-radius:50%;background:var(--accent,#ddb441)}.uql a:active{background:var(--glow,var(--accent-soft,rgba(221,180,65,.16)))}" +
    "}@media(prefers-reduced-motion:reduce){.uqi,.uqi svg,.uqs,.uqp{transition:none!important}}";
  var st = document.createElement("style"); st.textContent = css; document.head.appendChild(st);
  var box = document.createElement("div");
  box.innerHTML = '<div class="uqs"></div><div class="uqp" id="uqp" role="region"><div class="uqg"></div><div class="uql"></div></div><nav class="uqb" aria-label="Quick"></nav>';
  document.body.appendChild(box);
  var bar = box.querySelector(".uqb"), sheet = box.querySelector(".uqp"), list = box.querySelector(".uql");
  var ico = function (k) { return '<span class="uqi"><svg viewBox="0 0 24 24" aria-hidden="true">' + IC[k] + "</svg></span>"; };
  var HREF = { home: "./", read: "quran-reader/", search: "#search", graph: "#research" };
  bar.innerHTML = KEYS.map(function (k) { return '<a data-k="' + k + '" href="' + esc(new URL(HREF[k], ROOT).href) + '">' + ico(k) + '<span class="uqt"></span></a>'; }).join("") +
    '<button type="button" data-k="menu" aria-expanded="false" aria-controls="uqp">' + ico("menu") + '<span class="uqt"></span></button>';
  function labels() {
    var l = T[lang()];
    bar.querySelectorAll("[data-k]").forEach(function (el) { var k = el.dataset.k; el.querySelector(".uqt").textContent = l.bar[k]; el.setAttribute("aria-label", l.full[k]); el.title = l.full[k]; });
    list.innerHTML = LINKS.map(function (h, i) { return '<a href="' + esc(new URL(h, ROOT).href) + '">' + esc(l.menu[i]) + "</a>"; }).join("");
    sheet.setAttribute("aria-label", l.full.menu);
  }
  function sync() { bar.querySelectorAll("a[data-k]").forEach(function (a) { a.toggleAttribute("aria-current", a.dataset.k === cur); if (a.dataset.k === cur) a.setAttribute("aria-current", "page"); }); }
  function setCur(k) { cur = k; sync(); }
  function open(o, focus) {
    box.classList.toggle("uq-o", o); bar.querySelector("button").setAttribute("aria-expanded", String(o));
    if (o) { var f = list.querySelector("a"); if (f) f.focus({ preventScroll: true }); } else if (focus) bar.querySelector("button").focus();
  }
  bar.addEventListener("click", function (e) {
    var b = e.target.closest("button"); if (b) { open(!box.classList.contains("uq-o"), true); return; }
    var a = e.target.closest("a[data-k]"); if (!a) return; open(false, false);
    if (!HOME) return; var k = a.dataset.k;
    if (k === "home") { e.preventDefault(); scrollTo({ top: 0, behavior: smooth() }); history.replaceState(null, "", location.pathname + location.search); setCur("home"); }
    else if (k === "search" || k === "graph") {
      var t = document.getElementById(k === "search" ? "search" : "research"); if (!t) return;
      e.preventDefault(); t.scrollIntoView({ behavior: smooth() }); history.replaceState(null, "", "#" + t.id); setCur(k);
      var inp = k === "search" && t.querySelector("input"); if (inp) setTimeout(function () { inp.focus({ preventScroll: true }); }, 500);
    }
  });
  box.querySelector(".uqs").addEventListener("click", function () { open(false, true); });
  list.addEventListener("click", function () { open(false, false); });
  document.addEventListener("keydown", function (e) { if (e.key === "Escape" && box.classList.contains("uq-o")) open(false, true); });
  new MutationObserver(labels).observe(document.documentElement, { attributes: true, attributeFilter: ["lang"] });
  if (HOME && "IntersectionObserver" in window) {
    var seen = {}, io = new IntersectionObserver(function (es) {
      es.forEach(function (e) { seen[e.target.id] = e.isIntersecting; });
      var k = seen.search ? "search" : seen.research ? "graph" : "home"; if (k !== cur) setCur(k);
    }, { rootMargin: "-40% 0px -50% 0px" });
    ["search", "research"].forEach(function (id) { var s = document.getElementById(id); if (s) io.observe(s); });
  }
  labels(); sync();
})();

```

---

## assets/js/data-loader.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `data-loader.js`
- Extension: `.js`
- Size: `1.81 KB`
- SHA256: `a164068896cfa220ea2f6fcb9dfdc17fbada264c557af64fa4b611c4cfc89676`

### Full Content

```javascript
/* UQNS — shared on-demand loader for the Qur'anic data used by the home page and search.
   Each file is added with a <script> tag once (works from file://). Large files are
   only fetched when a feature needs them. */
(function () {
  var FILES = {
    meta: 'data/quran-data.js',
    text: 'data/quran-text/uthmani.js',
    tr: { en: { id: 'en.yusufali', file: 'data/quran-translations/en.yusufali.js' },
          bn: { id: 'bn.bengali', file: 'data/quran-translations/bn.bengali.js' } }
  };
  var pending = {};

  function load(src, ready) {
    if (ready()) return Promise.resolve();
    if (pending[src]) return pending[src];
    pending[src] = new Promise(function (resolve, reject) {
      var s = document.createElement('script');
      s.src = src;
      s.onload = function () { ready() ? resolve() : reject(new Error('empty ' + src)); };
      s.onerror = function () { reject(new Error('failed ' + src)); };
      document.head.appendChild(s);
    }).catch(function (err) { delete pending[src]; throw err; });
    return pending[src];
  }

  function meta() {
    return load(FILES.meta, function () { return !!window.QuranData; });
  }
  function text() {
    return meta().then(function () {
      return load(FILES.text, function () { return !!(window.QuranText && window.QuranText.uthmani); });
    }).then(function () { return window.QuranText.uthmani; });
  }
  // Returns the translation object for en / bn, or null for languages without a file (ar).
  function translation(lang) {
    var f = FILES.tr[lang];
    if (!f) return Promise.resolve(null);
    return load(f.file, function () {
      return !!(window.QuranTranslations && window.QuranTranslations[f.id]);
    }).then(function () { return window.QuranTranslations[f.id]; });
  }

  window.UQNS_DATA_LOADER = { meta: meta, text: text, translation: translation };
})();

```

---

## assets/js/home-quotes.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `home-quotes.js`
- Extension: `.js`
- Size: `2.07 KB`
- SHA256: `c153873037011fbdbffa30eebce62f9e63d119d04e72f2fc3b06346b669f1bc6`

### Full Content

```javascript
/* UQNS — fills the Qur'an verses on the home page from the data files.
   Elements with data-ref="s:a" and data-kind ("ar", "verse" or "tr"; see paint()).
   The i18n text stays as the fallback if data cannot be loaded. */
(function () {
  var L = window.UQNS_DATA_LOADER;
  var els = Array.prototype.slice.call(document.querySelectorAll('[data-ref][data-kind]'));
  if (!els.length || !L) return;

  var started = false, dataReady = false;

  function lang() { return document.documentElement.lang || 'en'; }

  // kind "ar"     -> always the Arabic text
  // kind "verse"  -> Arabic in ar, translation in en / bn
  // kind "tr"     -> translation line; hidden in ar (the Arabic is shown above it)
  function paint(lg, uthmani, tr) {
    els.forEach(function (el) {
      var key = el.getAttribute('data-ref');
      var kind = el.getAttribute('data-kind');
      if (kind === 'tr' && lg === 'ar') { el.hidden = true; return; }
      var useArabic = kind === 'ar' || (kind === 'verse' && lg === 'ar');
      var value = useArabic ? uthmani[key] : (tr ? tr[key] : null);
      if (!value) return; // keep the i18n fallback
      el.textContent = value;
      el.setAttribute('lang', useArabic ? 'ar' : lg);
      el.hidden = false;
    });
  }

  function refresh() {
    var lg = lang();
    Promise.all([L.text(), L.translation(lg)]).then(function (res) {
      dataReady = true;
      paint(lg, res[0], res[1]);
    }).catch(function () { /* fallback text stays */ });
  }

  function start() {
    if (started) return;
    started = true;
    refresh();
  }

  // Load only when the verses are close to the viewport.
  if ('IntersectionObserver' in window) {
    var io = new IntersectionObserver(function (entries) {
      if (entries.some(function (e) { return e.isIntersecting; })) { io.disconnect(); start(); }
    }, { rootMargin: '600px 0px' });
    els.forEach(function (el) { io.observe(el); });
  } else {
    start();
  }

  // Re-fill in the new language after the page re-applies its copy.
  document.addEventListener('uqns:lang', function () {
    if (dataReady) refresh(); else start();
  });
})();

```

---

## assets/js/i18n.copy.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `i18n.copy.js`
- Extension: `.js`
- Size: `42.09 KB`
- SHA256: `0fec69870b81413b4ab8dcc0027c9165eaca011e2e2c5efaf0f70a123ab28fc0`

### Full Content

```javascript
/* UQNS — UI and homepage copy. Keys are shared by en, bn and ar.
   Quranic text: taken from the UQNS README (translations) and the
   official Arabic verse/hadith wording. Verify before publishing. */
window.UQNS_I18N = {
  en: {
    "reader.title": "Qur'an Reader · UQNS",
    "reader.verses.few": "verses",
    "reader.desc": "Read the Qur'an by sura, juz, hizb or page, with the Uthmani or Simple text and a translation or tafsir.",
    "reader.navBy": "Browse by",
    "reader.mode.sura": "Sura",
    "reader.mode.juz": "Juz",
    "reader.mode.hizb": "Hizb",
    "reader.mode.page": "Page",
    "reader.goto": "Go to",
    "reader.prev": "Previous",
    "reader.next": "Next",
    "reader.text": "Arabic text",
    "reader.script.uthmani": "Uthmani",
    "reader.script.simple": "Simple",
    "reader.tr.label": "Translation or tafsir",
    "reader.tr.none": "None",
    "reader.tr.groupT": "Translations",
    "reader.tr.groupF": "Tafsir",
    "reader.loading": "Loading…",
    "reader.error": "Could not load the data file. Check that the data folder is next to reader.html.",
    "reader.retry": "Try again",
    "reader.verses": "verses",
    "reader.meccan": "Meccan",
    "reader.medinan": "Medinan",
    "reader.sajda": "Prostration",
    "reader.source": "Source",
    "footer.credit": "Quran text and metadata: MJ QN Quran Navigator Project, CC BY 3.0 ·",
    "theme.label": "Theme", "theme.toLight": "Switch to light mode", "theme.toDark": "Switch to dark mode",
    "search.pending": "Search index is not connected yet. It will appear here in Phase 1.",
    "search.loading": "Loading the Qur'an data…",
    "nav.mushaf": "Mushaf",
    "mushaf.title": "Mushaf · UQNS",
    "mushaf.desc": "Madinah Mushaf page by page and juz by juz, with recitation for memorisation.",
    "mushaf.pageAlt": "Mushaf page {n}",
    "mushaf.pageOf": "Page {n} / {total}",
    "mushaf.juz": "Juz {n}",
    "mushaf.pages": "Pages {from}–{to}",
    "mushaf.surahStarts": "Surah {name} begins",
    "mushaf.juzList": "Juz",
    "mushaf.audio": "Recitation",
    "mushaf.play": "Play",
    "mushaf.pause": "Pause",
    "mushaf.paused": "Paused",
    "mushaf.playPage": "Play this page",
    "mushaf.audioReady": "Choose a reciter and press play",
    "mushaf.audioLoading": "Loading…",
    "mushaf.audioError": "Audio could not be played. Check your connection, or try another reciter.",
    "mushaf.qari": "Reciter",
    "mushaf.style": "Style",
    "mushaf.murattal": "Murattal (normal)",
    "mushaf.mujawwad": "Mujawwad (slow)",
    "mushaf.speed": "Speed",
    "mushaf.repeatAyah": "Repeat each ayah",
    "mushaf.repeatPage": "Repeat the page",
    "mushaf.pdf": "Open this page as PDF",
    "mushaf.missing": "This page image has not been added yet.",
    "mushaf.next": "Next page",
    "mushaf.prev": "Previous page",
    "mushaf.go": "Go",
    "mushaf.close": "Close",
    "mushaf.prevAyah": "Previous ayah",
    "mushaf.nextAyah": "Next ayah",
    "mushaf.jump": "Go to page (1–604)",
    "search.count": "{n} results",
    "search.countOf": "Showing {n} of {total} results",
    "search.none": "No results for “{q}”.",
    "search.error": "The Qur'an data could not be loaded. Refresh the page and try again.",
    "search.open": "Open {ref}",
    "search.enterQuery": "Type a word, a surah name, or a reference such as 2:255.",
    "search.surahsHead": "Surahs", "search.versesHead": "Ayahs",
    "s13.eyebrow": "Research", "s13.headline": "Explore the Knowledge Graph",
    "s13.text": "Verses, themes and references linked as one network. Research tools are being built in stages.",
    "s13.c1t": "Cross-references", "s13.c1d": "Verses that share a theme, a word or a root, linked to each other.",
    "s13.c2t": "Thematic index", "s13.c2d": "Browse by topic and move from a topic to every verse about it.",
    "s13.c3t": "Named sources", "s13.c3d": "Every claim should trace back to a named source you can check.",
    "meta.title": "UQNS · Universal Qur'an Navigation System",
    "meta.description": "A Digital Entrance into the Qur'an — read, search, research and reflect.",
    "nav.read": "Read", "nav.navigate": "Navigate", "nav.discover": "Discover", "nav.research": "Research",
    "nav.tafseer": "Tafseer", "nav.resources": "Resources", "nav.community": "Community", "nav.about": "About",
    "search.placeholder": "Search anything in the Qur'an…", "search.button": "Search",
    "lang.label": "Language",
    "splash.name": "Universal Qur'an Navigation System",
    "splash.tagline": "From Revelation to Understanding",
    "splash.ayah": "This is the Book about which there is no doubt, a guidance for mankind.",
    "splash.skip": "Skip",
    "s1.eyebrow": "A Message To Humanity",
    "s1.headline": "The Qur'an Was Revealed For Humanity",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "O Humankind",
    "s1.text": "A timeless message for every nation, every language, every generation.",
    "s1.ayahLabel": "Selected Ayah · Qur'an 2:185",
    "s1.ayah": "The Qur'an was revealed as guidance for mankind.",
    "s1.hadithLabel": "Related Hadith",
    "s1.hadith": "The best among you are those who learn the Qur'an and teach it.",
    "s1.cta1": "Read Qur'an", "s1.cta2": "Explore Knowledge", "s1.cta3": "Begin Research",
    "s2.eyebrow": "Why Should Humanity Study The Qur'an?",
    "s2.headline": "Knowledge Begins With Revelation",
    "s2.ayahLabel": "Featured Ayah · Qur'an 96:1–5",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "Read in the name of your Lord.",
    "s2.hadithLabel": "Featured Hadith",
    "s2.hadith": "Seeking knowledge is an obligation upon every Muslim.",
    "s2.c1t": "Self Understanding", "s2.c1d": "Discover who you are.",
    "s2.c2t": "Purpose", "s2.c2d": "Understand why you exist.",
    "s2.c3t": "Wisdom", "s2.c3d": "Learn how to live.",
    "s2.c4t": "Guidance", "s2.c4d": "Find direction in life.",
    "s2.c5t": "Character", "s2.c5d": "Develop noble conduct.",
    "s2.c6t": "Civilization", "s2.c6d": "Build better societies.",
    "s3.eyebrow": "The Qur'an As a Living Knowledge Network",
    "s3.headline": "Explore Connections Hidden Across The Qur'an",
    "s3.text": "Every verse exists within a larger network of meanings, themes, stories, and wisdom.",
    "s3.f1": "Knowledge Graph", "s3.f2": "Thematic Navigation", "s3.f3": "Semantic Search",
    "s3.f4": "Root Word Analysis", "s3.f5": "Tafseer Connections",
    "s4.eyebrow": "Invitation To Learn",
    "s4.headline": "For Students, Thinkers And Researchers",
    "s4.ayahLabel": "Selected Ayah · Qur'an 39:9",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "Are those who know equal to those who do not know?",
    "s4.hadithLabel": "Hadith",
    "s4.hadith": "Whoever follows a path seeking knowledge, Allah makes a path to Paradise easy for him.",
    "s4.cta1": "Research the Qur'an", "s4.cta2": "Explore Topics", "s4.cta3": "Study Tafseer",
    "s5.eyebrow": "Discover Evidence",
    "s5.headline": "For Those Seeking Answers",
    "s5.sub": "Questions deserve investigation.",
    "s5.ayahLabel": "Featured Ayah · Qur'an 10:101",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "Observe what is in the heavens and the earth.",
    "s5.hadithLabel": "Supporting Hadith",
    "s5.hadith": "Wisdom is the lost property of the believer.",
    "s5.c1": "Science & Creation", "s5.c2": "History", "s5.c3": "Language",
    "s5.c4": "Preservation", "s5.c5": "Prophecies", "s5.c6": "Ethics",
    "s6.eyebrow": "For The Thoughtful Skeptic",
    "s6.headline": "Take A Closer Look",
    "s6.ayahLabel": "Ayah · Qur'an 4:82",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "Do they not reflect upon the Qur'an?",
    "s6.text": "The Qur'an repeatedly invites reflection, examination, reasoning, and understanding. No prior belief is required to begin reading.",
    "s6.cta1": "Read Before Judging", "s6.cta2": "Explore The Evidence", "s6.cta3": "Navigate The Qur'an",
    "s7.eyebrow": "For The Open-Minded Non-Believer",
    "s7.headline": "An Invitation, Not A Demand",
    "s7.ayahLabel": "Ayah · Qur'an 16:125",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "Invite to the way of your Lord with wisdom and good instruction.",
    "s7.hadithLabel": "Supporting Hadith",
    "s7.hadith": "Make things easy and do not make them difficult.",
    "s7.text": "You are welcome to explore the Qur'an at your own pace. No pressure. No assumptions. Only an invitation to understand.",
    "s8.eyebrow": "The Qur'anic Challenge",
    "s8.headline": "Explore The Qur'an For Yourself",
    "s8.ayahLabel": "Ayah · Qur'an 2:23",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "If you are in doubt about what We have revealed to Our servant…",
    "s8.text": "For centuries, readers, scholars, linguists, historians, and researchers have examined the Qur'an from countless perspectives. The invitation remains open.",
    "s8.verbs": "Read. Study. Investigate. Reflect.",
    "s8.cta1": "Start Reading", "s8.cta2": "Start Searching", "s8.cta3": "Start Researching",
    "s9.eyebrow": "Platform Showcase",
    "s9.p1t": "Read", "s9.p1d": "By Surah, Juz, Hizb, Ruku",
    "s9.p2t": "Search", "s9.p2d": "Advanced search engine",
    "s9.p3t": "Research", "s9.p3d": "Research workspace",
    "s9.p4t": "Tafseer", "s9.p4d": "Multi-source integration",
    "s9.p5t": "Knowledge Graph", "s9.p5d": "Relationship mapping",
    "s9.p6t": "Audio", "s9.p6d": "Synchronized recitation",
    "s10.eyebrow": "Explore The Qur'an",
    "s10.placeholder": "Search anything…",
    "s10.chips": "Mercy, Moses, Justice, Charity, Family, Women, Knowledge, Prayer, Patience, Creation, Science, History",
    "s11.eyebrow": "Statistics",
    "s11.surahs": "Surahs", "s11.ayat": "Ayat", "s11.juz": "Juz", "s11.hizb": "Hizb", "s11.pages": "Pages",
    "s11.topics": "Thousands of Topics",
    "s11.note": "Generated directly from the metadata package.",
    "s12.headline": "Begin Your Journey Through The Qur'an",
    "s12.verbs": "Read. Navigate. Discover. Research. Reflect.",
    "s12.cta1": "Read The Qur'an", "s12.cta2": "Search The Qur'an", "s12.cta3": "Explore Knowledge Graph",
    "footer.name": "Universal Qur'an Navigation System",
    "footer.motto": "From Revelation to Understanding. From Reading to Discovery. From Pages to Knowledge.",
    "footer.rights": "A project of Quraner Fariwala",
    "footer.install": "Install & share",
    "install.pageTitle": "Install & share · UQNS",
    "install.pageDesc": "Install UQNS as an Android app, or share it with family and friends by link, QR code or message."
  },
  bn: {
    "reader.title": "কুরআন রিডার · UQNS",
    "reader.verses.few": "আয়াত",
    "reader.desc": "সূরা, জুয, হিযব বা পৃষ্ঠা অনুযায়ী কুরআন পড়ুন। উসমানী বা সরল পাঠ এবং একটি অনুবাদ বা তাফসীর বেছে নিন।",
    "reader.navBy": "অনুযায়ী দেখুন",
    "reader.mode.sura": "সূরা",
    "reader.mode.juz": "জুয",
    "reader.mode.hizb": "হিযব",
    "reader.mode.page": "পৃষ্ঠা",
    "reader.goto": "যান",
    "reader.prev": "পূর্ববর্তী",
    "reader.next": "পরবর্তী",
    "reader.text": "আরবি পাঠ",
    "reader.script.uthmani": "উসমানী",
    "reader.script.simple": "সরল",
    "reader.tr.label": "অনুবাদ বা তাফসীর",
    "reader.tr.none": "কিছু নয়",
    "reader.tr.groupT": "অনুবাদ",
    "reader.tr.groupF": "তাফসীর",
    "reader.loading": "লোড হচ্ছে…",
    "reader.error": "ডেটা ফাইল লোড করা যায়নি। data ফোল্ডারটি reader.html-এর পাশে আছে কি না দেখুন।",
    "reader.retry": "আবার চেষ্টা করুন",
    "reader.verses": "আয়াত",
    "reader.meccan": "মাক্কী",
    "reader.medinan": "মাদানী",
    "reader.sajda": "সিজদা",
    "reader.source": "উৎস",
    "footer.credit": "কুরআনের মূল পাঠ ও মেটাডেটা: MJ QN Quran Navigator Project, CC BY 3.0 ·",
    "theme.label": "থিম", "theme.toLight": "হালকা থিমে যান", "theme.toDark": "গাঢ় থিমে যান",
    "search.pending": "সার্চ ইনডেক্স এখনও যুক্ত হয়নি। ধাপ ১-এ এখানে আসবে।",
    "search.loading": "কুরআনের ডেটা লোড হচ্ছে…",
    "nav.mushaf": "মুসহাফ",
    "mushaf.title": "মুসহাফ · UQNS",
    "mushaf.desc": "মদিনা মুসহাফ পৃষ্ঠা ধরে ধরে ও পারা ধরে ধরে, হিফজের জন্য তিলাওয়াতসহ।",
    "mushaf.pageAlt": "মুসহাফের পৃষ্ঠা {n}",
    "mushaf.pageOf": "পৃষ্ঠা {n} / {total}",
    "mushaf.juz": "পারা {n}",
    "mushaf.pages": "পৃষ্ঠা {from}–{to}",
    "mushaf.surahStarts": "সূরা {name} শুরু",
    "mushaf.juzList": "পারা",
    "mushaf.audio": "তিলাওয়াত",
    "mushaf.play": "চালান",
    "mushaf.pause": "বিরতি",
    "mushaf.paused": "বিরতি দেওয়া হয়েছে",
    "mushaf.playPage": "এই পৃষ্ঠা চালান",
    "mushaf.audioReady": "একজন কারি নির্বাচন করে চালান চাপুন",
    "mushaf.audioLoading": "লোড হচ্ছে…",
    "mushaf.audioError": "অডিও চালানো যায়নি। ইন্টারনেট সংযোগ দেখুন, বা অন্য কারি বেছে নিন।",
    "mushaf.qari": "কারি",
    "mushaf.style": "ধরন",
    "mushaf.murattal": "মুরাত্তাল (স্বাভাবিক)",
    "mushaf.mujawwad": "মুজাওয়াদ (ধীর)",
    "mushaf.speed": "গতি",
    "mushaf.repeatAyah": "প্রতি আয়াত পুনরাবৃত্তি",
    "mushaf.repeatPage": "পৃষ্ঠা পুনরাবৃত্তি",
    "mushaf.pdf": "এই পৃষ্ঠা PDF হিসেবে খুলুন",
    "mushaf.missing": "এই পৃষ্ঠার ছবি এখনও যুক্ত হয়নি।",
    "mushaf.next": "পরের পৃষ্ঠা",
    "mushaf.prev": "আগের পৃষ্ঠা",
    "mushaf.go": "যান",
    "mushaf.close": "বন্ধ",
    "mushaf.prevAyah": "আগের আয়াত",
    "mushaf.nextAyah": "পরের আয়াত",
    "mushaf.jump": "পৃষ্ঠায় যান (১–৬০৪)",
    "search.count": "{n}টি ফলাফল",
    "search.countOf": "{total}টির মধ্যে প্রথম {n}টি দেখানো হচ্ছে",
    "search.none": "“{q}” এর জন্য কোনো ফলাফল নেই।",
    "search.error": "কুরআনের ডেটা লোড করা যায়নি। পেজ রিফ্রেশ করে আবার চেষ্টা করুন।",
    "search.open": "{ref} খুলুন",
    "search.enterQuery": "একটি শব্দ, সূরার নাম, বা 2:255-এর মতো উল্লেখ লিখুন।",
    "search.surahsHead": "সূরা", "search.versesHead": "আয়াত",
    "s13.eyebrow": "গবেষণা", "s13.headline": "জ্ঞান-গ্রাফ অন্বেষণ করুন",
    "s13.text": "আয়াত, বিষয় ও তথ্যসূত্র একটি নেটওয়ার্কে যুক্ত। গবেষণা-টুলগুলো ধাপে ধাপে তৈরি হচ্ছে।",
    "s13.c1t": "আন্তঃসম্পর্কিত উল্লেখ", "s13.c1d": "একই বিষয়, শব্দ বা মূল ধাতুর আয়াতগুলো একে অপরের সাথে যুক্ত।",
    "s13.c2t": "বিষয়ভিত্তিক সূচি", "s13.c2d": "বিষয় ধরে ব্রাউজ করুন এবং সেই বিষয়ের সব আয়াতে যান।",
    "s13.c3t": "নামযুক্ত সূত্র", "s13.c3d": "প্রতিটি দাবির সূত্র যাচাইযোগ্য হওয়া উচিত।",
    "meta.title": "UQNS · সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "meta.description": "কুরআনের একটি ডিজিটাল প্রবেশদ্বার — পড়ুন, খুঁজুন, গবেষণা করুন ও চিন্তা করুন।",
    "nav.read": "পড়ুন", "nav.navigate": "নেভিগেট", "nav.discover": "আবিষ্কার", "nav.research": "গবেষণা",
    "nav.tafseer": "তাফসীর", "nav.resources": "রিসোর্স", "nav.community": "কমিউনিটি", "nav.about": "পরিচিতি",
    "search.placeholder": "কুরআনের যেকোনো বিষয় খুঁজুন…", "search.button": "খুঁজুন",
    "lang.label": "ভাষা",
    "splash.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "splash.tagline": "অবতরণ থেকে উপলব্ধি পর্যন্ত",
    "splash.ayah": "এটি সেই কিতাব, যাতে কোনো সন্দেহ নেই; মানবজাতির জন্য পথনির্দেশ।",
    "splash.skip": "এড়িয়ে যান",
    "s1.eyebrow": "মানবজাতির প্রতি একটি বার্তা",
    "s1.headline": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "হে মানবজাতি",
    "s1.text": "প্রতিটি জাতি, প্রতিটি ভাষা, প্রতিটি প্রজন্মের জন্য একটি চিরন্তন বার্তা।",
    "s1.ayahLabel": "নির্বাচিত আয়াত · কুরআন ২:১৮৫",
    "s1.ayah": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য পথনির্দেশ হিসেবে।",
    "s1.hadithLabel": "সংশ্লিষ্ট হাদীস",
    "s1.hadith": "তোমাদের মধ্যে সর্বোত্তম তারা, যারা কুরআন শিক্ষা করে এবং শিক্ষা দেয়।",
    "s1.cta1": "কুরআন পড়ুন", "s1.cta2": "জ্ঞান অন্বেষণ করুন", "s1.cta3": "গবেষণা শুরু করুন",
    "s2.eyebrow": "মানবজাতি কেন কুরআন অধ্যয়ন করবে?",
    "s2.headline": "জ্ঞানের শুরু অবতরণ থেকে",
    "s2.ayahLabel": "বিশেষ আয়াত · কুরআন ৯৬:১–৫",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "পাঠ করুন আপনার প্রতিপালকের নামে।",
    "s2.hadithLabel": "বিশেষ হাদীস",
    "s2.hadith": "জ্ঞান অর্জন প্রত্যেক মুসলিমের উপর কর্তব্য।",
    "s2.c1t": "আত্ম-উপলব্ধি", "s2.c1d": "নিজেকে চিনুন।",
    "s2.c2t": "উদ্দেশ্য", "s2.c2d": "কেন আমরা আছি, তা বুঝুন।",
    "s2.c3t": "প্রজ্ঞা", "s2.c3d": "কীভাবে জীবন যাপন করতে হয়, শিখুন।",
    "s2.c4t": "পথনির্দেশ", "s2.c4d": "জীবনের দিশা খুঁজুন।",
    "s2.c5t": "চরিত্র", "s2.c5d": "মহৎ আচরণ গড়ে তুলুন।",
    "s2.c6t": "সভ্যতা", "s2.c6d": "উন্নত সমাজ গড়ুন।",
    "s3.eyebrow": "কুরআন: একটি জীবন্ত জ্ঞান-নেটওয়ার্ক",
    "s3.headline": "কুরআন জুড়ে লুকানো সংযোগগুলো আবিষ্কার করুন",
    "s3.text": "প্রতিটি আয়াত অর্থ, বিষয়, কাহিনি ও প্রজ্ঞার এক বৃহত্তর নেটওয়ার্কের অংশ।",
    "s3.f1": "জ্ঞান-গ্রাফ", "s3.f2": "বিষয়ভিত্তিক নেভিগেশন", "s3.f3": "সিম্যান্টিক সার্চ",
    "s3.f4": "মূল শব্দ বিশ্লেষণ", "s3.f5": "তাফসীরের সংযোগ",
    "s4.eyebrow": "শেখার আমন্ত্রণ",
    "s4.headline": "শিক্ষার্থী, চিন্তাবিদ ও গবেষকদের জন্য",
    "s4.ayahLabel": "নির্বাচিত আয়াত · কুরআন ৩৯:৯",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "যারা জানে এবং যারা জানে না, তারা কি সমান?",
    "s4.hadithLabel": "হাদীস",
    "s4.hadith": "যে ব্যক্তি জ্ঞান অনুসন্ধানের পথে চলে, আল্লাহ তার জন্য জান্নাতের পথ সহজ করেন।",
    "s4.cta1": "কুরআন গবেষণা করুন", "s4.cta2": "বিষয়সমূহ অন্বেষণ করুন", "s4.cta3": "তাফসীর পড়ুন",
    "s5.eyebrow": "প্রমাণ অনুসন্ধান",
    "s5.headline": "যারা উত্তর খুঁজছেন, তাদের জন্য",
    "s5.sub": "প্রশ্ন অনুসন্ধানের দাবি রাখে।",
    "s5.ayahLabel": "বিশেষ আয়াত · কুরআন ১০:১০১",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "আসমান ও জমিনে যা আছে তা পর্যবেক্ষণ করো।",
    "s5.hadithLabel": "সহায়ক হাদীস",
    "s5.hadith": "প্রজ্ঞা মুমিনের হারানো সম্পদ।",
    "s5.c1": "বিজ্ঞান ও সৃষ্টি", "s5.c2": "ইতিহাস", "s5.c3": "ভাষা",
    "s5.c4": "সংরক্ষণ", "s5.c5": "ভবিষ্যদ্বাণী", "s5.c6": "নৈতিকতা",
    "s6.eyebrow": "চিন্তাশীল সংশয়ী মানুষের জন্য",
    "s6.headline": "একটু গভীরভাবে দেখুন",
    "s6.ayahLabel": "আয়াত · কুরআন ৪:৮২",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "তারা কি কুরআন নিয়ে চিন্তা করে না?",
    "s6.text": "কুরআন বারবার চিন্তা, পরীক্ষা, যুক্তি ও উপলব্ধির আহ্বান জানায়। পড়া শুরু করতে কোনো পূর্বশর্ত নেই।",
    "s6.cta1": "বিচারের আগে পড়ুন", "s6.cta2": "প্রমাণ অনুসন্ধান করুন", "s6.cta3": "কুরআনে পথ খুঁজুন",
    "s7.eyebrow": "উন্মুক্তমনা অবিশ্বাসীর জন্য",
    "s7.headline": "একটি আমন্ত্রণ, কোনো দাবি নয়",
    "s7.ayahLabel": "আয়াত · কুরআন ১৬:১২৫",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "হিকমত ও উত্তম উপদেশের মাধ্যমে আহ্বান করো।",
    "s7.hadithLabel": "সহায়ক হাদীস",
    "s7.hadith": "সহজ করো, কঠিন করো না।",
    "s7.text": "আপনার নিজের গতিতে কুরআন অন্বেষণে আপনাকে স্বাগত। কোনো চাপ নেই। কোনো পূর্ব-অনুমান নেই। শুধু বোঝার একটি আমন্ত্রণ।",
    "s8.eyebrow": "কুরআনের চ্যালেঞ্জ",
    "s8.headline": "নিজে নিজে কুরআন অন্বেষণ করুন",
    "s8.ayahLabel": "আয়াত · কুরআন ২:২৩",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "যদি তোমরা এ বিষয়ে সন্দেহে থাকো…",
    "s8.text": "শতাব্দীর পর শতাব্দী ধরে পাঠক, আলেম, ভাষাবিদ, ঐতিহাসিক ও গবেষকরা কুরআনকে নানা দৃষ্টিকোণ থেকে পর্যালোচনা করে আসছেন। আমন্ত্রণ এখনও উন্মুক্ত।",
    "s8.verbs": "পড়ুন। অধ্যয়ন করুন। অনুসন্ধান করুন। চিন্তা করুন।",
    "s8.cta1": "পড়া শুরু করুন", "s8.cta2": "অনুসন্ধান শুরু করুন", "s8.cta3": "গবেষণা শুরু করুন",
    "s9.eyebrow": "প্ল্যাটফর্ম পরিচিতি",
    "s9.p1t": "পড়ুন", "s9.p1d": "সূরা, জুয, হিযব, রুকু অনুযায়ী",
    "s9.p2t": "খোঁজ", "s9.p2d": "উন্নত সার্চ ইঞ্জিন",
    "s9.p3t": "গবেষণা", "s9.p3d": "গবেষণা ওয়ার্কস্পেস",
    "s9.p4t": "তাফসীর", "s9.p4d": "একাধিক উৎসের সমন্বয়",
    "s9.p5t": "জ্ঞান-গ্রাফ", "s9.p5d": "সম্পর্ক-মানচিত্র",
    "s9.p6t": "অডিও", "s9.p6d": "সমন্বিত তিলাওয়াত",
    "s10.eyebrow": "কুরআন অন্বেষণ করুন",
    "s10.placeholder": "যেকোনো কিছু খুঁজুন…",
    "s10.chips": "রহমত, মূসা, ন্যায়বিচার, সদকা, পরিবার, নারী, জ্ঞান, সালাত, ধৈর্য, সৃষ্টি, বিজ্ঞান, ইতিহাস",
    "s11.eyebrow": "পরিসংখ্যান",
    "s11.surahs": "সূরা", "s11.ayat": "আয়াত", "s11.juz": "জুয", "s11.hizb": "হিযব", "s11.pages": "পৃষ্ঠা",
    "s11.topics": "হাজারো বিষয়",
    "s11.note": "মেটাডেটা প্যাকেজ থেকে সরাসরি তৈরি।",
    "s12.headline": "কুরআনের পথে আপনার যাত্রা শুরু করুন",
    "s12.verbs": "পড়ুন। নেভিগেট করুন। আবিষ্কার করুন। গবেষণা করুন। চিন্তা করুন।",
    "s12.cta1": "কুরআন পড়ুন", "s12.cta2": "কুরআনে খুঁজুন", "s12.cta3": "জ্ঞান-গ্রাফ দেখুন",
    "footer.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "footer.motto": "অবতরণ থেকে উপলব্ধি। পড়া থেকে আবিষ্কার। পৃষ্ঠা থেকে জ্ঞান।",
    "footer.rights": "কুরানার ফরিওয়ালার একটি প্রকল্প",
    "footer.install": "ইনস্টল ও শেয়ার",
    "install.pageTitle": "ইনস্টল ও শেয়ার · UQNS",
    "install.pageDesc": "UQNS Android অ্যাপ হিসেবে ইনস্টল করুন, অথবা লিংক, QR কোড বা মেসেজে পরিবার ও বন্ধুদের সাথে শেয়ার করুন।"
  },
  ar: {
    "reader.title": "قارئ القرآن · UQNS",
    "reader.verses.few": "آيات",
    "reader.desc": "اقرأ القرآن بحسب السورة أو الجزء أو الحزب أو الصفحة، بالرسم العثماني أو المبسّط مع ترجمة أو تفسير.",
    "reader.navBy": "تصفح حسب",
    "reader.mode.sura": "سورة",
    "reader.mode.juz": "جزء",
    "reader.mode.hizb": "حزب",
    "reader.mode.page": "صفحة",
    "reader.goto": "انتقل إلى",
    "reader.prev": "السابق",
    "reader.next": "التالي",
    "reader.text": "النص العربي",
    "reader.script.uthmani": "عثماني",
    "reader.script.simple": "مبسّط",
    "reader.tr.label": "الترجمة أو التفسير",
    "reader.tr.none": "بدون",
    "reader.tr.groupT": "الترجمات",
    "reader.tr.groupF": "التفاسير",
    "reader.loading": "جارٍ التحميل…",
    "reader.error": "تعذّر تحميل ملف البيانات. تأكد من وجود مجلد data بجوار reader.html.",
    "reader.retry": "أعد المحاولة",
    "reader.verses": "آية",
    "reader.meccan": "مكية",
    "reader.medinan": "مدنية",
    "reader.sajda": "سجدة",
    "reader.source": "المصدر",
    "footer.credit": "نص القرآن والبيانات الوصفية: مشروع MJ QN Quran Navigator، CC BY 3.0 ·",
    "theme.label": "المظهر", "theme.toLight": "التبديل إلى الوضع الفاتح", "theme.toDark": "التبديل إلى الوضع الداكن",
    "search.pending": "فهرس البحث غير متصل بعد، وسيظهر هنا في المرحلة الأولى.",
    "search.loading": "جارٍ تحميل بيانات القرآن…",
    "nav.mushaf": "المصحف",
    "mushaf.title": "المصحف · UQNS",
    "mushaf.desc": "المصحف المدني صفحة صفحة وجزءاً جزءاً، مع التلاوة للحفظ.",
    "mushaf.pageAlt": "صفحة {n} من المصحف",
    "mushaf.pageOf": "الصفحة {n} / {total}",
    "mushaf.juz": "الجزء {n}",
    "mushaf.pages": "الصفحات {from}–{to}",
    "mushaf.surahStarts": "تبدأ سورة {name}",
    "mushaf.juzList": "الأجزاء",
    "mushaf.audio": "التلاوة",
    "mushaf.play": "تشغيل",
    "mushaf.pause": "إيقاف",
    "mushaf.paused": "متوقف مؤقتاً",
    "mushaf.playPage": "تشغيل هذه الصفحة",
    "mushaf.audioReady": "اختر قارئاً ثم اضغط تشغيل",
    "mushaf.audioLoading": "جارٍ التحميل…",
    "mushaf.audioError": "تعذّر تشغيل الصوت. تحقق من الاتصال أو اختر قارئاً آخر.",
    "mushaf.qari": "القارئ",
    "mushaf.style": "الأداء",
    "mushaf.murattal": "مرتل",
    "mushaf.mujawwad": "مجوّد",
    "mushaf.speed": "السرعة",
    "mushaf.repeatAyah": "تكرار كل آية",
    "mushaf.repeatPage": "تكرار الصفحة",
    "mushaf.pdf": "فتح هذه الصفحة بصيغة PDF",
    "mushaf.missing": "لم تُضَف صورة هذه الصفحة بعد.",
    "mushaf.next": "الصفحة التالية",
    "mushaf.prev": "الصفحة السابقة",
    "mushaf.go": "انتقل",
    "mushaf.close": "إغلاق",
    "mushaf.prevAyah": "الآية السابقة",
    "mushaf.nextAyah": "الآية التالية",
    "mushaf.jump": "انتقل إلى الصفحة (١–٦٠٤)",
    "search.count": "{n} نتيجة",
    "search.countOf": "عرض {n} من أصل {total} نتيجة",
    "search.none": "لا نتائج لـ «{q}».",
    "search.error": "تعذّر تحميل بيانات القرآن. أعد تحميل الصفحة وحاول مجدداً.",
    "search.open": "افتح {ref}",
    "search.enterQuery": "اكتب كلمة أو اسم سورة أو إشارة مثل 2:255.",
    "search.surahsHead": "السور", "search.versesHead": "الآيات",
    "s13.eyebrow": "البحث", "s13.headline": "استكشف رسم المعرفة",
    "s13.text": "آيات وموضوعات ومراجع مترابطة في شبكة واحدة. تُبنى أدوات البحث على مراحل.",
    "s13.c1t": "الإحالات المتقاطعة", "s13.c1d": "آيات تشترك في موضوع أو لفظ أو جذر، مترابطة فيما بينها.",
    "s13.c2t": "الفهرس الموضوعي", "s13.c2d": "تصفّح حسب الموضوع وانتقل منه إلى كل آية تتناوله.",
    "s13.c3t": "مصادر مسمّاة", "s13.c3d": "ينبغي أن يُرَدّ كل ادعاء إلى مصدر مسمّى يمكن التحقق منه.",
    "meta.title": "UQNS · نظام القرآن الكريم الشامل للملاحة",
    "meta.description": "مدخل رقمي إلى القرآن الكريم — اقرأ وابحث وادرس وتأمّل.",
    "nav.read": "القراءة", "nav.navigate": "التصفح", "nav.discover": "اكتشف", "nav.research": "البحث",
    "nav.tafseer": "التفسير", "nav.resources": "المصادر", "nav.community": "المجتمع", "nav.about": "عن المشروع",
    "search.placeholder": "ابحث عن أي موضوع في القرآن…", "search.button": "بحث",
    "lang.label": "اللغة",
    "splash.name": "نظام القرآن الكريم الشامل للملاحة",
    "splash.tagline": "من الوحي إلى الفهم",
    "splash.ayah": "ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ",
    "splash.skip": "تخطَّ",
    "s1.eyebrow": "رسالة إلى الإنسانية",
    "s1.headline": "أُنزل القرآن للناس جميعاً",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "أيها الناس",
    "s1.text": "رسالة خالدة لكل أمة ولكل لغة ولكل جيل.",
    "s1.ayahLabel": "آية مختارة · البقرة ٢:١٨٥",
    "s1.ayah": "شَهْرُ رَمَضَانَ الَّذِي أُنزِلَ فِيهِ الْقُرْآنُ هُدًى لِّلنَّاسِ",
    "s1.hadithLabel": "حديث ذو صلة",
    "s1.hadith": "خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ",
    "s1.cta1": "اقرأ القرآن", "s1.cta2": "استكشف المعرفة", "s1.cta3": "ابدأ البحث",
    "s2.eyebrow": "لماذا ينبغي للإنسانية أن تدرس القرآن؟",
    "s2.headline": "العلم يبدأ من الوحي",
    "s2.ayahLabel": "آية مميزة · العلق ٩٦:١–٥",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "",
    "s2.hadithLabel": "حديث مميز",
    "s2.hadith": "طَلَبُ الْعِلْمِ فَرِيضَةٌ عَلَى كُلِّ مُسْلِمٍ",
    "s2.c1t": "فهم الذات", "s2.c1d": "اكتشف من أنت.",
    "s2.c2t": "الغاية", "s2.c2d": "افهم لماذا وُجدت.",
    "s2.c3t": "الحكمة", "s2.c3d": "تعلّم كيف تعيش.",
    "s2.c4t": "الهداية", "s2.c4d": "اعثر على الاتجاه في حياتك.",
    "s2.c5t": "الخُلُق", "s2.c5d": "نمِّ السلوك الكريم.",
    "s2.c6t": "العمران", "s2.c6d": "ابنِ مجتمعات أفضل.",
    "s3.eyebrow": "القرآن شبكة معرفية حيّة",
    "s3.headline": "استكشف الروابط الخفية عبر القرآن",
    "s3.text": "كل آية تقع ضمن شبكة أوسع من المعاني والموضوعات والقصص والحكم.",
    "s3.f1": "رسم المعرفة", "s3.f2": "التصفح الموضوعي", "s3.f3": "البحث الدلالي",
    "s3.f4": "تحليل الجذور", "s3.f5": "روابط التفسير",
    "s4.eyebrow": "دعوة إلى التعلّم",
    "s4.headline": "للطلاب والمفكرين والباحثين",
    "s4.ayahLabel": "آية مختارة · الزمر ٣٩:٩",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "",
    "s4.hadithLabel": "حديث",
    "s4.hadith": "مَنْ سَلَكَ طَرِيقًا يَلْتَمِسُ فِيهِ عِلْمًا سَهَّلَ اللَّهُ لَهُ بِهِ طَرِيقًا إِلَى الْجَنَّةِ",
    "s4.cta1": "ابحث في القرآن", "s4.cta2": "استكشف الموضوعات", "s4.cta3": "ادرس التفسير",
    "s5.eyebrow": "البحث عن الدليل",
    "s5.headline": "لمن يبحث عن الإجابات",
    "s5.sub": "الأسئلة تستحق البحث والتقصّي.",
    "s5.ayahLabel": "آية مميزة · يونس ١٠:١٠١",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "",
    "s5.hadithLabel": "حديث داعم",
    "s5.hadith": "الْكَلِمَةُ الْحِكْمَةُ ضَالَّةُ الْمُؤْمِنِ",
    "s5.c1": "العلم والخلق", "s5.c2": "التاريخ", "s5.c3": "اللغة",
    "s5.c4": "الحفظ", "s5.c5": "النبوءات", "s5.c6": "الأخلاق",
    "s6.eyebrow": "للمتشكك المتأمل",
    "s6.headline": "ألقِ نظرة أعمق",
    "s6.ayahLabel": "آية · النساء ٤:٨٢",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "",
    "s6.text": "يدعو القرآن مراراً إلى التدبر والنظر والتعقل والفهم، ولا يُشترط اعتقاد مسبق للبدء بالقراءة.",
    "s6.cta1": "اقرأ قبل أن تحكم", "s6.cta2": "استكشف الأدلة", "s6.cta3": "تصفّح القرآن",
    "s7.eyebrow": "لغير المؤمن المنفتح",
    "s7.headline": "دعوة لا إلزام",
    "s7.ayahLabel": "آية · النحل ١٦:١٢٥",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "",
    "s7.hadithLabel": "حديث داعم",
    "s7.hadith": "يَسِّرُوا وَلَا تُعَسِّرُوا",
    "s7.text": "أنت مرحب بك لاستكشاف القرآن على مهلك. بلا ضغط، وبلا افتراضات، دعوة فقط إلى الفهم.",
    "s8.eyebrow": "التحدي القرآني",
    "s8.headline": "استكشف القرآن بنفسك",
    "s8.ayahLabel": "آية · البقرة ٢:٢٣",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "",
    "s8.text": "قرأ القرآن وتدبّره قرون من القراء والعلماء واللغويين والمؤرخين والباحثين من زوايا لا تُحصى. والدعوة ما زالت مفتوحة.",
    "s8.verbs": "اقرأ. ادرس. تحقّق. تأمّل.",
    "s8.cta1": "ابدأ القراءة", "s8.cta2": "ابدأ البحث", "s8.cta3": "ابدأ الدراسة",
    "s9.eyebrow": "منصة المشروع",
    "s9.p1t": "القراءة", "s9.p1d": "حسب السورة والجزء والحزب والركوع",
    "s9.p2t": "البحث", "s9.p2d": "محرك بحث متقدم",
    "s9.p3t": "الدراسة", "s9.p3d": "بيئة بحث متكاملة",
    "s9.p4t": "التفسير", "s9.p4d": "تكامل مصادر متعددة",
    "s9.p5t": "رسم المعرفة", "s9.p5d": "خريطة العلاقات",
    "s9.p6t": "الصوت", "s9.p6d": "تلاوة متزامنة",
    "s10.eyebrow": "استكشف القرآن",
    "s10.placeholder": "ابحث عن أي شيء…",
    "s10.chips": "الرحمة، موسى، العدل، الصدقة، الأسرة، المرأة، العلم، الصلاة، الصبر، الخلق، العلم والكون، التاريخ",
    "s11.eyebrow": "إحصاءات",
    "s11.surahs": "سورة", "s11.ayat": "آية", "s11.juz": "جزءاً", "s11.hizb": "حزباً", "s11.pages": "صفحة",
    "s11.topics": "آلاف الموضوعات",
    "s11.note": "مستخرجة مباشرة من حزمة البيانات الوصفية.",
    "s12.headline": "ابدأ رحلتك في القرآن",
    "s12.verbs": "اقرأ. تصفّح. اكتشف. ابحث. تأمّل.",
    "s12.cta1": "اقرأ القرآن", "s12.cta2": "ابحث في القرآن", "s12.cta3": "استكشف رسم المعرفة",
    "footer.name": "نظام القرآن الكريم الشامل للملاحة",
    "footer.motto": "من الوحي إلى الفهم. من القراءة إلى الاكتشاف. من الصفحات إلى المعرفة.",
    "footer.rights": "مشروع من قرانر فاريوالا",
    "footer.install": "التثبيت والمشاركة",
    "install.pageTitle": "التثبيت والمشاركة · UQNS",
    "install.pageDesc": "ثبّت UQNS كتطبيق أندرويد، أو شاركه مع الأهل والأصدقاء برابط أو رمز QR أو رسالة."
  }
};

```

---

## assets/js/i18n.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `i18n.js`
- Extension: `.js`
- Size: `42.20 KB`
- SHA256: `3c92bd277db23f4dfa8fac1714a4070c0aae64d3f49023a7a34c25b9560404f6`

### Full Content

```javascript
/* UQNS — UI and homepage copy. Keys are shared by en, bn and ar.
   Quranic text: taken from the UQNS README (translations) and the
   official Arabic verse/hadith wording. Verify before publishing. */
window.UQNS_I18N = {
  en: {
    "reader.title": "Qur'an Reader · UQNS",
    "reader.verses.few": "verses",
    "reader.desc": "Read the Qur'an by sura, juz, hizb or page, with the Uthmani or Simple text and a translation or tafsir.",
    "reader.navBy": "Browse by",
    "reader.mode.sura": "Sura",
    "reader.mode.juz": "Juz",
    "reader.mode.hizb": "Hizb",
    "reader.mode.page": "Page",
    "reader.goto": "Go to",
    "reader.prev": "Previous",
    "reader.next": "Next",
    "reader.text": "Arabic text",
    "reader.script.uthmani": "Uthmani",
    "reader.script.simple": "Simple",
    "reader.tr.label": "Translation or tafsir",
    "reader.tr.none": "None",
    "reader.tr.groupT": "Translations",
    "reader.tr.groupF": "Tafsir",
    "reader.loading": "Loading…",
    "reader.error": "Could not load the data file. Check that the data folder is next to reader.html.",
    "reader.retry": "Try again",
    "reader.verses": "verses",
    "reader.meccan": "Meccan",
    "reader.medinan": "Medinan",
    "reader.sajda": "Prostration",
    "reader.source": "Source",
    "footer.credit": "© 2026 MJ Ahmad - All rights reserved",
    "theme.label": "Theme", "theme.toLight": "Switch to light mode", "theme.toDark": "Switch to dark mode",
    "search.pending": "Search index is not connected yet. It will appear here in Phase 1.",
    "search.loading": "Loading the Qur'an data…",
    "nav.mushaf": "Mushaf",
    "mushaf.title": "Mushaf · UQNS",
    "mushaf.desc": "Madinah Mushaf page by page and juz by juz, with recitation for memorisation.",
    "mushaf.pageAlt": "Mushaf page {n}",
    "mushaf.pageOf": "Page {n} / {total}",
    "mushaf.juz": "Juz {n}",
    "mushaf.pages": "Pages {from}–{to}",
    "mushaf.surahStarts": "Surah {name} begins",
    "mushaf.juzList": "Juz",
    "mushaf.audio": "Recitation",
    "mushaf.play": "Play",
    "mushaf.pause": "Pause",
    "mushaf.paused": "Paused",
    "mushaf.playPage": "Play this page",
    "mushaf.audioReady": "Choose a reciter and press play",
    "mushaf.audioLoading": "Loading…",
    "mushaf.audioError": "Audio could not be played. Check your connection, or try another reciter.",
    "mushaf.qari": "Reciter",
    "mushaf.style": "Style",
    "mushaf.murattal": "Murattal (normal)",
    "mushaf.mujawwad": "Mujawwad (slow)",
    "mushaf.speed": "Speed",
    "mushaf.repeatAyah": "Repeat each ayah",
    "mushaf.repeatPage": "Repeat the page",
    "mushaf.pdf": "Open this page as PDF",
    "mushaf.missing": "This page image has not been added yet.",
    "mushaf.next": "Next page",
    "mushaf.prev": "Previous page",
    "mushaf.go": "Go",
    "mushaf.close": "Close",
    "mushaf.prevAyah": "Previous ayah",
    "mushaf.nextAyah": "Next ayah",
    "mushaf.jump": "Go to page (1–604)",
    "search.count": "{n} results",
    "search.countOf": "Showing {n} of {total} results",
    "search.none": "No results for “{q}”.",
    "search.error": "The Qur'an data could not be loaded. Refresh the page and try again.",
    "search.open": "Open {ref}",
    "search.enterQuery": "Type a word, a surah name, or a reference such as 2:255.",
    "search.surahsHead": "Surahs", "search.versesHead": "Ayahs",
    "s13.eyebrow": "Research", "s13.headline": "Explore the Knowledge Graph",
    "s13.text": "Verses, themes and references linked as one network. Research tools are being built in stages.",
    "s13.c1t": "Cross-references", "s13.c1d": "Verses that share a theme, a word or a root, linked to each other.",
    "s13.c2t": "Thematic index", "s13.c2d": "Browse by topic and move from a topic to every verse about it.",
    "s13.c3t": "Named sources", "s13.c3d": "Every claim should trace back to a named source you can check.",
    "meta.title": "UQNS · Universal Qur'an Navigation System",
    "meta.description": "A Digital Entrance into the Qur'an — read, search, research and reflect.",
    "nav.read": "Read", "nav.navigate": "Navigate", "nav.discover": "Discover", "nav.research": "Research",
    "nav.tafseer": "Tafseer", "nav.resources": "Resources", "nav.community": "Community", "nav.about": "About",
    "search.placeholder": "Search anything in the Qur'an…", "search.button": "Search",
    "lang.label": "Language",
    "splash.name": "Universal Qur'an Navigation System",
    "splash.tagline": "From Revelation to Understanding",
    "splash.ayah": "This is the Book about which there is no doubt, a guidance for mankind.",
    "splash.skip": "Skip",
    "s1.eyebrow": "A Message To Humanity",
    "s1.headline": "The Qur'an Was Revealed For Humanity",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "O Humankind",
    "s1.text": "A timeless message for every nation, every language, every generation.",
    "s1.ayahLabel": "Selected Ayah · Qur'an 2:185",
    "s1.ayah": "The Qur'an was revealed as guidance for mankind.",
    "s1.hadithLabel": "Related Hadith",
    "s1.hadith": "The best among you are those who learn the Qur'an and teach it.",
    "s1.cta1": "Read Qur'an", "s1.cta2": "Explore Knowledge", "s1.cta3": "Begin Research",
    "s2.eyebrow": "Why Should Humanity Study The Qur'an?",
    "s2.headline": "Knowledge Begins With Revelation",
    "s2.ayahLabel": "Featured Ayah · Qur'an 96:1–5",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "Read in the name of your Lord.",
    "s2.hadithLabel": "Featured Hadith",
    "s2.hadith": "Seeking knowledge is an obligation upon every Muslim.",
    "s2.c1t": "Self Understanding", "s2.c1d": "Discover who you are.",
    "s2.c2t": "Purpose", "s2.c2d": "Understand why you exist.",
    "s2.c3t": "Wisdom", "s2.c3d": "Learn how to live.",
    "s2.c4t": "Guidance", "s2.c4d": "Find direction in life.",
    "s2.c5t": "Character", "s2.c5d": "Develop noble conduct.",
    "s2.c6t": "Civilization", "s2.c6d": "Build better societies.",
    "s3.eyebrow": "The Qur'an As a Living Knowledge Network",
    "s3.headline": "Explore Connections Hidden Across The Qur'an",
    "s3.text": "Every verse exists within a larger network of meanings, themes, stories, and wisdom.",
    "s3.f1": "Knowledge Graph", "s3.f2": "Thematic Navigation", "s3.f3": "Semantic Search",
    "s3.f4": "Root Word Analysis", "s3.f5": "Tafseer Connections",
    "s4.eyebrow": "Invitation To Learn",
    "s4.headline": "For Students, Thinkers And Researchers",
    "s4.ayahLabel": "Selected Ayah · Qur'an 39:9",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "Are those who know equal to those who do not know?",
    "s4.hadithLabel": "Hadith",
    "s4.hadith": "Whoever follows a path seeking knowledge, Allah makes a path to Paradise easy for him.",
    "s4.cta1": "Research the Qur'an", "s4.cta2": "Explore Topics", "s4.cta3": "Study Tafseer",
    "s5.eyebrow": "Discover Evidence",
    "s5.headline": "For Those Seeking Answers",
    "s5.sub": "Questions deserve investigation.",
    "s5.ayahLabel": "Featured Ayah · Qur'an 10:101",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "Observe what is in the heavens and the earth.",
    "s5.hadithLabel": "Supporting Hadith",
    "s5.hadith": "Wisdom is the lost property of the believer.",
    "s5.c1": "Science & Creation", "s5.c2": "History", "s5.c3": "Language",
    "s5.c4": "Preservation", "s5.c5": "Prophecies", "s5.c6": "Ethics",
    "s6.eyebrow": "For The Thoughtful Skeptic",
    "s6.headline": "Take A Closer Look",
    "s6.ayahLabel": "Ayah · Qur'an 4:82",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "Do they not reflect upon the Qur'an?",
    "s6.text": "The Qur'an repeatedly invites reflection, examination, reasoning, and understanding. No prior belief is required to begin reading.",
    "s6.cta1": "Read Before Judging", "s6.cta2": "Explore The Evidence", "s6.cta3": "Navigate The Qur'an",
    "s7.eyebrow": "For The Open-Minded Non-Believer",
    "s7.headline": "An Invitation, Not A Demand",
    "s7.ayahLabel": "Ayah · Qur'an 16:125",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "Invite to the way of your Lord with wisdom and good instruction.",
    "s7.hadithLabel": "Supporting Hadith",
    "s7.hadith": "Make things easy and do not make them difficult.",
    "s7.text": "You are welcome to explore the Qur'an at your own pace. No pressure. No assumptions. Only an invitation to understand.",
    "s8.eyebrow": "The Qur'anic Challenge",
    "s8.headline": "Explore The Qur'an For Yourself",
    "s8.ayahLabel": "Ayah · Qur'an 2:23",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "If you are in doubt about what We have revealed to Our servant…",
    "s8.text": "For centuries, readers, scholars, linguists, historians, and researchers have examined the Qur'an from countless perspectives. The invitation remains open.",
    "s8.verbs": "Read. Study. Investigate. Reflect.",
    "s8.cta1": "Start Reading", "s8.cta2": "Start Searching", "s8.cta3": "Start Researching",
    "s9.eyebrow": "Platform Showcase",
    "s9.p1t": "Read", "s9.p1d": "By Surah, Juz, Hizb, Ruku",
    "s9.p2t": "Search", "s9.p2d": "Advanced search engine",
    "s9.p3t": "Research", "s9.p3d": "Research workspace",
    "s9.p4t": "Tafseer", "s9.p4d": "Multi-source integration",
    "s9.p5t": "Knowledge Graph", "s9.p5d": "Relationship mapping",
    "s9.p6t": "Audio", "s9.p6d": "Synchronized recitation",
    "s10.eyebrow": "Explore The Qur'an",
    "s10.placeholder": "Search anything…",
    "s10.chips": "Mercy, Moses, Justice, Charity, Family, Women, Knowledge, Prayer, Patience, Creation, Science, History",
    "s11.eyebrow": "Statistics",
    "s11.surahs": "Surahs", "s11.ayat": "Ayat", "s11.juz": "Juz", "s11.hizb": "Hizb", "s11.pages": "Pages",
    "s11.topics": "Thousands of Topics",
    "s11.note": "Generated directly from the metadata package.",
    "s12.headline": "Begin Your Journey Through The Qur'an",
    "s12.verbs": "Read. Navigate. Discover. Research. Reflect.",
    "s12.cta1": "Read The Qur'an", "s12.cta2": "Search The Qur'an", "s12.cta3": "Explore Knowledge Graph",
    "footer.name": "Universal Qur'an Navigation System",
    "footer.motto": "From Revelation to Understanding. From Reading to Discovery. From Pages to Knowledge.",
    "footer.rights": "A project of Quraner Fariwala",
    "f.mj": "MJ Ahmad",
    "f.rights": "All rights reserved",
    "footer.install": "Install & share",
    "install.pageTitle": "Install & share · UQNS",
    "install.pageDesc": "Install UQNS as an Android app, or share it with family and friends by link, QR code or message."
  },
  bn: {
    "reader.title": "কুরআন রিডার · UQNS",
    "reader.verses.few": "আয়াত",
    "reader.desc": "সূরা, জুয, হিযব বা পৃষ্ঠা অনুযায়ী কুরআন পড়ুন। উসমানী বা সরল পাঠ এবং একটি অনুবাদ বা তাফসীর বেছে নিন।",
    "reader.navBy": "অনুযায়ী দেখুন",
    "reader.mode.sura": "সূরা",
    "reader.mode.juz": "জুয",
    "reader.mode.hizb": "হিযব",
    "reader.mode.page": "পৃষ্ঠা",
    "reader.goto": "যান",
    "reader.prev": "পূর্ববর্তী",
    "reader.next": "পরবর্তী",
    "reader.text": "আরবি পাঠ",
    "reader.script.uthmani": "উসমানী",
    "reader.script.simple": "সরল",
    "reader.tr.label": "অনুবাদ বা তাফসীর",
    "reader.tr.none": "কিছু নয়",
    "reader.tr.groupT": "অনুবাদ",
    "reader.tr.groupF": "তাফসীর",
    "reader.loading": "লোড হচ্ছে…",
    "reader.error": "ডেটা ফাইল লোড করা যায়নি। data ফোল্ডারটি reader.html-এর পাশে আছে কি না দেখুন।",
    "reader.retry": "আবার চেষ্টা করুন",
    "reader.verses": "আয়াত",
    "reader.meccan": "মাক্কী",
    "reader.medinan": "মাদানী",
    "reader.sajda": "সিজদা",
    "reader.source": "উৎস",
    "footer.credit": "© 2026 MJ Ahmad - All rights reserved",
    "theme.label": "থিম", "theme.toLight": "হালকা থিমে যান", "theme.toDark": "গাঢ় থিমে যান",
    "search.pending": "সার্চ ইনডেক্স এখনও যুক্ত হয়নি। ধাপ ১-এ এখানে আসবে।",
    "search.loading": "কুরআনের ডেটা লোড হচ্ছে…",
    "nav.mushaf": "মুসহাফ",
    "mushaf.title": "মুসহাফ · UQNS",
    "mushaf.desc": "মদিনা মুসহাফ পৃষ্ঠা ধরে ধরে ও পারা ধরে ধরে, হিফজের জন্য তিলাওয়াতসহ।",
    "mushaf.pageAlt": "মুসহাফের পৃষ্ঠা {n}",
    "mushaf.pageOf": "পৃষ্ঠা {n} / {total}",
    "mushaf.juz": "পারা {n}",
    "mushaf.pages": "পৃষ্ঠা {from}–{to}",
    "mushaf.surahStarts": "সূরা {name} শুরু",
    "mushaf.juzList": "পারা",
    "mushaf.audio": "তিলাওয়াত",
    "mushaf.play": "চালান",
    "mushaf.pause": "বিরতি",
    "mushaf.paused": "বিরতি দেওয়া হয়েছে",
    "mushaf.playPage": "এই পৃষ্ঠা চালান",
    "mushaf.audioReady": "একজন কারি নির্বাচন করে চালান চাপুন",
    "mushaf.audioLoading": "লোড হচ্ছে…",
    "mushaf.audioError": "অডিও চালানো যায়নি। ইন্টারনেট সংযোগ দেখুন, বা অন্য কারি বেছে নিন।",
    "mushaf.qari": "কারি",
    "mushaf.style": "ধরন",
    "mushaf.murattal": "মুরাত্তাল (স্বাভাবিক)",
    "mushaf.mujawwad": "মুজাওয়াদ (ধীর)",
    "mushaf.speed": "গতি",
    "mushaf.repeatAyah": "প্রতি আয়াত পুনরাবৃত্তি",
    "mushaf.repeatPage": "পৃষ্ঠা পুনরাবৃত্তি",
    "mushaf.pdf": "এই পৃষ্ঠা PDF হিসেবে খুলুন",
    "mushaf.missing": "এই পৃষ্ঠার ছবি এখনও যুক্ত হয়নি।",
    "mushaf.next": "পরের পৃষ্ঠা",
    "mushaf.prev": "আগের পৃষ্ঠা",
    "mushaf.go": "যান",
    "mushaf.close": "বন্ধ",
    "mushaf.prevAyah": "আগের আয়াত",
    "mushaf.nextAyah": "পরের আয়াত",
    "mushaf.jump": "পৃষ্ঠায় যান (১–৬০৪)",
    "search.count": "{n}টি ফলাফল",
    "search.countOf": "{total}টির মধ্যে প্রথম {n}টি দেখানো হচ্ছে",
    "search.none": "“{q}” এর জন্য কোনো ফলাফল নেই।",
    "search.error": "কুরআনের ডেটা লোড করা যায়নি। পেজ রিফ্রেশ করে আবার চেষ্টা করুন।",
    "search.open": "{ref} খুলুন",
    "search.enterQuery": "একটি শব্দ, সূরার নাম, বা 2:255-এর মতো উল্লেখ লিখুন।",
    "search.surahsHead": "সূরা", "search.versesHead": "আয়াত",
    "s13.eyebrow": "গবেষণা", "s13.headline": "জ্ঞান-গ্রাফ অন্বেষণ করুন",
    "s13.text": "আয়াত, বিষয় ও তথ্যসূত্র একটি নেটওয়ার্কে যুক্ত। গবেষণা-টুলগুলো ধাপে ধাপে তৈরি হচ্ছে।",
    "s13.c1t": "আন্তঃসম্পর্কিত উল্লেখ", "s13.c1d": "একই বিষয়, শব্দ বা মূল ধাতুর আয়াতগুলো একে অপরের সাথে যুক্ত।",
    "s13.c2t": "বিষয়ভিত্তিক সূচি", "s13.c2d": "বিষয় ধরে ব্রাউজ করুন এবং সেই বিষয়ের সব আয়াতে যান।",
    "s13.c3t": "নামযুক্ত সূত্র", "s13.c3d": "প্রতিটি দাবির সূত্র যাচাইযোগ্য হওয়া উচিত।",
    "meta.title": "UQNS · সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "meta.description": "কুরআনের একটি ডিজিটাল প্রবেশদ্বার — পড়ুন, খুঁজুন, গবেষণা করুন ও চিন্তা করুন।",
    "nav.read": "পড়ুন", "nav.navigate": "নেভিগেট", "nav.discover": "আবিষ্কার", "nav.research": "গবেষণা",
    "nav.tafseer": "তাফসীর", "nav.resources": "রিসোর্স", "nav.community": "কমিউনিটি", "nav.about": "পরিচিতি",
    "search.placeholder": "কুরআনের যেকোনো বিষয় খুঁজুন…", "search.button": "খুঁজুন",
    "lang.label": "ভাষা",
    "splash.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "splash.tagline": "অবতরণ থেকে উপলব্ধি পর্যন্ত",
    "splash.ayah": "এটি সেই কিতাব, যাতে কোনো সন্দেহ নেই; মানবজাতির জন্য পথনির্দেশ।",
    "splash.skip": "এড়িয়ে যান",
    "s1.eyebrow": "মানবজাতির প্রতি একটি বার্তা",
    "s1.headline": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "হে মানবজাতি",
    "s1.text": "প্রতিটি জাতি, প্রতিটি ভাষা, প্রতিটি প্রজন্মের জন্য একটি চিরন্তন বার্তা।",
    "s1.ayahLabel": "নির্বাচিত আয়াত · কুরআন ২:১৮৫",
    "s1.ayah": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য পথনির্দেশ হিসেবে।",
    "s1.hadithLabel": "সংশ্লিষ্ট হাদীস",
    "s1.hadith": "তোমাদের মধ্যে সর্বোত্তম তারা, যারা কুরআন শিক্ষা করে এবং শিক্ষা দেয়।",
    "s1.cta1": "কুরআন পড়ুন", "s1.cta2": "জ্ঞান অন্বেষণ করুন", "s1.cta3": "গবেষণা শুরু করুন",
    "s2.eyebrow": "মানবজাতি কেন কুরআন অধ্যয়ন করবে?",
    "s2.headline": "জ্ঞানের শুরু অবতরণ থেকে",
    "s2.ayahLabel": "বিশেষ আয়াত · কুরআন ৯৬:১–৫",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "পাঠ করুন আপনার প্রতিপালকের নামে।",
    "s2.hadithLabel": "বিশেষ হাদীস",
    "s2.hadith": "জ্ঞান অর্জন প্রত্যেক মুসলিমের উপর কর্তব্য।",
    "s2.c1t": "আত্ম-উপলব্ধি", "s2.c1d": "নিজেকে চিনুন।",
    "s2.c2t": "উদ্দেশ্য", "s2.c2d": "কেন আমরা আছি, তা বুঝুন।",
    "s2.c3t": "প্রজ্ঞা", "s2.c3d": "কীভাবে জীবন যাপন করতে হয়, শিখুন।",
    "s2.c4t": "পথনির্দেশ", "s2.c4d": "জীবনের দিশা খুঁজুন।",
    "s2.c5t": "চরিত্র", "s2.c5d": "মহৎ আচরণ গড়ে তুলুন।",
    "s2.c6t": "সভ্যতা", "s2.c6d": "উন্নত সমাজ গড়ুন।",
    "s3.eyebrow": "কুরআন: একটি জীবন্ত জ্ঞান-নেটওয়ার্ক",
    "s3.headline": "কুরআন জুড়ে লুকানো সংযোগগুলো আবিষ্কার করুন",
    "s3.text": "প্রতিটি আয়াত অর্থ, বিষয়, কাহিনি ও প্রজ্ঞার এক বৃহত্তর নেটওয়ার্কের অংশ।",
    "s3.f1": "জ্ঞান-গ্রাফ", "s3.f2": "বিষয়ভিত্তিক নেভিগেশন", "s3.f3": "সিম্যান্টিক সার্চ",
    "s3.f4": "মূল শব্দ বিশ্লেষণ", "s3.f5": "তাফসীরের সংযোগ",
    "s4.eyebrow": "শেখার আমন্ত্রণ",
    "s4.headline": "শিক্ষার্থী, চিন্তাবিদ ও গবেষকদের জন্য",
    "s4.ayahLabel": "নির্বাচিত আয়াত · কুরআন ৩৯:৯",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "যারা জানে এবং যারা জানে না, তারা কি সমান?",
    "s4.hadithLabel": "হাদীস",
    "s4.hadith": "যে ব্যক্তি জ্ঞান অনুসন্ধানের পথে চলে, আল্লাহ তার জন্য জান্নাতের পথ সহজ করেন।",
    "s4.cta1": "কুরআন গবেষণা করুন", "s4.cta2": "বিষয়সমূহ অন্বেষণ করুন", "s4.cta3": "তাফসীর পড়ুন",
    "s5.eyebrow": "প্রমাণ অনুসন্ধান",
    "s5.headline": "যারা উত্তর খুঁজছেন, তাদের জন্য",
    "s5.sub": "প্রশ্ন অনুসন্ধানের দাবি রাখে।",
    "s5.ayahLabel": "বিশেষ আয়াত · কুরআন ১০:১০১",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "আসমান ও জমিনে যা আছে তা পর্যবেক্ষণ করো।",
    "s5.hadithLabel": "সহায়ক হাদীস",
    "s5.hadith": "প্রজ্ঞা মুমিনের হারানো সম্পদ।",
    "s5.c1": "বিজ্ঞান ও সৃষ্টি", "s5.c2": "ইতিহাস", "s5.c3": "ভাষা",
    "s5.c4": "সংরক্ষণ", "s5.c5": "ভবিষ্যদ্বাণী", "s5.c6": "নৈতিকতা",
    "s6.eyebrow": "চিন্তাশীল সংশয়ী মানুষের জন্য",
    "s6.headline": "একটু গভীরভাবে দেখুন",
    "s6.ayahLabel": "আয়াত · কুরআন ৪:৮২",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "তারা কি কুরআন নিয়ে চিন্তা করে না?",
    "s6.text": "কুরআন বারবার চিন্তা, পরীক্ষা, যুক্তি ও উপলব্ধির আহ্বান জানায়। পড়া শুরু করতে কোনো পূর্বশর্ত নেই।",
    "s6.cta1": "বিচারের আগে পড়ুন", "s6.cta2": "প্রমাণ অনুসন্ধান করুন", "s6.cta3": "কুরআনে পথ খুঁজুন",
    "s7.eyebrow": "উন্মুক্তমনা অবিশ্বাসীর জন্য",
    "s7.headline": "একটি আমন্ত্রণ, কোনো দাবি নয়",
    "s7.ayahLabel": "আয়াত · কুরআন ১৬:১২৫",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "হিকমত ও উত্তম উপদেশের মাধ্যমে আহ্বান করো।",
    "s7.hadithLabel": "সহায়ক হাদীস",
    "s7.hadith": "সহজ করো, কঠিন করো না।",
    "s7.text": "আপনার নিজের গতিতে কুরআন অন্বেষণে আপনাকে স্বাগত। কোনো চাপ নেই। কোনো পূর্ব-অনুমান নেই। শুধু বোঝার একটি আমন্ত্রণ।",
    "s8.eyebrow": "কুরআনের চ্যালেঞ্জ",
    "s8.headline": "নিজে নিজে কুরআন অন্বেষণ করুন",
    "s8.ayahLabel": "আয়াত · কুরআন ২:২৩",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "যদি তোমরা এ বিষয়ে সন্দেহে থাকো…",
    "s8.text": "শতাব্দীর পর শতাব্দী ধরে পাঠক, আলেম, ভাষাবিদ, ঐতিহাসিক ও গবেষকরা কুরআনকে নানা দৃষ্টিকোণ থেকে পর্যালোচনা করে আসছেন। আমন্ত্রণ এখনও উন্মুক্ত।",
    "s8.verbs": "পড়ুন। অধ্যয়ন করুন। অনুসন্ধান করুন। চিন্তা করুন।",
    "s8.cta1": "পড়া শুরু করুন", "s8.cta2": "অনুসন্ধান শুরু করুন", "s8.cta3": "গবেষণা শুরু করুন",
    "s9.eyebrow": "প্ল্যাটফর্ম পরিচিতি",
    "s9.p1t": "পড়ুন", "s9.p1d": "সূরা, জুয, হিযব, রুকু অনুযায়ী",
    "s9.p2t": "খোঁজ", "s9.p2d": "উন্নত সার্চ ইঞ্জিন",
    "s9.p3t": "গবেষণা", "s9.p3d": "গবেষণা ওয়ার্কস্পেস",
    "s9.p4t": "তাফসীর", "s9.p4d": "একাধিক উৎসের সমন্বয়",
    "s9.p5t": "জ্ঞান-গ্রাফ", "s9.p5d": "সম্পর্ক-মানচিত্র",
    "s9.p6t": "অডিও", "s9.p6d": "সমন্বিত তিলাওয়াত",
    "s10.eyebrow": "কুরআন অন্বেষণ করুন",
    "s10.placeholder": "যেকোনো কিছু খুঁজুন…",
    "s10.chips": "রহমত, মূসা, ন্যায়বিচার, সদকা, পরিবার, নারী, জ্ঞান, সালাত, ধৈর্য, সৃষ্টি, বিজ্ঞান, ইতিহাস",
    "s11.eyebrow": "পরিসংখ্যান",
    "s11.surahs": "সূরা", "s11.ayat": "আয়াত", "s11.juz": "জুয", "s11.hizb": "হিযব", "s11.pages": "পৃষ্ঠা",
    "s11.topics": "হাজারো বিষয়",
    "s11.note": "মেটাডেটা প্যাকেজ থেকে সরাসরি তৈরি।",
    "s12.headline": "কুরআনের পথে আপনার যাত্রা শুরু করুন",
    "s12.verbs": "পড়ুন। নেভিগেট করুন। আবিষ্কার করুন। গবেষণা করুন। চিন্তা করুন।",
    "s12.cta1": "কুরআন পড়ুন", "s12.cta2": "কুরআনে খুঁজুন", "s12.cta3": "জ্ঞান-গ্রাফ দেখুন",
    "footer.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "footer.motto": "অবতরণ থেকে উপলব্ধি। পড়া থেকে আবিষ্কার। পৃষ্ঠা থেকে জ্ঞান।",
    "footer.install": "ইনস্টল ও শেয়ার",
    "footer.rights": "কোরআনের ফেরিওয়ালার একটি প্রকল্প",
    "f.mj": "এম জে আহমদ",
    "f.rights": "সর্বস্বত্ব সংরক্ষিত",
    "install.pageTitle": "ইনস্টল ও শেয়ার · UQNS",
    "install.pageDesc": "UQNS Android অ্যাপ হিসেবে ইনস্টল করুন, অথবা লিংক, QR কোড বা মেসেজে পরিবার ও বন্ধুদের সাথে শেয়ার করুন।"
  },
  ar: {
    "reader.title": "قارئ القرآن · UQNS",
    "reader.verses.few": "آيات",
    "reader.desc": "اقرأ القرآن بحسب السورة أو الجزء أو الحزب أو الصفحة، بالرسم العثماني أو المبسّط مع ترجمة أو تفسير.",
    "reader.navBy": "تصفح حسب",
    "reader.mode.sura": "سورة",
    "reader.mode.juz": "جزء",
    "reader.mode.hizb": "حزب",
    "reader.mode.page": "صفحة",
    "reader.goto": "انتقل إلى",
    "reader.prev": "السابق",
    "reader.next": "التالي",
    "reader.text": "النص العربي",
    "reader.script.uthmani": "عثماني",
    "reader.script.simple": "مبسّط",
    "reader.tr.label": "الترجمة أو التفسير",
    "reader.tr.none": "بدون",
    "reader.tr.groupT": "الترجمات",
    "reader.tr.groupF": "التفاسير",
    "reader.loading": "جارٍ التحميل…",
    "reader.error": "تعذّر تحميل ملف البيانات. تأكد من وجود مجلد data بجوار reader.html.",
    "reader.retry": "أعد المحاولة",
    "reader.verses": "آية",
    "reader.meccan": "مكية",
    "reader.medinan": "مدنية",
    "reader.sajda": "سجدة",
    "reader.source": "المصدر",
    "footer.credit": "© 2026 MJ Ahmad - All rights reserved",
    "theme.label": "المظهر", "theme.toLight": "التبديل إلى الوضع الفاتح", "theme.toDark": "التبديل إلى الوضع الداكن",
    "search.pending": "فهرس البحث غير متصل بعد، وسيظهر هنا في المرحلة الأولى.",
    "search.loading": "جارٍ تحميل بيانات القرآن…",
    "nav.mushaf": "المصحف",
    "mushaf.title": "المصحف · UQNS",
    "mushaf.desc": "المصحف المدني صفحة صفحة وجزءاً جزءاً، مع التلاوة للحفظ.",
    "mushaf.pageAlt": "صفحة {n} من المصحف",
    "mushaf.pageOf": "الصفحة {n} / {total}",
    "mushaf.juz": "الجزء {n}",
    "mushaf.pages": "الصفحات {from}–{to}",
    "mushaf.surahStarts": "تبدأ سورة {name}",
    "mushaf.juzList": "الأجزاء",
    "mushaf.audio": "التلاوة",
    "mushaf.play": "تشغيل",
    "mushaf.pause": "إيقاف",
    "mushaf.paused": "متوقف مؤقتاً",
    "mushaf.playPage": "تشغيل هذه الصفحة",
    "mushaf.audioReady": "اختر قارئاً ثم اضغط تشغيل",
    "mushaf.audioLoading": "جارٍ التحميل…",
    "mushaf.audioError": "تعذّر تشغيل الصوت. تحقق من الاتصال أو اختر قارئاً آخر.",
    "mushaf.qari": "القارئ",
    "mushaf.style": "الأداء",
    "mushaf.murattal": "مرتل",
    "mushaf.mujawwad": "مجوّد",
    "mushaf.speed": "السرعة",
    "mushaf.repeatAyah": "تكرار كل آية",
    "mushaf.repeatPage": "تكرار الصفحة",
    "mushaf.pdf": "فتح هذه الصفحة بصيغة PDF",
    "mushaf.missing": "لم تُضَف صورة هذه الصفحة بعد.",
    "mushaf.next": "الصفحة التالية",
    "mushaf.prev": "الصفحة السابقة",
    "mushaf.go": "انتقل",
    "mushaf.close": "إغلاق",
    "mushaf.prevAyah": "الآية السابقة",
    "mushaf.nextAyah": "الآية التالية",
    "mushaf.jump": "انتقل إلى الصفحة (١–٦٠٤)",
    "search.count": "{n} نتيجة",
    "search.countOf": "عرض {n} من أصل {total} نتيجة",
    "search.none": "لا نتائج لـ «{q}».",
    "search.error": "تعذّر تحميل بيانات القرآن. أعد تحميل الصفحة وحاول مجدداً.",
    "search.open": "افتح {ref}",
    "search.enterQuery": "اكتب كلمة أو اسم سورة أو إشارة مثل 2:255.",
    "search.surahsHead": "السور", "search.versesHead": "الآيات",
    "s13.eyebrow": "البحث", "s13.headline": "استكشف رسم المعرفة",
    "s13.text": "آيات وموضوعات ومراجع مترابطة في شبكة واحدة. تُبنى أدوات البحث على مراحل.",
    "s13.c1t": "الإحالات المتقاطعة", "s13.c1d": "آيات تشترك في موضوع أو لفظ أو جذر، مترابطة فيما بينها.",
    "s13.c2t": "الفهرس الموضوعي", "s13.c2d": "تصفّح حسب الموضوع وانتقل منه إلى كل آية تتناوله.",
    "s13.c3t": "مصادر مسمّاة", "s13.c3d": "ينبغي أن يُرَدّ كل ادعاء إلى مصدر مسمّى يمكن التحقق منه.",
    "meta.title": "UQNS · نظام القرآن الكريم الشامل للملاحة",
    "meta.description": "مدخل رقمي إلى القرآن الكريم — اقرأ وابحث وادرس وتأمّل.",
    "nav.read": "القراءة", "nav.navigate": "التصفح", "nav.discover": "اكتشف", "nav.research": "البحث",
    "nav.tafseer": "التفسير", "nav.resources": "المصادر", "nav.community": "المجتمع", "nav.about": "عن المشروع",
    "search.placeholder": "ابحث عن أي موضوع في القرآن…", "search.button": "بحث",
    "lang.label": "اللغة",
    "splash.name": "نظام القرآن الكريم الشامل للملاحة",
    "splash.tagline": "من الوحي إلى الفهم",
    "splash.ayah": "ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ",
    "splash.skip": "تخطَّ",
    "s1.eyebrow": "رسالة إلى الإنسانية",
    "s1.headline": "أُنزل القرآن للناس جميعاً",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "أيها الناس",
    "s1.text": "رسالة خالدة لكل أمة ولكل لغة ولكل جيل.",
    "s1.ayahLabel": "آية مختارة · البقرة ٢:١٨٥",
    "s1.ayah": "شَهْرُ رَمَضَانَ الَّذِي أُنزِلَ فِيهِ الْقُرْآنُ هُدًى لِّلنَّاسِ",
    "s1.hadithLabel": "حديث ذو صلة",
    "s1.hadith": "خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ",
    "s1.cta1": "اقرأ القرآن", "s1.cta2": "استكشف المعرفة", "s1.cta3": "ابدأ البحث",
    "s2.eyebrow": "لماذا ينبغي للإنسانية أن تدرس القرآن؟",
    "s2.headline": "العلم يبدأ من الوحي",
    "s2.ayahLabel": "آية مميزة · العلق ٩٦:١–٥",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "",
    "s2.hadithLabel": "حديث مميز",
    "s2.hadith": "طَلَبُ الْعِلْمِ فَرِيضَةٌ عَلَى كُلِّ مُسْلِمٍ",
    "s2.c1t": "فهم الذات", "s2.c1d": "اكتشف من أنت.",
    "s2.c2t": "الغاية", "s2.c2d": "افهم لماذا وُجدت.",
    "s2.c3t": "الحكمة", "s2.c3d": "تعلّم كيف تعيش.",
    "s2.c4t": "الهداية", "s2.c4d": "اعثر على الاتجاه في حياتك.",
    "s2.c5t": "الخُلُق", "s2.c5d": "نمِّ السلوك الكريم.",
    "s2.c6t": "العمران", "s2.c6d": "ابنِ مجتمعات أفضل.",
    "s3.eyebrow": "القرآن شبكة معرفية حيّة",
    "s3.headline": "استكشف الروابط الخفية عبر القرآن",
    "s3.text": "كل آية تقع ضمن شبكة أوسع من المعاني والموضوعات والقصص والحكم.",
    "s3.f1": "رسم المعرفة", "s3.f2": "التصفح الموضوعي", "s3.f3": "البحث الدلالي",
    "s3.f4": "تحليل الجذور", "s3.f5": "روابط التفسير",
    "s4.eyebrow": "دعوة إلى التعلّم",
    "s4.headline": "للطلاب والمفكرين والباحثين",
    "s4.ayahLabel": "آية مختارة · الزمر ٣٩:٩",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "",
    "s4.hadithLabel": "حديث",
    "s4.hadith": "مَنْ سَلَكَ طَرِيقًا يَلْتَمِسُ فِيهِ عِلْمًا سَهَّلَ اللَّهُ لَهُ بِهِ طَرِيقًا إِلَى الْجَنَّةِ",
    "s4.cta1": "ابحث في القرآن", "s4.cta2": "استكشف الموضوعات", "s4.cta3": "ادرس التفسير",
    "s5.eyebrow": "البحث عن الدليل",
    "s5.headline": "لمن يبحث عن الإجابات",
    "s5.sub": "الأسئلة تستحق البحث والتقصّي.",
    "s5.ayahLabel": "آية مميزة · يونس ١٠:١٠١",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "",
    "s5.hadithLabel": "حديث داعم",
    "s5.hadith": "الْكَلِمَةُ الْحِكْمَةُ ضَالَّةُ الْمُؤْمِنِ",
    "s5.c1": "العلم والخلق", "s5.c2": "التاريخ", "s5.c3": "اللغة",
    "s5.c4": "الحفظ", "s5.c5": "النبوءات", "s5.c6": "الأخلاق",
    "s6.eyebrow": "للمتشكك المتأمل",
    "s6.headline": "ألقِ نظرة أعمق",
    "s6.ayahLabel": "آية · النساء ٤:٨٢",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "",
    "s6.text": "يدعو القرآن مراراً إلى التدبر والنظر والتعقل والفهم، ولا يُشترط اعتقاد مسبق للبدء بالقراءة.",
    "s6.cta1": "اقرأ قبل أن تحكم", "s6.cta2": "استكشف الأدلة", "s6.cta3": "تصفّح القرآن",
    "s7.eyebrow": "لغير المؤمن المنفتح",
    "s7.headline": "دعوة لا إلزام",
    "s7.ayahLabel": "آية · النحل ١٦:١٢٥",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "",
    "s7.hadithLabel": "حديث داعم",
    "s7.hadith": "يَسِّرُوا وَلَا تُعَسِّرُوا",
    "s7.text": "أنت مرحب بك لاستكشاف القرآن على مهلك. بلا ضغط، وبلا افتراضات، دعوة فقط إلى الفهم.",
    "s8.eyebrow": "التحدي القرآني",
    "s8.headline": "استكشف القرآن بنفسك",
    "s8.ayahLabel": "آية · البقرة ٢:٢٣",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "",
    "s8.text": "قرأ القرآن وتدبّره قرون من القراء والعلماء واللغويين والمؤرخين والباحثين من زوايا لا تُحصى. والدعوة ما زالت مفتوحة.",
    "s8.verbs": "اقرأ. ادرس. تحقّق. تأمّل.",
    "s8.cta1": "ابدأ القراءة", "s8.cta2": "ابدأ البحث", "s8.cta3": "ابدأ الدراسة",
    "s9.eyebrow": "منصة المشروع",
    "s9.p1t": "القراءة", "s9.p1d": "حسب السورة والجزء والحزب والركوع",
    "s9.p2t": "البحث", "s9.p2d": "محرك بحث متقدم",
    "s9.p3t": "الدراسة", "s9.p3d": "بيئة بحث متكاملة",
    "s9.p4t": "التفسير", "s9.p4d": "تكامل مصادر متعددة",
    "s9.p5t": "رسم المعرفة", "s9.p5d": "خريطة العلاقات",
    "s9.p6t": "الصوت", "s9.p6d": "تلاوة متزامنة",
    "s10.eyebrow": "استكشف القرآن",
    "s10.placeholder": "ابحث عن أي شيء…",
    "s10.chips": "الرحمة، موسى، العدل، الصدقة، الأسرة، المرأة، العلم، الصلاة، الصبر، الخلق، العلم والكون، التاريخ",
    "s11.eyebrow": "إحصاءات",
    "s11.surahs": "سورة", "s11.ayat": "آية", "s11.juz": "جزءاً", "s11.hizb": "حزباً", "s11.pages": "صفحة",
    "s11.topics": "آلاف الموضوعات",
    "s11.note": "مستخرجة مباشرة من حزمة البيانات الوصفية.",
    "s12.headline": "ابدأ رحلتك في القرآن",
    "s12.verbs": "اقرأ. تصفّح. اكتشف. ابحث. تأمّل.",
    "s12.cta1": "اقرأ القرآن", "s12.cta2": "ابحث في القرآن", "s12.cta3": "استكشف رسم المعرفة",
    "footer.name": "نظام القرآن الكريم الشامل للملاحة",
    "footer.motto": "من الوحي إلى الفهم. من القراءة إلى الاكتشاف. من الصفحات إلى المعرفة.",
    "footer.rights": "مشروع من قرانر فاريوالا",
    "f.mj": "محمد جعفر أحمد",
    "f.rights": "جميع الحقوق محفوظة",
    "footer.install": "التثبيت والمشاركة",
    "install.pageTitle": "التثبيت والمشاركة · UQNS",
    "install.pageDesc": "ثبّت UQNS كتطبيق أندرويد، أو شاركه مع الأهل والأصدقاء برابط أو رمز QR أو رسالة."
  }
};

```

---

## assets/js/i18n1.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `i18n1.js`
- Extension: `.js`
- Size: `41.19 KB`
- SHA256: `ee2e0d1ab38ce1013063bbd11392547994c8ce5989d8908b812c9afefae3ee16`

### Full Content

```javascript
/* UQNS — UI and homepage copy. Keys are shared by en, bn and ar.
   Quranic text: taken from the UQNS README (translations) and the
   official Arabic verse/hadith wording. Verify before publishing. */
window.UQNS_I18N = {
  en: {
    "reader.title": "Qur'an Reader · UQNS",
    "reader.verses.few": "verses",
    "reader.desc": "Read the Qur'an by sura, juz, hizb or page, with the Uthmani or Simple text and a translation or tafsir.",
    "reader.navBy": "Browse by",
    "reader.mode.sura": "Sura",
    "reader.mode.juz": "Juz",
    "reader.mode.hizb": "Hizb",
    "reader.mode.page": "Page",
    "reader.goto": "Go to",
    "reader.prev": "Previous",
    "reader.next": "Next",
    "reader.text": "Arabic text",
    "reader.script.uthmani": "Uthmani",
    "reader.script.simple": "Simple",
    "reader.tr.label": "Translation or tafsir",
    "reader.tr.none": "None",
    "reader.tr.groupT": "Translations",
    "reader.tr.groupF": "Tafsir",
    "reader.loading": "Loading…",
    "reader.error": "Could not load the data file. Check that the data folder is next to reader.html.",
    "reader.retry": "Try again",
    "reader.verses": "verses",
    "reader.meccan": "Meccan",
    "reader.medinan": "Medinan",
    "reader.sajda": "Prostration",
    "reader.source": "Source",
    "footer.credit": "Quran text and metadata: MJ QN Quran Navigator Project, CC BY 3.0 ·",
    "theme.label": "Theme", "theme.toLight": "Switch to light mode", "theme.toDark": "Switch to dark mode",
    "search.pending": "Search index is not connected yet. It will appear here in Phase 1.",
    "search.loading": "Loading the Qur'an data…",
    "nav.mushaf": "Mushaf",
    "mushaf.title": "Mushaf · UQNS",
    "mushaf.desc": "Madinah Mushaf page by page and juz by juz, with recitation for memorisation.",
    "mushaf.pageAlt": "Mushaf page {n}",
    "mushaf.pageOf": "Page {n} / {total}",
    "mushaf.juz": "Juz {n}",
    "mushaf.pages": "Pages {from}–{to}",
    "mushaf.surahStarts": "Surah {name} begins",
    "mushaf.juzList": "Juz",
    "mushaf.audio": "Recitation",
    "mushaf.play": "Play",
    "mushaf.pause": "Pause",
    "mushaf.paused": "Paused",
    "mushaf.playPage": "Play this page",
    "mushaf.audioReady": "Choose a reciter and press play",
    "mushaf.audioLoading": "Loading…",
    "mushaf.audioError": "Audio could not be played. Check your connection, or try another reciter.",
    "mushaf.qari": "Reciter",
    "mushaf.style": "Style",
    "mushaf.murattal": "Murattal (normal)",
    "mushaf.mujawwad": "Mujawwad (slow)",
    "mushaf.speed": "Speed",
    "mushaf.repeatAyah": "Repeat each ayah",
    "mushaf.repeatPage": "Repeat the page",
    "mushaf.pdf": "Open this page as PDF",
    "mushaf.missing": "This page image has not been added yet.",
    "mushaf.next": "Next page",
    "mushaf.prev": "Previous page",
    "mushaf.go": "Go",
    "mushaf.close": "Close",
    "mushaf.prevAyah": "Previous ayah",
    "mushaf.nextAyah": "Next ayah",
    "mushaf.jump": "Go to page (1–604)",
    "search.count": "{n} results",
    "search.countOf": "Showing {n} of {total} results",
    "search.none": "No results for “{q}”.",
    "search.error": "The Qur'an data could not be loaded. Refresh the page and try again.",
    "search.open": "Open {ref}",
    "search.enterQuery": "Type a word, a surah name, or a reference such as 2:255.",
    "search.surahsHead": "Surahs", "search.versesHead": "Ayahs",
    "s13.eyebrow": "Research", "s13.headline": "Explore the Knowledge Graph",
    "s13.text": "Verses, themes and references linked as one network. Research tools are being built in stages.",
    "s13.c1t": "Cross-references", "s13.c1d": "Verses that share a theme, a word or a root, linked to each other.",
    "s13.c2t": "Thematic index", "s13.c2d": "Browse by topic and move from a topic to every verse about it.",
    "s13.c3t": "Named sources", "s13.c3d": "Every claim should trace back to a named source you can check.",
    "meta.title": "UQNS · Universal Qur'an Navigation System",
    "meta.description": "A Digital Entrance into the Qur'an — read, search, research and reflect.",
    "nav.read": "Read", "nav.navigate": "Navigate", "nav.discover": "Discover", "nav.research": "Research",
    "nav.tafseer": "Tafseer", "nav.resources": "Resources", "nav.community": "Community", "nav.about": "About",
    "search.placeholder": "Search anything in the Qur'an…", "search.button": "Search",
    "lang.label": "Language",
    "splash.name": "Universal Qur'an Navigation System",
    "splash.tagline": "From Revelation to Understanding",
    "splash.ayah": "This is the Book about which there is no doubt, a guidance for mankind.",
    "splash.skip": "Skip",
    "s1.eyebrow": "A Message To Humanity",
    "s1.headline": "The Qur'an Was Revealed For Humanity",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "O Humankind",
    "s1.text": "A timeless message for every nation, every language, every generation.",
    "s1.ayahLabel": "Selected Ayah · Qur'an 2:185",
    "s1.ayah": "The Qur'an was revealed as guidance for mankind.",
    "s1.hadithLabel": "Related Hadith",
    "s1.hadith": "The best among you are those who learn the Qur'an and teach it.",
    "s1.cta1": "Read Qur'an", "s1.cta2": "Explore Knowledge", "s1.cta3": "Begin Research",
    "s2.eyebrow": "Why Should Humanity Study The Qur'an?",
    "s2.headline": "Knowledge Begins With Revelation",
    "s2.ayahLabel": "Featured Ayah · Qur'an 96:1–5",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "Read in the name of your Lord.",
    "s2.hadithLabel": "Featured Hadith",
    "s2.hadith": "Seeking knowledge is an obligation upon every Muslim.",
    "s2.c1t": "Self Understanding", "s2.c1d": "Discover who you are.",
    "s2.c2t": "Purpose", "s2.c2d": "Understand why you exist.",
    "s2.c3t": "Wisdom", "s2.c3d": "Learn how to live.",
    "s2.c4t": "Guidance", "s2.c4d": "Find direction in life.",
    "s2.c5t": "Character", "s2.c5d": "Develop noble conduct.",
    "s2.c6t": "Civilization", "s2.c6d": "Build better societies.",
    "s3.eyebrow": "The Qur'an As a Living Knowledge Network",
    "s3.headline": "Explore Connections Hidden Across The Qur'an",
    "s3.text": "Every verse exists within a larger network of meanings, themes, stories, and wisdom.",
    "s3.f1": "Knowledge Graph", "s3.f2": "Thematic Navigation", "s3.f3": "Semantic Search",
    "s3.f4": "Root Word Analysis", "s3.f5": "Tafseer Connections",
    "s4.eyebrow": "Invitation To Learn",
    "s4.headline": "For Students, Thinkers And Researchers",
    "s4.ayahLabel": "Selected Ayah · Qur'an 39:9",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "Are those who know equal to those who do not know?",
    "s4.hadithLabel": "Hadith",
    "s4.hadith": "Whoever follows a path seeking knowledge, Allah makes a path to Paradise easy for him.",
    "s4.cta1": "Research the Qur'an", "s4.cta2": "Explore Topics", "s4.cta3": "Study Tafseer",
    "s5.eyebrow": "Discover Evidence",
    "s5.headline": "For Those Seeking Answers",
    "s5.sub": "Questions deserve investigation.",
    "s5.ayahLabel": "Featured Ayah · Qur'an 10:101",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "Observe what is in the heavens and the earth.",
    "s5.hadithLabel": "Supporting Hadith",
    "s5.hadith": "Wisdom is the lost property of the believer.",
    "s5.c1": "Science & Creation", "s5.c2": "History", "s5.c3": "Language",
    "s5.c4": "Preservation", "s5.c5": "Prophecies", "s5.c6": "Ethics",
    "s6.eyebrow": "For The Thoughtful Skeptic",
    "s6.headline": "Take A Closer Look",
    "s6.ayahLabel": "Ayah · Qur'an 4:82",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "Do they not reflect upon the Qur'an?",
    "s6.text": "The Qur'an repeatedly invites reflection, examination, reasoning, and understanding. No prior belief is required to begin reading.",
    "s6.cta1": "Read Before Judging", "s6.cta2": "Explore The Evidence", "s6.cta3": "Navigate The Qur'an",
    "s7.eyebrow": "For The Open-Minded Non-Believer",
    "s7.headline": "An Invitation, Not A Demand",
    "s7.ayahLabel": "Ayah · Qur'an 16:125",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "Invite to the way of your Lord with wisdom and good instruction.",
    "s7.hadithLabel": "Supporting Hadith",
    "s7.hadith": "Make things easy and do not make them difficult.",
    "s7.text": "You are welcome to explore the Qur'an at your own pace. No pressure. No assumptions. Only an invitation to understand.",
    "s8.eyebrow": "The Qur'anic Challenge",
    "s8.headline": "Explore The Qur'an For Yourself",
    "s8.ayahLabel": "Ayah · Qur'an 2:23",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "If you are in doubt about what We have revealed to Our servant…",
    "s8.text": "For centuries, readers, scholars, linguists, historians, and researchers have examined the Qur'an from countless perspectives. The invitation remains open.",
    "s8.verbs": "Read. Study. Investigate. Reflect.",
    "s8.cta1": "Start Reading", "s8.cta2": "Start Searching", "s8.cta3": "Start Researching",
    "s9.eyebrow": "Platform Showcase",
    "s9.p1t": "Read", "s9.p1d": "By Surah, Juz, Hizb, Ruku",
    "s9.p2t": "Search", "s9.p2d": "Advanced search engine",
    "s9.p3t": "Research", "s9.p3d": "Research workspace",
    "s9.p4t": "Tafseer", "s9.p4d": "Multi-source integration",
    "s9.p5t": "Knowledge Graph", "s9.p5d": "Relationship mapping",
    "s9.p6t": "Audio", "s9.p6d": "Synchronized recitation",
    "s10.eyebrow": "Explore The Qur'an",
    "s10.placeholder": "Search anything…",
    "s10.chips": "Mercy, Moses, Justice, Charity, Family, Women, Knowledge, Prayer, Patience, Creation, Science, History",
    "s11.eyebrow": "Statistics",
    "s11.surahs": "Surahs", "s11.ayat": "Ayat", "s11.juz": "Juz", "s11.hizb": "Hizb", "s11.pages": "Pages",
    "s11.topics": "Thousands of Topics",
    "s11.note": "Generated directly from the metadata package.",
    "s12.headline": "Begin Your Journey Through The Qur'an",
    "s12.verbs": "Read. Navigate. Discover. Research. Reflect.",
    "s12.cta1": "Read The Qur'an", "s12.cta2": "Search The Qur'an", "s12.cta3": "Explore Knowledge Graph",
    "footer.name": "Universal Qur'an Navigation System",
    "footer.motto": "From Revelation to Understanding. From Reading to Discovery. From Pages to Knowledge.",
    "footer.rights": "A project of Quraner Fariwala"
  },
  bn: {
    "reader.title": "কুরআন রিডার · UQNS",
    "reader.verses.few": "আয়াত",
    "reader.desc": "সূরা, জুয, হিযব বা পৃষ্ঠা অনুযায়ী কুরআন পড়ুন। উসমানী বা সরল পাঠ এবং একটি অনুবাদ বা তাফসীর বেছে নিন।",
    "reader.navBy": "অনুযায়ী দেখুন",
    "reader.mode.sura": "সূরা",
    "reader.mode.juz": "জুয",
    "reader.mode.hizb": "হিযব",
    "reader.mode.page": "পৃষ্ঠা",
    "reader.goto": "যান",
    "reader.prev": "পূর্ববর্তী",
    "reader.next": "পরবর্তী",
    "reader.text": "আরবি পাঠ",
    "reader.script.uthmani": "উসমানী",
    "reader.script.simple": "সরল",
    "reader.tr.label": "অনুবাদ বা তাফসীর",
    "reader.tr.none": "কিছু নয়",
    "reader.tr.groupT": "অনুবাদ",
    "reader.tr.groupF": "তাফসীর",
    "reader.loading": "লোড হচ্ছে…",
    "reader.error": "ডেটা ফাইল লোড করা যায়নি। data ফোল্ডারটি reader.html-এর পাশে আছে কি না দেখুন।",
    "reader.retry": "আবার চেষ্টা করুন",
    "reader.verses": "আয়াত",
    "reader.meccan": "মাক্কী",
    "reader.medinan": "মাদানী",
    "reader.sajda": "সিজদা",
    "reader.source": "উৎস",
    "footer.credit": "কুরআনের মূল পাঠ ও মেটাডেটা: MJ QN Quran Navigator Project, CC BY 3.0 ·",
    "theme.label": "থিম", "theme.toLight": "হালকা থিমে যান", "theme.toDark": "গাঢ় থিমে যান",
    "search.pending": "সার্চ ইনডেক্স এখনও যুক্ত হয়নি। ধাপ ১-এ এখানে আসবে।",
    "search.loading": "কুরআনের ডেটা লোড হচ্ছে…",
    "nav.mushaf": "মুসহাফ",
    "mushaf.title": "মুসহাফ · UQNS",
    "mushaf.desc": "মদিনা মুসহাফ পৃষ্ঠা ধরে ধরে ও পারা ধরে ধরে, হিফজের জন্য তিলাওয়াতসহ।",
    "mushaf.pageAlt": "মুসহাফের পৃষ্ঠা {n}",
    "mushaf.pageOf": "পৃষ্ঠা {n} / {total}",
    "mushaf.juz": "পারা {n}",
    "mushaf.pages": "পৃষ্ঠা {from}–{to}",
    "mushaf.surahStarts": "সূরা {name} শুরু",
    "mushaf.juzList": "পারা",
    "mushaf.audio": "তিলাওয়াত",
    "mushaf.play": "চালান",
    "mushaf.pause": "বিরতি",
    "mushaf.paused": "বিরতি দেওয়া হয়েছে",
    "mushaf.playPage": "এই পৃষ্ঠা চালান",
    "mushaf.audioReady": "একজন কারি নির্বাচন করে চালান চাপুন",
    "mushaf.audioLoading": "লোড হচ্ছে…",
    "mushaf.audioError": "অডিও চালানো যায়নি। ইন্টারনেট সংযোগ দেখুন, বা অন্য কারি বেছে নিন।",
    "mushaf.qari": "কারি",
    "mushaf.style": "ধরন",
    "mushaf.murattal": "মুরাত্তাল (স্বাভাবিক)",
    "mushaf.mujawwad": "মুজাওয়াদ (ধীর)",
    "mushaf.speed": "গতি",
    "mushaf.repeatAyah": "প্রতি আয়াত পুনরাবৃত্তি",
    "mushaf.repeatPage": "পৃষ্ঠা পুনরাবৃত্তি",
    "mushaf.pdf": "এই পৃষ্ঠা PDF হিসেবে খুলুন",
    "mushaf.missing": "এই পৃষ্ঠার ছবি এখনও যুক্ত হয়নি।",
    "mushaf.next": "পরের পৃষ্ঠা",
    "mushaf.prev": "আগের পৃষ্ঠা",
    "mushaf.go": "যান",
    "mushaf.close": "বন্ধ",
    "mushaf.prevAyah": "আগের আয়াত",
    "mushaf.nextAyah": "পরের আয়াত",
    "mushaf.jump": "পৃষ্ঠায় যান (১–৬০৪)",
    "search.count": "{n}টি ফলাফল",
    "search.countOf": "{total}টির মধ্যে প্রথম {n}টি দেখানো হচ্ছে",
    "search.none": "“{q}” এর জন্য কোনো ফলাফল নেই।",
    "search.error": "কুরআনের ডেটা লোড করা যায়নি। পেজ রিফ্রেশ করে আবার চেষ্টা করুন।",
    "search.open": "{ref} খুলুন",
    "search.enterQuery": "একটি শব্দ, সূরার নাম, বা 2:255-এর মতো উল্লেখ লিখুন।",
    "search.surahsHead": "সূরা", "search.versesHead": "আয়াত",
    "s13.eyebrow": "গবেষণা", "s13.headline": "জ্ঞান-গ্রাফ অন্বেষণ করুন",
    "s13.text": "আয়াত, বিষয় ও তথ্যসূত্র একটি নেটওয়ার্কে যুক্ত। গবেষণা-টুলগুলো ধাপে ধাপে তৈরি হচ্ছে।",
    "s13.c1t": "আন্তঃসম্পর্কিত উল্লেখ", "s13.c1d": "একই বিষয়, শব্দ বা মূল ধাতুর আয়াতগুলো একে অপরের সাথে যুক্ত।",
    "s13.c2t": "বিষয়ভিত্তিক সূচি", "s13.c2d": "বিষয় ধরে ব্রাউজ করুন এবং সেই বিষয়ের সব আয়াতে যান।",
    "s13.c3t": "নামযুক্ত সূত্র", "s13.c3d": "প্রতিটি দাবির সূত্র যাচাইযোগ্য হওয়া উচিত।",
    "meta.title": "UQNS · সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "meta.description": "কুরআনের একটি ডিজিটাল প্রবেশদ্বার — পড়ুন, খুঁজুন, গবেষণা করুন ও চিন্তা করুন।",
    "nav.read": "পড়ুন", "nav.navigate": "নেভিগেট", "nav.discover": "আবিষ্কার", "nav.research": "গবেষণা",
    "nav.tafseer": "তাফসীর", "nav.resources": "রিসোর্স", "nav.community": "কমিউনিটি", "nav.about": "পরিচিতি",
    "search.placeholder": "কুরআনের যেকোনো বিষয় খুঁজুন…", "search.button": "খুঁজুন",
    "lang.label": "ভাষা",
    "splash.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "splash.tagline": "অবতরণ থেকে উপলব্ধি পর্যন্ত",
    "splash.ayah": "এটি সেই কিতাব, যাতে কোনো সন্দেহ নেই; মানবজাতির জন্য পথনির্দেশ।",
    "splash.skip": "এড়িয়ে যান",
    "s1.eyebrow": "মানবজাতির প্রতি একটি বার্তা",
    "s1.headline": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "হে মানবজাতি",
    "s1.text": "প্রতিটি জাতি, প্রতিটি ভাষা, প্রতিটি প্রজন্মের জন্য একটি চিরন্তন বার্তা।",
    "s1.ayahLabel": "নির্বাচিত আয়াত · কুরআন ২:১৮৫",
    "s1.ayah": "কুরআন অবতীর্ণ হয়েছে মানবজাতির জন্য পথনির্দেশ হিসেবে।",
    "s1.hadithLabel": "সংশ্লিষ্ট হাদীস",
    "s1.hadith": "তোমাদের মধ্যে সর্বোত্তম তারা, যারা কুরআন শিক্ষা করে এবং শিক্ষা দেয়।",
    "s1.cta1": "কুরআন পড়ুন", "s1.cta2": "জ্ঞান অন্বেষণ করুন", "s1.cta3": "গবেষণা শুরু করুন",
    "s2.eyebrow": "মানবজাতি কেন কুরআন অধ্যয়ন করবে?",
    "s2.headline": "জ্ঞানের শুরু অবতরণ থেকে",
    "s2.ayahLabel": "বিশেষ আয়াত · কুরআন ৯৬:১–৫",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "পাঠ করুন আপনার প্রতিপালকের নামে।",
    "s2.hadithLabel": "বিশেষ হাদীস",
    "s2.hadith": "জ্ঞান অর্জন প্রত্যেক মুসলিমের উপর কর্তব্য।",
    "s2.c1t": "আত্ম-উপলব্ধি", "s2.c1d": "নিজেকে চিনুন।",
    "s2.c2t": "উদ্দেশ্য", "s2.c2d": "কেন আমরা আছি, তা বুঝুন।",
    "s2.c3t": "প্রজ্ঞা", "s2.c3d": "কীভাবে জীবন যাপন করতে হয়, শিখুন।",
    "s2.c4t": "পথনির্দেশ", "s2.c4d": "জীবনের দিশা খুঁজুন।",
    "s2.c5t": "চরিত্র", "s2.c5d": "মহৎ আচরণ গড়ে তুলুন।",
    "s2.c6t": "সভ্যতা", "s2.c6d": "উন্নত সমাজ গড়ুন।",
    "s3.eyebrow": "কুরআন: একটি জীবন্ত জ্ঞান-নেটওয়ার্ক",
    "s3.headline": "কুরআন জুড়ে লুকানো সংযোগগুলো আবিষ্কার করুন",
    "s3.text": "প্রতিটি আয়াত অর্থ, বিষয়, কাহিনি ও প্রজ্ঞার এক বৃহত্তর নেটওয়ার্কের অংশ।",
    "s3.f1": "জ্ঞান-গ্রাফ", "s3.f2": "বিষয়ভিত্তিক নেভিগেশন", "s3.f3": "সিম্যান্টিক সার্চ",
    "s3.f4": "মূল শব্দ বিশ্লেষণ", "s3.f5": "তাফসীরের সংযোগ",
    "s4.eyebrow": "শেখার আমন্ত্রণ",
    "s4.headline": "শিক্ষার্থী, চিন্তাবিদ ও গবেষকদের জন্য",
    "s4.ayahLabel": "নির্বাচিত আয়াত · কুরআন ৩৯:৯",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "যারা জানে এবং যারা জানে না, তারা কি সমান?",
    "s4.hadithLabel": "হাদীস",
    "s4.hadith": "যে ব্যক্তি জ্ঞান অনুসন্ধানের পথে চলে, আল্লাহ তার জন্য জান্নাতের পথ সহজ করেন।",
    "s4.cta1": "কুরআন গবেষণা করুন", "s4.cta2": "বিষয়সমূহ অন্বেষণ করুন", "s4.cta3": "তাফসীর পড়ুন",
    "s5.eyebrow": "প্রমাণ অনুসন্ধান",
    "s5.headline": "যারা উত্তর খুঁজছেন, তাদের জন্য",
    "s5.sub": "প্রশ্ন অনুসন্ধানের দাবি রাখে।",
    "s5.ayahLabel": "বিশেষ আয়াত · কুরআন ১০:১০১",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "আসমান ও জমিনে যা আছে তা পর্যবেক্ষণ করো।",
    "s5.hadithLabel": "সহায়ক হাদীস",
    "s5.hadith": "প্রজ্ঞা মুমিনের হারানো সম্পদ।",
    "s5.c1": "বিজ্ঞান ও সৃষ্টি", "s5.c2": "ইতিহাস", "s5.c3": "ভাষা",
    "s5.c4": "সংরক্ষণ", "s5.c5": "ভবিষ্যদ্বাণী", "s5.c6": "নৈতিকতা",
    "s6.eyebrow": "চিন্তাশীল সংশয়ী মানুষের জন্য",
    "s6.headline": "একটু গভীরভাবে দেখুন",
    "s6.ayahLabel": "আয়াত · কুরআন ৪:৮২",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "তারা কি কুরআন নিয়ে চিন্তা করে না?",
    "s6.text": "কুরআন বারবার চিন্তা, পরীক্ষা, যুক্তি ও উপলব্ধির আহ্বান জানায়। পড়া শুরু করতে কোনো পূর্বশর্ত নেই।",
    "s6.cta1": "বিচারের আগে পড়ুন", "s6.cta2": "প্রমাণ অনুসন্ধান করুন", "s6.cta3": "কুরআনে পথ খুঁজুন",
    "s7.eyebrow": "উন্মুক্তমনা অবিশ্বাসীর জন্য",
    "s7.headline": "একটি আমন্ত্রণ, কোনো দাবি নয়",
    "s7.ayahLabel": "আয়াত · কুরআন ১৬:১২৫",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "হিকমত ও উত্তম উপদেশের মাধ্যমে আহ্বান করো।",
    "s7.hadithLabel": "সহায়ক হাদীস",
    "s7.hadith": "সহজ করো, কঠিন করো না।",
    "s7.text": "আপনার নিজের গতিতে কুরআন অন্বেষণে আপনাকে স্বাগত। কোনো চাপ নেই। কোনো পূর্ব-অনুমান নেই। শুধু বোঝার একটি আমন্ত্রণ।",
    "s8.eyebrow": "কুরআনের চ্যালেঞ্জ",
    "s8.headline": "নিজে নিজে কুরআন অন্বেষণ করুন",
    "s8.ayahLabel": "আয়াত · কুরআন ২:২৩",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "যদি তোমরা এ বিষয়ে সন্দেহে থাকো…",
    "s8.text": "শতাব্দীর পর শতাব্দী ধরে পাঠক, আলেম, ভাষাবিদ, ঐতিহাসিক ও গবেষকরা কুরআনকে নানা দৃষ্টিকোণ থেকে পর্যালোচনা করে আসছেন। আমন্ত্রণ এখনও উন্মুক্ত।",
    "s8.verbs": "পড়ুন। অধ্যয়ন করুন। অনুসন্ধান করুন। চিন্তা করুন।",
    "s8.cta1": "পড়া শুরু করুন", "s8.cta2": "অনুসন্ধান শুরু করুন", "s8.cta3": "গবেষণা শুরু করুন",
    "s9.eyebrow": "প্ল্যাটফর্ম পরিচিতি",
    "s9.p1t": "পড়ুন", "s9.p1d": "সূরা, জুয, হিযব, রুকু অনুযায়ী",
    "s9.p2t": "খোঁজ", "s9.p2d": "উন্নত সার্চ ইঞ্জিন",
    "s9.p3t": "গবেষণা", "s9.p3d": "গবেষণা ওয়ার্কস্পেস",
    "s9.p4t": "তাফসীর", "s9.p4d": "একাধিক উৎসের সমন্বয়",
    "s9.p5t": "জ্ঞান-গ্রাফ", "s9.p5d": "সম্পর্ক-মানচিত্র",
    "s9.p6t": "অডিও", "s9.p6d": "সমন্বিত তিলাওয়াত",
    "s10.eyebrow": "কুরআন অন্বেষণ করুন",
    "s10.placeholder": "যেকোনো কিছু খুঁজুন…",
    "s10.chips": "রহমত, মূসা, ন্যায়বিচার, সদকা, পরিবার, নারী, জ্ঞান, সালাত, ধৈর্য, সৃষ্টি, বিজ্ঞান, ইতিহাস",
    "s11.eyebrow": "পরিসংখ্যান",
    "s11.surahs": "সূরা", "s11.ayat": "আয়াত", "s11.juz": "জুয", "s11.hizb": "হিযব", "s11.pages": "পৃষ্ঠা",
    "s11.topics": "হাজারো বিষয়",
    "s11.note": "মেটাডেটা প্যাকেজ থেকে সরাসরি তৈরি।",
    "s12.headline": "কুরআনের পথে আপনার যাত্রা শুরু করুন",
    "s12.verbs": "পড়ুন। নেভিগেট করুন। আবিষ্কার করুন। গবেষণা করুন। চিন্তা করুন।",
    "s12.cta1": "কুরআন পড়ুন", "s12.cta2": "কুরআনে খুঁজুন", "s12.cta3": "জ্ঞান-গ্রাফ দেখুন",
    "footer.name": "সার্বজনীন কুরআন নেভিগেশন সিস্টেম",
    "footer.motto": "অবতরণ থেকে উপলব্ধি। পড়া থেকে আবিষ্কার। পৃষ্ঠা থেকে জ্ঞান।",
    "footer.rights": "কুরানার ফরিওয়ালার একটি প্রকল্প"
  },
  ar: {
    "reader.title": "قارئ القرآن · UQNS",
    "reader.verses.few": "آيات",
    "reader.desc": "اقرأ القرآن بحسب السورة أو الجزء أو الحزب أو الصفحة، بالرسم العثماني أو المبسّط مع ترجمة أو تفسير.",
    "reader.navBy": "تصفح حسب",
    "reader.mode.sura": "سورة",
    "reader.mode.juz": "جزء",
    "reader.mode.hizb": "حزب",
    "reader.mode.page": "صفحة",
    "reader.goto": "انتقل إلى",
    "reader.prev": "السابق",
    "reader.next": "التالي",
    "reader.text": "النص العربي",
    "reader.script.uthmani": "عثماني",
    "reader.script.simple": "مبسّط",
    "reader.tr.label": "الترجمة أو التفسير",
    "reader.tr.none": "بدون",
    "reader.tr.groupT": "الترجمات",
    "reader.tr.groupF": "التفاسير",
    "reader.loading": "جارٍ التحميل…",
    "reader.error": "تعذّر تحميل ملف البيانات. تأكد من وجود مجلد data بجوار reader.html.",
    "reader.retry": "أعد المحاولة",
    "reader.verses": "آية",
    "reader.meccan": "مكية",
    "reader.medinan": "مدنية",
    "reader.sajda": "سجدة",
    "reader.source": "المصدر",
    "footer.credit": "نص القرآن والبيانات الوصفية: مشروع MJ QN Quran Navigator، CC BY 3.0 ·",
    "theme.label": "المظهر", "theme.toLight": "التبديل إلى الوضع الفاتح", "theme.toDark": "التبديل إلى الوضع الداكن",
    "search.pending": "فهرس البحث غير متصل بعد، وسيظهر هنا في المرحلة الأولى.",
    "search.loading": "جارٍ تحميل بيانات القرآن…",
    "nav.mushaf": "المصحف",
    "mushaf.title": "المصحف · UQNS",
    "mushaf.desc": "المصحف المدني صفحة صفحة وجزءاً جزءاً، مع التلاوة للحفظ.",
    "mushaf.pageAlt": "صفحة {n} من المصحف",
    "mushaf.pageOf": "الصفحة {n} / {total}",
    "mushaf.juz": "الجزء {n}",
    "mushaf.pages": "الصفحات {from}–{to}",
    "mushaf.surahStarts": "تبدأ سورة {name}",
    "mushaf.juzList": "الأجزاء",
    "mushaf.audio": "التلاوة",
    "mushaf.play": "تشغيل",
    "mushaf.pause": "إيقاف",
    "mushaf.paused": "متوقف مؤقتاً",
    "mushaf.playPage": "تشغيل هذه الصفحة",
    "mushaf.audioReady": "اختر قارئاً ثم اضغط تشغيل",
    "mushaf.audioLoading": "جارٍ التحميل…",
    "mushaf.audioError": "تعذّر تشغيل الصوت. تحقق من الاتصال أو اختر قارئاً آخر.",
    "mushaf.qari": "القارئ",
    "mushaf.style": "الأداء",
    "mushaf.murattal": "مرتل",
    "mushaf.mujawwad": "مجوّد",
    "mushaf.speed": "السرعة",
    "mushaf.repeatAyah": "تكرار كل آية",
    "mushaf.repeatPage": "تكرار الصفحة",
    "mushaf.pdf": "فتح هذه الصفحة بصيغة PDF",
    "mushaf.missing": "لم تُضَف صورة هذه الصفحة بعد.",
    "mushaf.next": "الصفحة التالية",
    "mushaf.prev": "الصفحة السابقة",
    "mushaf.go": "انتقل",
    "mushaf.close": "إغلاق",
    "mushaf.prevAyah": "الآية السابقة",
    "mushaf.nextAyah": "الآية التالية",
    "mushaf.jump": "انتقل إلى الصفحة (١–٦٠٤)",
    "search.count": "{n} نتيجة",
    "search.countOf": "عرض {n} من أصل {total} نتيجة",
    "search.none": "لا نتائج لـ «{q}».",
    "search.error": "تعذّر تحميل بيانات القرآن. أعد تحميل الصفحة وحاول مجدداً.",
    "search.open": "افتح {ref}",
    "search.enterQuery": "اكتب كلمة أو اسم سورة أو إشارة مثل 2:255.",
    "search.surahsHead": "السور", "search.versesHead": "الآيات",
    "s13.eyebrow": "البحث", "s13.headline": "استكشف رسم المعرفة",
    "s13.text": "آيات وموضوعات ومراجع مترابطة في شبكة واحدة. تُبنى أدوات البحث على مراحل.",
    "s13.c1t": "الإحالات المتقاطعة", "s13.c1d": "آيات تشترك في موضوع أو لفظ أو جذر، مترابطة فيما بينها.",
    "s13.c2t": "الفهرس الموضوعي", "s13.c2d": "تصفّح حسب الموضوع وانتقل منه إلى كل آية تتناوله.",
    "s13.c3t": "مصادر مسمّاة", "s13.c3d": "ينبغي أن يُرَدّ كل ادعاء إلى مصدر مسمّى يمكن التحقق منه.",
    "meta.title": "UQNS · نظام القرآن الكريم الشامل للملاحة",
    "meta.description": "مدخل رقمي إلى القرآن الكريم — اقرأ وابحث وادرس وتأمّل.",
    "nav.read": "القراءة", "nav.navigate": "التصفح", "nav.discover": "اكتشف", "nav.research": "البحث",
    "nav.tafseer": "التفسير", "nav.resources": "المصادر", "nav.community": "المجتمع", "nav.about": "عن المشروع",
    "search.placeholder": "ابحث عن أي موضوع في القرآن…", "search.button": "بحث",
    "lang.label": "اللغة",
    "splash.name": "نظام القرآن الكريم الشامل للملاحة",
    "splash.tagline": "من الوحي إلى الفهم",
    "splash.ayah": "ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ",
    "splash.skip": "تخطَّ",
    "s1.eyebrow": "رسالة إلى الإنسانية",
    "s1.headline": "أُنزل القرآن للناس جميعاً",
    "s1.arabic": "يَا أَيُّهَا النَّاسُ",
    "s1.call": "أيها الناس",
    "s1.text": "رسالة خالدة لكل أمة ولكل لغة ولكل جيل.",
    "s1.ayahLabel": "آية مختارة · البقرة ٢:١٨٥",
    "s1.ayah": "شَهْرُ رَمَضَانَ الَّذِي أُنزِلَ فِيهِ الْقُرْآنُ هُدًى لِّلنَّاسِ",
    "s1.hadithLabel": "حديث ذو صلة",
    "s1.hadith": "خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ",
    "s1.cta1": "اقرأ القرآن", "s1.cta2": "استكشف المعرفة", "s1.cta3": "ابدأ البحث",
    "s2.eyebrow": "لماذا ينبغي للإنسانية أن تدرس القرآن؟",
    "s2.headline": "العلم يبدأ من الوحي",
    "s2.ayahLabel": "آية مميزة · العلق ٩٦:١–٥",
    "s2.ayah": "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
    "s2.ayahTr": "",
    "s2.hadithLabel": "حديث مميز",
    "s2.hadith": "طَلَبُ الْعِلْمِ فَرِيضَةٌ عَلَى كُلِّ مُسْلِمٍ",
    "s2.c1t": "فهم الذات", "s2.c1d": "اكتشف من أنت.",
    "s2.c2t": "الغاية", "s2.c2d": "افهم لماذا وُجدت.",
    "s2.c3t": "الحكمة", "s2.c3d": "تعلّم كيف تعيش.",
    "s2.c4t": "الهداية", "s2.c4d": "اعثر على الاتجاه في حياتك.",
    "s2.c5t": "الخُلُق", "s2.c5d": "نمِّ السلوك الكريم.",
    "s2.c6t": "العمران", "s2.c6d": "ابنِ مجتمعات أفضل.",
    "s3.eyebrow": "القرآن شبكة معرفية حيّة",
    "s3.headline": "استكشف الروابط الخفية عبر القرآن",
    "s3.text": "كل آية تقع ضمن شبكة أوسع من المعاني والموضوعات والقصص والحكم.",
    "s3.f1": "رسم المعرفة", "s3.f2": "التصفح الموضوعي", "s3.f3": "البحث الدلالي",
    "s3.f4": "تحليل الجذور", "s3.f5": "روابط التفسير",
    "s4.eyebrow": "دعوة إلى التعلّم",
    "s4.headline": "للطلاب والمفكرين والباحثين",
    "s4.ayahLabel": "آية مختارة · الزمر ٣٩:٩",
    "s4.ayah": "هَلْ يَسْتَوِي الَّذِينَ يَعْلَمُونَ وَالَّذِينَ لَا يَعْلَمُونَ",
    "s4.ayahTr": "",
    "s4.hadithLabel": "حديث",
    "s4.hadith": "مَنْ سَلَكَ طَرِيقًا يَلْتَمِسُ فِيهِ عِلْمًا سَهَّلَ اللَّهُ لَهُ بِهِ طَرِيقًا إِلَى الْجَنَّةِ",
    "s4.cta1": "ابحث في القرآن", "s4.cta2": "استكشف الموضوعات", "s4.cta3": "ادرس التفسير",
    "s5.eyebrow": "البحث عن الدليل",
    "s5.headline": "لمن يبحث عن الإجابات",
    "s5.sub": "الأسئلة تستحق البحث والتقصّي.",
    "s5.ayahLabel": "آية مميزة · يونس ١٠:١٠١",
    "s5.ayah": "قُلِ انْظُرُوا مَاذَا فِي السَّمَاوَاتِ وَالْأَرْضِ",
    "s5.ayahTr": "",
    "s5.hadithLabel": "حديث داعم",
    "s5.hadith": "الْكَلِمَةُ الْحِكْمَةُ ضَالَّةُ الْمُؤْمِنِ",
    "s5.c1": "العلم والخلق", "s5.c2": "التاريخ", "s5.c3": "اللغة",
    "s5.c4": "الحفظ", "s5.c5": "النبوءات", "s5.c6": "الأخلاق",
    "s6.eyebrow": "للمتشكك المتأمل",
    "s6.headline": "ألقِ نظرة أعمق",
    "s6.ayahLabel": "آية · النساء ٤:٨٢",
    "s6.ayah": "أَفَلَا يَتَدَبَّرُونَ الْقُرْآنَ",
    "s6.ayahTr": "",
    "s6.text": "يدعو القرآن مراراً إلى التدبر والنظر والتعقل والفهم، ولا يُشترط اعتقاد مسبق للبدء بالقراءة.",
    "s6.cta1": "اقرأ قبل أن تحكم", "s6.cta2": "استكشف الأدلة", "s6.cta3": "تصفّح القرآن",
    "s7.eyebrow": "لغير المؤمن المنفتح",
    "s7.headline": "دعوة لا إلزام",
    "s7.ayahLabel": "آية · النحل ١٦:١٢٥",
    "s7.ayah": "ادْعُ إِلَىٰ سَبِيلِ رَبِّكَ بِالْحِكْمَةِ وَالْمَوْعِظَةِ الْحَسَنَةِ",
    "s7.ayahTr": "",
    "s7.hadithLabel": "حديث داعم",
    "s7.hadith": "يَسِّرُوا وَلَا تُعَسِّرُوا",
    "s7.text": "أنت مرحب بك لاستكشاف القرآن على مهلك. بلا ضغط، وبلا افتراضات، دعوة فقط إلى الفهم.",
    "s8.eyebrow": "التحدي القرآني",
    "s8.headline": "استكشف القرآن بنفسك",
    "s8.ayahLabel": "آية · البقرة ٢:٢٣",
    "s8.ayah": "وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا",
    "s8.ayahTr": "",
    "s8.text": "قرأ القرآن وتدبّره قرون من القراء والعلماء واللغويين والمؤرخين والباحثين من زوايا لا تُحصى. والدعوة ما زالت مفتوحة.",
    "s8.verbs": "اقرأ. ادرس. تحقّق. تأمّل.",
    "s8.cta1": "ابدأ القراءة", "s8.cta2": "ابدأ البحث", "s8.cta3": "ابدأ الدراسة",
    "s9.eyebrow": "منصة المشروع",
    "s9.p1t": "القراءة", "s9.p1d": "حسب السورة والجزء والحزب والركوع",
    "s9.p2t": "البحث", "s9.p2d": "محرك بحث متقدم",
    "s9.p3t": "الدراسة", "s9.p3d": "بيئة بحث متكاملة",
    "s9.p4t": "التفسير", "s9.p4d": "تكامل مصادر متعددة",
    "s9.p5t": "رسم المعرفة", "s9.p5d": "خريطة العلاقات",
    "s9.p6t": "الصوت", "s9.p6d": "تلاوة متزامنة",
    "s10.eyebrow": "استكشف القرآن",
    "s10.placeholder": "ابحث عن أي شيء…",
    "s10.chips": "الرحمة، موسى، العدل، الصدقة، الأسرة، المرأة، العلم، الصلاة، الصبر، الخلق، العلم والكون، التاريخ",
    "s11.eyebrow": "إحصاءات",
    "s11.surahs": "سورة", "s11.ayat": "آية", "s11.juz": "جزءاً", "s11.hizb": "حزباً", "s11.pages": "صفحة",
    "s11.topics": "آلاف الموضوعات",
    "s11.note": "مستخرجة مباشرة من حزمة البيانات الوصفية.",
    "s12.headline": "ابدأ رحلتك في القرآن",
    "s12.verbs": "اقرأ. تصفّح. اكتشف. ابحث. تأمّل.",
    "s12.cta1": "اقرأ القرآن", "s12.cta2": "ابحث في القرآن", "s12.cta3": "استكشف رسم المعرفة",
    "footer.name": "نظام القرآن الكريم الشامل للملاحة",
    "footer.motto": "من الوحي إلى الفهم. من القراءة إلى الاكتشاف. من الصفحات إلى المعرفة.",
    "footer.rights": "مشروع من قرانر فاريوالا"
  }
};

```

---

## assets/js/mushaf.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `mushaf.js`
- Extension: `.js`
- Size: `14.44 KB`
- SHA256: `deda02df1605f23e8e70ee751217b048e0857676cb947d6dce4b57f643de9dcb`

### Full Content

```javascript
/* UQNS — Madinah Mushaf viewer: page by page (604 pages) and juz by juz, with
   swipe / keyboard / buttons, deep links, and per-ayah audio for memorisation.
   Page images: assets/mushaf/pages/NNN.webp. Metadata: data/quran-data.js (QuranData).
   Ayah text for the audio panel is loaded on demand from data/quran-text/uthmani.js. */
(function () {
  var Q = window.QuranData;
  var L = window.UQNS_DATA_LOADER;
  if (!Q || !L) return;

  var SURA = Q.Sura, PAGE = Q.Page, JUZ = Q.Juz;
  var PAGES = 604, TOTAL = 6236;
  var RECITERS = window.UQNS_RECITERS || [];
  var BASE = window.UQNS_AUDIO_BASE || 'https://everyayah.com/data/';

  // ---- ayah <-> global index ------------------------------------------------------
  var GS = [], GA = [];
  for (var s = 1; s <= 114; s++) {
    for (var a = 1; a <= SURA[s][1]; a++) { var gg = SURA[s][0] + a; GS[gg] = s; GA[gg] = a; }
  }
  function g(s, a) { return SURA[s][0] + a; }
  function pageOfRef(s, a) {
    var x = g(s, a), lo = 1, hi = PAGES;
    while (lo < hi) {
      var mid = (lo + hi + 1) >> 1;
      if (g(PAGE[mid][0], PAGE[mid][1]) <= x) lo = mid; else hi = mid - 1;
    }
    return lo;
  }
  function pageRange(p) {
    var st = g(PAGE[p][0], PAGE[p][1]);
    var en = p < PAGES ? g(PAGE[p + 1][0], PAGE[p + 1][1]) - 1 : TOTAL;
    return [st, en];
  }
  function pageAyahs(p) {
    var r = pageRange(p), out = [];
    for (var x = r[0]; x <= r[1]; x++) out.push({ s: GS[x], a: GA[x] });
    return out;
  }
  function juzOfRef(s, a) {
    var x = g(s, a), j = 1;
    for (var i = 1; i <= 30; i++) if (g(JUZ[i][0], JUZ[i][1]) <= x) j = i;
    return j;
  }
  function surahsStartingOn(p) {
    var r = pageRange(p), out = [];
    for (var n = 1; n <= 114; n++) {
      var first = SURA[n][0] + 1;
      if (first >= r[0] && first <= r[1]) out.push(n);
    }
    return out;
  }

  // ---- i18n helpers --------------------------------------------------------------
  function lang() { return document.documentElement.lang || 'en'; }
  function msg(key, p) {
    var d = (window.UQNS_I18N && window.UQNS_I18N[lang()]) || {};
    var s2 = d[key] || (window.UQNS_I18N.en || {})[key] || key;
    if (p) Object.keys(p).forEach(function (k) { s2 = s2.split('{' + k + '}').join(String(p[k])); });
    return s2;
  }
  function esc(s) {
    return String(s == null ? '' : s).replace(/[&<>"']/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
  }
  function pad(n, w) { var t = String(n); while (t.length < (w || 3)) t = '0' + t; return t; }
  function surahName(n) {
    return lang() === 'ar' ? SURA[n][4] : SURA[n][5];
  }
  function reciterName(r) { return r.name[lang()] || r.name.en; }

  // ---- DOM ------------------------------------------------------------------------
  var $ = function (id) { return document.getElementById(id); };
  var img = $('pageImg'), missing = $('pageMissing'), stage = $('stage');
  var slider = $('pageSlider'), jump = $('pageJump'), counter = $('pageCounter');
  var info = $('pageInfo'), pdfBtn = $('pdfLink');
  var juzList = $('juzList'), juzPanel = $('juzPanel');
  var audioPanel = $('audioPanel'), qariSel = $('qariSel'), styleSel = $('styleSel');
  var playBtn = $('playBtn'), prevAyahBtn = $('prevAyahBtn'), nextAyahBtn = $('nextAyahBtn');
  var speedSel = $('speedSel'), repAyahSel = $('repAyahSel'), repPageSel = $('repPageSel');
  var audioLabel = $('audioLabel'), audioText = $('audioText'), audioStatus = $('audioStatus');
  var bars = document.querySelectorAll('[data-chrome]');

  var current = 1;

  // ---- page rendering -----------------------------------------------------------
  function src(p) { return 'assets/mushaf/pages/' + pad(p) + '.webp'; }

  function preload(p) {
    if (p < 1 || p > PAGES) return;
    var i = new Image(); i.src = src(p);
  }

  function renderInfo(p) {
    var ay = pageAyahs(p)[0];
    var juz = juzOfRef(ay.s, ay.a);
    var starts = surahsStartingOn(p).map(function (n) {
      return msg('mushaf.surahStarts', { name: surahName(n) });
    });
    info.innerHTML = '<span class="m-juz">' + esc(msg('mushaf.juz', { n: juz })) + '</span>' +
      '<span class="m-surah">' + esc(surahName(ay.s)) + '</span>' +
      (starts.length ? '<span class="m-starts">' + esc(starts.join(' · ')) + '</span>' : '');
  }

  function show(p, opts) {
    if (!(p >= 1 && p <= PAGES)) p = 1;
    current = p;
    missing.hidden = true;
    img.hidden = false;
    img.alt = msg('mushaf.pageAlt', { n: p });
    img.src = src(p);
    img.onerror = function () { img.hidden = true; missing.hidden = false; };
    slider.value = p;
    jump.value = p;
    counter.textContent = msg('mushaf.pageOf', { n: p, total: PAGES });
    pdfBtn.href = 'assets/mushaf/pdf/' + pad(p) + '.pdf';
    renderInfo(p);
    preload(p + 1); preload(p - 1);
    if (!(opts && opts.keepHash)) {
      var h = '#p' + p;
      if (location.hash !== h) history.replaceState(null, '', h);
    }
    try { localStorage.setItem('uqns.mushaf.page', String(p)); } catch (e) { /* storage blocked */ }
    if (audioPanel && !audioPanel.hidden) stopAudio(true);
    updateAudioLabel();
  }

  function go(p) { show(p); }
  function next() { if (current < PAGES) go(current + 1); }
  function prev() { if (current > 1) go(current - 1); }

  // ---- deep links: #p100, #j5, #s2, #s2-255 ----------------------------------------
  function fromHash() {
    var h = location.hash.replace(/^#/, '');
    var m;
    if ((m = h.match(/^p(\d{1,3})$/))) return +m[1];
    if ((m = h.match(/^j(\d{1,2})$/)) && +m[1] >= 1 && +m[1] <= 30) return pageOfRef(JUZ[+m[1]][0], JUZ[+m[1]][1]);
    if ((m = h.match(/^s(\d{1,3})(?:-(\d{1,3}))?$/)) && +m[1] >= 1 && +m[1] <= 114) {
      return pageOfRef(+m[1], m[2] ? +m[2] : 1);
    }
    return null;
  }

  // ---- juz panel --------------------------------------------------------------------
  function buildJuz() {
    var html = '';
    for (var j = 1; j <= 30; j++) {
      var st = pageOfRef(JUZ[j][0], JUZ[j][1]);
      var en = j < 30 ? pageOfRef(JUZ[j + 1][0], JUZ[j + 1][1]) : PAGES;
      var endPage = j < 30 ? (en === st ? st : en) : PAGES;
      html += '<button type="button" class="m-juz-item" data-page="' + st + '">' +
        '<b>' + esc(msg('mushaf.juz', { n: j })) + '</b>' +
        '<span>' + esc(msg('mushaf.pages', { from: st, to: endPage })) + '</span>' +
        '<span class="m-juz-surah">' + esc(surahName(JUZ[j][0])) + ' ' + JUZ[j][0] + ':' + JUZ[j][1] + '</span></button>';
    }
    juzList.innerHTML = html;
  }

  // ---- audio ---------------------------------------------------------------------
  var audio = new Audio();
  audio.preload = 'auto';
  var st = { reciter: 0, style: 'murattal', speed: 1, repAyah: 1, repPage: 1 };
  var queue = [], qi = 0, repLeft = 0, pageRepLeft = 0, playing = false, textLoaded = null;

  function loadSettings() {
    try {
      var saved = JSON.parse(localStorage.getItem('uqns.audio') || 'null');
      if (saved) Object.keys(saved).forEach(function (k) { if (k in st) st[k] = saved[k]; });
    } catch (e) { /* ignore */ }
    if (st.reciter >= RECITERS.length) st.reciter = 0;
    if (!(st.repPage >= 1)) st.repPage = 1;   // 1 = play once
    if (!(st.repAyah >= 1)) st.repAyah = 1;
  }
  function saveSettings() {
    try { localStorage.setItem('uqns.audio', JSON.stringify(st)); } catch (e) { /* ignore */ }
  }

  function fillSelectors() {
    qariSel.innerHTML = RECITERS.map(function (r, i) {
      return '<option value="' + i + '">' + esc(reciterName(r)) + '</option>';
    }).join('');
    qariSel.value = String(st.reciter);
    fillStyles();
    speedSel.value = String(st.speed);
    repAyahSel.value = String(st.repAyah);
    repPageSel.value = String(st.repPage);
  }
  function fillStyles() {
    var r = RECITERS[st.reciter];
    var opts = [['murattal', msg('mushaf.murattal')]];
    if (r.mujawwad) opts.push(['mujawwad', msg('mushaf.mujawwad')]);
    styleSel.innerHTML = opts.map(function (o) {
      return '<option value="' + o[0] + '">' + esc(o[1]) + '</option>';
    }).join('');
    if (!r[st.style]) st.style = 'murattal';
    styleSel.value = st.style;
    styleSel.disabled = opts.length < 2;
  }

  function folder() {
    var r = RECITERS[st.reciter];
    return r[st.style] || r.murattal;
  }
  function ayahUrl(a) {
    return BASE + folder() + '/' + pad(a.s, 3) + pad(a.a, 3) + '.mp3';
  }

  function setStatus(text) { audioStatus.textContent = text || ''; }

  function updateAudioLabel() {
    if (!audioLabel) return;
    var a = queue[qi];
    audioLabel.textContent = a ? surahName(a.s) + ' · ' + a.s + ':' + a.a : msg('mushaf.audioReady');
    playBtn.textContent = playing ? msg('mushaf.pause') : msg('mushaf.play');
    playBtn.setAttribute('aria-pressed', playing ? 'true' : 'false');
    loadAyahText(a);
  }

  function loadAyahText(a) {
    if (!a || !audioPanel || audioPanel.hidden) return;
    audioText.textContent = '';
    // Wait for the Qur'anic font as well, so the first paint is not a fallback font
    var fontReady = (document.fonts && document.fonts.load)
      ? document.fonts.load('22px "QPC Hafs"').catch(function () {})
      : Promise.resolve();
    Promise.all([L.text(), fontReady]).then(function (res) {
      if (!queue[qi] || queue[qi].s !== a.s || queue[qi].a !== a.a) return;
      audioText.textContent = res[0][a.s + ':' + a.a] || '';
    }).catch(function () { audioText.textContent = ''; });
  }

  function playIndex(i) {
    if (i < 0 || i >= queue.length) { stopAudio(false); return; }
    qi = i;
    audio.src = ayahUrl(queue[i]);
    audio.playbackRate = st.speed;
    setStatus(msg('mushaf.audioLoading'));
    playing = true;
    updateAudioLabel();
    var p = audio.play();
    if (p && p.catch) p.catch(function () {
      playing = false; setStatus(msg('mushaf.audioError')); updateAudioLabel();
    });
    setStatus('');
  }

  function startPage(fromStart) {
    queue = pageAyahs(current);
    qi = fromStart ? 0 : Math.max(0, Math.min(qi, queue.length - 1));
    if (queue.length === 0) return;
    repLeft = st.repAyah;
    pageRepLeft = st.repPage;
    playIndex(qi);
  }

  function togglePlay() {
    if (playing) { audio.pause(); playing = false; setStatus(msg('mushaf.paused')); updateAudioLabel(); return; }
    if (queue.length && audio.src && audio.paused && !audio.ended && audio.currentTime > 0) {
      playing = true; audio.play(); updateAudioLabel(); return;
    }
    startPage(true);
  }

  function stopAudio(resetQueue) {
    audio.pause();
    playing = false;
    if (resetQueue) { queue = []; qi = 0; setStatus(''); }
    updateAudioLabel();
  }

  audio.addEventListener('ended', function () {
    if (!playing) return;
    if (repLeft > 1) { repLeft--; playIndex(qi); return; }
    repLeft = st.repAyah;
    if (qi + 1 < queue.length) { playIndex(qi + 1); return; }
    if (pageRepLeft > 1) { pageRepLeft--; playIndex(0); return; }
    stopAudio(false);
  });
  audio.addEventListener('error', function () {
    if (!playing) return;
    playing = false; setStatus(msg('mushaf.audioError')); updateAudioLabel();
  });

  // ---- events ----------------------------------------------------------------------
  $('prevBtn').addEventListener('click', prev);
  $('nextBtn').addEventListener('click', next);
  slider.addEventListener('input', function () { go(+slider.value); });
  $('jumpForm').addEventListener('submit', function (e) {
    e.preventDefault();
    var p = parseInt(jump.value, 10);
    if (p >= 1 && p <= PAGES) go(p);
  });
  juzList.addEventListener('click', function (e) {
    var b = e.target.closest('[data-page]');
    if (!b) return;
    juzPanel.hidden = true;
    go(+b.getAttribute('data-page'));
  });
  $('juzBtn').addEventListener('click', function () { juzPanel.hidden = !juzPanel.hidden; });
  $('juzClose').addEventListener('click', function () { juzPanel.hidden = true; });
  $('audioBtn').addEventListener('click', function () {
    audioPanel.hidden = !audioPanel.hidden;
    if (!audioPanel.hidden) { updateAudioLabel(); }
  });
  $('audioClose').addEventListener('click', function () { audioPanel.hidden = true; });

  playBtn.addEventListener('click', togglePlay);
  $('playPageBtn').addEventListener('click', function () { startPage(true); });
  prevAyahBtn.addEventListener('click', function () { if (queue.length) playIndex(Math.max(0, qi - 1)); });
  nextAyahBtn.addEventListener('click', function () { if (queue.length) playIndex(Math.min(queue.length - 1, qi + 1)); });

  qariSel.addEventListener('change', function () {
    st.reciter = +qariSel.value; if (!RECITERS[st.reciter][st.style]) st.style = 'murattal';
    fillStyles(); saveSettings(); stopAudio(true);
  });
  styleSel.addEventListener('change', function () { st.style = styleSel.value; saveSettings(); stopAudio(true); });
  speedSel.addEventListener('change', function () { st.speed = +speedSel.value; audio.playbackRate = st.speed; saveSettings(); });
  repAyahSel.addEventListener('change', function () { st.repAyah = +repAyahSel.value; saveSettings(); });
  repPageSel.addEventListener('change', function () { st.repPage = +repPageSel.value; saveSettings(); });

  // Swipe: next page is to the left (Mushaf is read right to left)
  var tx = null, ty = null;
  stage.addEventListener('touchstart', function (e) { tx = e.touches[0].clientX; ty = e.touches[0].clientY; }, { passive: true });
  stage.addEventListener('touchend', function (e) {
    if (tx === null) return;
    var dx = e.changedTouches[0].clientX - tx, dy = e.changedTouches[0].clientY - ty;
    tx = null;
    if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy) * 1.5) { if (dx < 0) next(); else prev(); }
  }, { passive: true });

  // Tap the page to show or hide the toolbars (not while swiping)
  img.addEventListener('click', function () {
    bars.forEach(function (b) { b.classList.toggle('m-hidden'); });
  });

  document.addEventListener('keydown', function (e) {
    if (e.target.matches('input, select, textarea')) return;
    if (e.key === 'ArrowLeft') next();
    if (e.key === 'ArrowRight') prev();
  });

  window.addEventListener('hashchange', function () {
    var p = fromHash();
    if (p && p !== current) go(p);
  });

  document.addEventListener('uqns:lang', function () {
    buildJuz(); fillSelectors(); renderInfo(current); counter.textContent = msg('mushaf.pageOf', { n: current, total: PAGES });
    pdfBtn.title = msg('mushaf.pdf'); updateAudioLabel();
  });

  // ---- start -----------------------------------------------------------------------
  loadSettings();
  buildJuz();
  fillSelectors();
  var start = fromHash();
  if (!start) {
    try { start = +localStorage.getItem('uqns.mushaf.page') || 1; } catch (e) { start = 1; }
  }
  show(start, { keepHash: !!fromHash() });
})();

```

---

## assets/js/reader.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `reader.js`
- Extension: `.js`
- Size: `16.86 KB`
- SHA256: `f1287895f20ea0aca736a903060a7349726ceee969f1fdaf572601d2f2e371e9`

### Full Content

```javascript
/* UQNS reader — navigation by sura / juz / hizb / page, deep links via the URL hash,
   Uthmani or Simple text plus one translation or tafsir.

   Deep links:  reader.html#s2   sura 2        reader.html#j5   juz 5
                reader.html#h12  hizb 12       reader.html#p100 page 100
                reader.html#s2-255             sura 2, jumps to verse 255

   Large data files (text, translations) are added with <script> tags only when needed,
   so the page also works when opened straight from disk (file://). The Qur'anic text is
   never modified; it is only displayed. */
(function () {
  'use strict';

  var Q = window.QuranData;
  var I18N = window.UQNS_I18N;
  if (!Q || !I18N) return;

  var TOTAL = 6236;
  var SURA = Q.Sura, JUZ = Q.Juz, HQ = Q.HizbQaurter, PAGE = Q.Page, SAJDA = Q.Sajda;

  var MODES = {
    s: { max: 114, key: 'reader.mode.sura' },
    j: { max: 30,  key: 'reader.mode.juz' },
    h: { max: 60,  key: 'reader.mode.hizb' },
    p: { max: 604, key: 'reader.mode.page' }
  };
  var MODE_ORDER = ['s', 'j', 'h', 'p'];

  var SCRIPTS = {
    uthmani: { file: 'data/quran-text/uthmani.js' },
    simple:  { file: 'data/quran-text/simple.js' }
  };

  // Translation / tafsir catalogue. Labels are native-language names, so they are not translated.
  var TRANS = [
    { id: 'en.yusufali',  group: 'T', label: 'English · Yusuf Ali',          lang: 'en', dir: 'ltr', file: 'data/quran-translations/en.yusufali.js' },
    { id: 'bn.bengali',   group: 'T', label: 'বাংলা · মুহিউদ্দীন খান',        lang: 'bn', dir: 'ltr', file: 'data/quran-translations/bn.bengali.js' },
    { id: 'ar.muyassar',  group: 'F', label: 'العربية · تفسير الميسر',        lang: 'ar', dir: 'rtl', file: 'data/quran-translations/ar.muyassar.js' },
    { id: 'ar.jalalayn',  group: 'F', label: 'العربية · تفسير الجلالين',      lang: 'ar', dir: 'rtl', file: 'data/quran-translations/ar.jalalayn.js' }
  ];
  // Used until the reader picks one explicitly; follows the site language.
  var DEFAULT_TR = { en: 'en.yusufali', bn: 'bn.bengali', ar: 'ar.muyassar' };

  var KEY_SCRIPT = 'uqns.reader.script';
  var KEY_TR = 'uqns.reader.tr';
  var KEY_LAST = 'uqns.reader.last';

  /* ---------- helpers ---------- */
  function store(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
  function save(k, v) { try { localStorage.setItem(k, v); } catch (e) { /* storage unavailable */ } }
  function lang() { return document.documentElement.lang || 'en'; }
  function t(key) {
    var d = I18N[lang()] || I18N.en;
    return d[key] !== undefined ? d[key] : (I18N.en[key] || '');
  }
  function esc(s) {
    return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
  }
  function $(id) { return document.getElementById(id); }

  /* ---------- verse indexing ---------- */
  // Global verse number g runs 1..6236. SURA[n][0] is the number of verses before sura n.
  var GS = new Array(TOTAL + 2), GA = new Array(TOTAL + 2);
  (function () {
    for (var s = 1; s <= 114; s++) {
      for (var a = 1; a <= SURA[s][1]; a++) { GS[SURA[s][0] + a] = s; GA[SURA[s][0] + a] = a; }
    }
  })();
  function gidx(ref) { return ref[0] > 114 ? TOTAL + 1 : SURA[ref[0]][0] + ref[1]; }
  function ref(g) { return GS[g] + ':' + GA[g]; }

  var SAJDA_SET = {};
  SAJDA.forEach(function (x) { if (x && x.length) SAJDA_SET[x[0] + ':' + x[1]] = true; });

  // Largest i in 1..max with gidx(arr[i]) <= g
  function findIdx(arr, g, max) {
    var lo = 1, hi = max;
    while (lo < hi) {
      var mid = (lo + hi + 1) >> 1;
      if (gidx(arr[mid]) <= g) lo = mid; else hi = mid - 1;
    }
    return lo;
  }
  function juzOf(g) { return findIdx(JUZ, g, 30); }
  function hizbOf(g) { return Math.ceil(findIdx(HQ, g, 240) / 4); }
  function pageOf(g) { return findIdx(PAGE, g, 604); }

  function range(mode, n) {
    var a, b, q;
    if (mode === 's') { a = SURA[n][0] + 1; b = SURA[n][0] + SURA[n][1]; }
    else if (mode === 'j') { a = gidx(JUZ[n]); b = gidx(JUZ[n + 1]) - 1; }
    else if (mode === 'h') { q = (n - 1) * 4 + 1; a = gidx(HQ[q]); b = gidx(HQ[q + 4]) - 1; }
    else { a = gidx(PAGE[n]); b = gidx(PAGE[n + 1]) - 1; }
    return [a, b];
  }
  function unitFor(mode, g) {
    if (mode === 's') return GS[g];
    if (mode === 'j') return juzOf(g);
    if (mode === 'h') return hizbOf(g);
    return pageOf(g);
  }

  function suraName(s) { return lang() === 'ar' ? SURA[s][4] : SURA[s][5]; }
  function unitLabel(mode, n) {
    if (mode === 's') return n + '. ' + suraName(n);
    return t(MODES[mode].key) + ' ' + n + ' · ' + ref(range(mode, n)[0]);
  }
  // "3 verses": Arabic uses the plural form for 3-10 (آيات) and the singular after that (آية)
  function versesWord(n) { return t(n >= 3 && n <= 10 ? 'reader.verses.few' : 'reader.verses'); }
  function span(label, x, y) { return label + ' ' + (x === y ? x : x + '–' + y); }

  /* ---------- URL hash <-> state ---------- */
  function parse(str, allowVerse) {
    var m = /^#?([sjhp])(\d{1,3})(?:-(\d{1,3}))?$/.exec(str || '');
    if (!m) return null;
    var mode = m[1], n = +m[2];
    if (n < 1 || n > MODES[mode].max) return null;
    var v = null;
    if (allowVerse && mode === 's' && m[3]) {
      var vv = +m[3];
      if (vv >= 1 && vv <= SURA[n][1]) v = vv;
    }
    return { mode: mode, n: n, verse: v };
  }
  function current() {
    return parse(location.hash, true) || parse(store(KEY_LAST), false) || { mode: 's', n: 1, verse: null };
  }
  function hashFor(mode, n, verse) { return '#' + mode + n + (verse ? '-' + verse : ''); }
  function go(mode, n, verse) {
    var h = hashFor(mode, n, verse);
    if (location.hash === h) render(); else location.hash = h;
  }

  /* ---------- settings ---------- */
  var script = store(KEY_SCRIPT);
  if (!SCRIPTS[script]) script = 'uthmani';
  function trById(id) { for (var i = 0; i < TRANS.length; i++) if (TRANS[i].id === id) return TRANS[i]; return null; }
  var storedTr = store(KEY_TR);
  var explicitTr = storedTr === 'none' || !!trById(storedTr);
  function trChoice() {
    if (explicitTr) return storedTr;
    return DEFAULT_TR[lang()] || 'none';
  }

  /* ---------- on-demand data loading (script tags; no fetch, so file:// works) ---------- */
  var loading = {};
  function loadScript(src, check) {
    if (check()) return Promise.resolve();
    if (loading[src]) return loading[src];
    loading[src] = new Promise(function (resolve, reject) {
      var el = document.createElement('script');
      el.src = src;
      el.async = true;
      el.onload = function () { check() ? resolve() : fail(); };
      el.onerror = fail;
      function fail() {
        delete loading[src];
        if (el.parentNode) el.parentNode.removeChild(el);
        reject(new Error('Failed to load ' + src));
      }
      document.head.appendChild(el);
    });
    return loading[src];
  }
  function loadData(scriptId, trId) {
    var jobs = [loadScript(SCRIPTS[scriptId].file, function () {
      return window.QuranText && window.QuranText[scriptId];
    })];
    var tr = trById(trId);
    if (tr) {
      jobs.push(loadScript(tr.file, function () {
        return window.QuranTranslations && window.QuranTranslations[tr.id];
      }));
    }
    return Promise.all(jobs);
  }

  /* ---------- controls ---------- */
  var elBody = $('readerBody');
  var elUnit = $('unitSelect');
  var elScript = $('scriptSelect');
  var elTr = $('trSelect');
  var elInfo = $('readerInfo');
  var elCredit = $('readerCredit');
  var tabs = document.querySelectorAll('#modeTabs button');
  var steps = document.querySelectorAll('.js-step');

  var unitKey = '';
  function fillUnitSelect(mode) {
    var key = mode + '|' + lang();
    if (key === unitKey) return;
    unitKey = key;
    var html = '';
    for (var n = 1; n <= MODES[mode].max; n++) {
      html += '<option value="' + n + '">' + esc(unitLabel(mode, n)) + '</option>';
    }
    elUnit.innerHTML = html;
  }

  var optKey = '';
  function fillOptions() {
    var key = lang();
    if (key === optKey) return;
    optKey = key;
    elScript.innerHTML = Object.keys(SCRIPTS).map(function (id) {
      return '<option value="' + id + '">' + esc(t('reader.script.' + id)) + '</option>';
    }).join('');
    function group(g, title) {
      return '<optgroup label="' + esc(title) + '">' + TRANS.filter(function (x) { return x.group === g; }).map(function (x) {
        return '<option value="' + x.id + '">' + esc(x.label) + '</option>';
      }).join('') + '</optgroup>';
    }
    elTr.innerHTML = '<option value="none">' + esc(t('reader.tr.none')) + '</option>' +
      group('T', t('reader.tr.groupT')) + group('F', t('reader.tr.groupF'));
  }

  function infoText(mode, n) {
    var r = range(mode, n), a = r[0], b = r[1], parts = [];
    if (mode === 's') {
      parts.push(t(SURA[n][7] === 'Meccan' ? 'reader.meccan' : 'reader.medinan'));
      parts.push(SURA[n][1] + ' ' + versesWord(SURA[n][1]));
    } else {
      parts.push('\u200E' + ref(a) + ' – ' + ref(b));
    }
    if (mode !== 'j') parts.push(span(t('reader.mode.juz'), juzOf(a), juzOf(b)));
    if (mode !== 'h') parts.push(span(t('reader.mode.hizb'), hizbOf(a), hizbOf(b)));
    if (mode !== 'p') parts.push(span(t('reader.mode.page'), pageOf(a), pageOf(b)));
    return parts.join(' · ');
  }

  function syncControls(cur) {
    fillUnitSelect(cur.mode);
    fillOptions();
    elUnit.value = String(cur.n);
    elScript.value = script;
    elTr.value = trChoice();
    Array.prototype.forEach.call(tabs, function (b) {
      b.setAttribute('aria-pressed', b.getAttribute('data-mode') === cur.mode ? 'true' : 'false');
    });
    Array.prototype.forEach.call(steps, function (b) {
      var next = cur.n + (+b.getAttribute('data-step'));
      b.disabled = next < 1 || next > MODES[cur.mode].max;
    });
    elInfo.textContent = infoText(cur.mode, cur.n);
    var label = cur.mode === 's' ? suraName(cur.n) : t(MODES[cur.mode].key) + ' ' + cur.n;
    document.title = label + ' · ' + t('reader.title');
  }

  /* ---------- scrolling ---------- */
  function jump(el) {
    var root = document.documentElement, prev = root.style.scrollBehavior;
    root.style.scrollBehavior = 'auto';
    if (el) el.scrollIntoView({ block: 'start' }); else window.scrollTo(0, 0);
    root.style.scrollBehavior = prev;
  }
  function firstVisibleKey() {
    var list = elBody.querySelectorAll('.ayah'), limit = 150;
    for (var i = 0; i < list.length; i++) {
      if (list[i].getBoundingClientRect().bottom > limit) return list[i].getAttribute('data-key');
    }
    return null;
  }
  function verseEl(key) { return key ? $('v' + key.replace(':', '-')) : null; }

  /* ---------- rendering ---------- */
  var token = 0, builtKey = null;

  // Split the basmala from verse 1 of a sura for display only. The text itself is untouched:
  // the first four words are compared without diacritics (a few verses differ in marks).
  function skeleton(s) { return s.replace(/[\u0640\u064B-\u065F\u0670\u06D6-\u06ED]/g, ''); }
  function splitBasmala(text, basmala) {
    var words = text.split(' ');
    if (words.length <= 4) return null;
    var head = words.slice(0, 4).join(' ');
    if (skeleton(head) !== skeleton(basmala)) return null;
    return { basmala: head, rest: words.slice(4).join(' ') };
  }

  function suraHead(s, basmala) {
    var sub = '';
    if (lang() === 'en') sub = SURA[s][5] + ' · ' + SURA[s][6];
    else if (lang() === 'bn') sub = SURA[s][5];
    var html = '<header class="sura-head" id="sura-' + s + '">' +
      '<p class="sura-no">' + esc(t('reader.mode.sura')) + ' ' + s + '</p>' +
      '<h2 class="sura-ar" lang="ar" dir="rtl">' + esc(SURA[s][4]) + '</h2>' +
      (sub ? '<p class="sura-sub">' + esc(sub) + '</p>' : '') +
      '<p class="sura-meta">' + esc(t(SURA[s][7] === 'Meccan' ? 'reader.meccan' : 'reader.medinan')) +
      ' · ' + SURA[s][1] + ' ' + esc(versesWord(SURA[s][1])) + '</p></header>';
    if (basmala) {
      html += '<p class="basmala' + (script === 'simple' ? ' is-simple' : '') + '" lang="ar" dir="rtl">' + esc(basmala) + '</p>';
    }
    return html;
  }

  function build(cur) {
    var r = range(cur.mode, cur.n);
    var text = window.QuranText[script];
    var trId = trChoice();
    var tr = trById(trId);
    var trData = tr ? window.QuranTranslations[tr.id] : null;
    var basmalaRef = text['1:1'];
    var cls = script === 'simple' ? ' is-simple' : '';
    var out = [];

    for (var g = r[0]; g <= r[1]; g++) {
      var s = GS[g], a = GA[g], key = s + ':' + a, verse = text[key];
      if (a === 1) {
        var head = null;
        if (s !== 1 && s !== 9) {
          var sp = splitBasmala(verse, basmalaRef);
          if (sp) { head = sp.basmala; verse = sp.rest; }
        }
        out.push(suraHead(s, head));
      }
      var label = cur.mode === 's' ? String(a) : key;
      out.push('<article class="ayah" id="v' + s + '-' + a + '" data-key="' + key + '">' +
        '<div class="ayah-meta"><a class="ayah-no" href="#s' + s + '-' + a + '">' + label + '</a>' +
        (SAJDA_SET[key] ? '<span class="ayah-tag">۩ ' + esc(t('reader.sajda')) + '</span>' : '') + '</div>' +
        '<p class="ayah-ar' + cls + '" lang="ar" dir="rtl">' + esc(verse) + '</p>' +
        (trData && trData[key] ? '<p class="ayah-tr" lang="' + tr.lang + '" dir="' + tr.dir + '">' + esc(trData[key]) + '</p>' : '') +
        '</article>');
    }
    elBody.innerHTML = out.join('');

    var credit = esc(t('reader.text')) + ': ' + esc(t('reader.script.' + script)) +
      (tr ? ' · ' + esc(t('reader.tr.label')) + ': ' + esc(tr.label) : '') +
      ' · ' + esc(t('reader.source')) + ': <a href="https://mj-ahmad.github.io/qn" target="_blank" rel="noopener">mj-ahmad.github.io/qn</a>';
    elCredit.innerHTML = credit;
  }

  function showStatus(html) { elBody.innerHTML = '<div class="reader-status">' + html + '</div>'; }

  function render(opts) {
    opts = opts || {};
    var cur = current();
    var my = ++token;
    save(KEY_LAST, cur.mode + cur.n);
    syncControls(cur);

    var bkey = [cur.mode, cur.n, script, trChoice(), lang()].join('|');
    if (builtKey === bkey && !opts.force) {
      // Same content already on screen (e.g. only the verse in the hash changed)
      var same = verseEl(cur.verse ? cur.n + ':' + cur.verse : null);
      markTarget(same);
      jump(same);
      return;
    }

    var anchor = opts.keepScroll ? firstVisibleKey() : null;
    if (!opts.keepScroll) showStatus(esc(t('reader.loading')));
    elBody.setAttribute('aria-busy', 'true');

    loadData(script, trChoice()).then(function () {
      if (my !== token) return; // a newer navigation took over
      build(cur);
      builtKey = bkey;
      elBody.removeAttribute('aria-busy');
      var target = cur.verse ? verseEl(cur.n + ':' + cur.verse) : verseEl(anchor);
      markTarget(cur.verse ? target : null);
      jump(target);
    }).catch(function () {
      if (my !== token) return;
      builtKey = null;
      elBody.removeAttribute('aria-busy');
      showStatus('<p>' + esc(t('reader.error')) + '</p><button type="button" class="btn" id="retryBtn">' + esc(t('reader.retry')) + '</button>');
      var btn = $('retryBtn');
      if (btn) btn.addEventListener('click', function () { render({ force: true }); });
    });
  }

  function markTarget(el) {
    var old = elBody.querySelector('.is-target');
    if (old) old.classList.remove('is-target');
    if (el) el.classList.add('is-target');
  }

  /* ---------- events ---------- */
  Array.prototype.forEach.call(tabs, function (b) {
    b.addEventListener('click', function () {
      var cur = current(), mode = b.getAttribute('data-mode');
      if (mode === cur.mode) return;
      // Keep the reading position: translate the current first verse into the other unit type
      var g = cur.verse ? SURA[cur.n][0] + cur.verse : range(cur.mode, cur.n)[0];
      var n = unitFor(mode, g);
      go(mode, n, mode === 's' && GA[g] > 1 ? GA[g] : null);
    });
  });

  elUnit.addEventListener('change', function () { go(current().mode, +elUnit.value, null); });

  Array.prototype.forEach.call(steps, function (b) {
    b.addEventListener('click', function () {
      var cur = current(), n = cur.n + (+b.getAttribute('data-step'));
      if (n >= 1 && n <= MODES[cur.mode].max) go(cur.mode, n, null);
    });
  });

  elScript.addEventListener('change', function () {
    script = SCRIPTS[elScript.value] ? elScript.value : 'uthmani';
    save(KEY_SCRIPT, script);
    render({ keepScroll: true });
  });

  elTr.addEventListener('change', function () {
    storedTr = elTr.value;
    explicitTr = true;
    save(KEY_TR, storedTr);
    render({ keepScroll: true });
  });

  window.addEventListener('hashchange', function () { render(); });

  // The site's language toggle (app.js) fires this after it re-labels the page
  document.addEventListener('uqns:lang', function () { render({ keepScroll: true }); });

  /* ---------- start ---------- */
  if (!parse(location.hash, true)) {
    var c = current();
    try { history.replaceState(null, '', hashFor(c.mode, c.n, null)); } catch (e) { /* some file:// contexts block this */ }
  }
  render();
})();

```

---

## assets/js/search.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `search.js`
- Extension: `.js`
- Size: `6.25 KB`
- SHA256: `e13a51fa1331c4f0afbbd8e909719bd9e0452ffebe0cbdee67ecb4ec1a0b8a01`

### Full Content

```javascript
/* UQNS — search over the Qur'anic text, the selected translation and surah names.
   Data is loaded on the first search (see data-loader.js). Results link to reader.html. */
(function () {
  var L = window.UQNS_DATA_LOADER;
  var form = document.getElementById('bigSearch');
  var input = form ? form.querySelector('input') : null;
  var out = document.getElementById('searchResults');
  var status = document.getElementById('searchStatus');
  var header = document.getElementById('headerSearch');
  var chips = document.getElementById('searchChips');
  if (!form || !input || !out || !L) return;

  var LIMIT = 60;
  var lastQuery = '';
  var run = 0;
  var cache = {}; // language -> rows

  function lang() { return document.documentElement.lang || 'en'; }

  function msg(key, p) {
    var d = (window.UQNS_I18N && window.UQNS_I18N[lang()]) || {};
    var s = d[key] || (window.UQNS_I18N.en || {})[key] || key;
    if (p) Object.keys(p).forEach(function (k) { s = s.split('{' + k + '}').join(String(p[k])); });
    return s;
  }

  function esc(s) {
    return String(s == null ? '' : s).replace(/[&<>"']/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
  }

  // Ignore harakat, tatweel and alif variants so typing without diacritics still matches.
  function norm(s) {
    return String(s || '')
      .replace(/[\u064B-\u065F\u0670\u06D6-\u06ED\u0640]/g, '')
      .replace(/[\u0622\u0623\u0625\u0671]/g, '\u0627')
      .replace(/\u0649/g, '\u064A')
      .replace(/\s+/g, ' ')
      .trim()
      .toLowerCase();
  }

  function snippet(s, max) {
    s = String(s || '');
    return s.length > max ? s.slice(0, max) + '…' : s;
  }

  function surahName(sura, lg) {
    if (lg === 'ar') return sura[4];
    return sura[5]; // transliteration (Bengali surah names are not in the data yet)
  }

  function buildRows(translation) {
    var lg = lang();
    if (cache[lg]) return cache[lg];
    var T = window.QuranText.uthmani;
    var TR = translation || null;
    var rows = Object.keys(T).map(function (k) {
      var p = k.split(':');
      var ar = T[k];
      var tr = TR && TR[k] ? TR[k] : '';
      return { s: +p[0], a: +p[1], ar: ar, arN: norm(ar), tr: tr, trN: norm(tr) };
    });
    cache[lg] = rows;
    return rows;
  }

  function setStatus(text) { if (status) status.textContent = text || ''; }

  function showHint() {
    out.innerHTML = '';
    setStatus(msg('search.enterQuery'));
  }

  function search(query) {
    var q = (query || '').trim();
    lastQuery = q;
    if (!q) { showHint(); return; }
    var id = ++run;
    setStatus(msg('search.loading'));
    out.innerHTML = '';

    var lg = lang();
    Promise.all([L.meta(), L.text(), L.translation(lg)]).then(function (res) {
      if (id !== run) return; // a newer search started
      var rows = buildRows(res[2]);
      render(q, rows);
    }).catch(function () {
      if (id !== run) return;
      setStatus(msg('search.error'));
    });
  }

  function render(q, rows) {
    var lg = lang();
    var nq = norm(q);
    var SURA = window.QuranData.Sura;
    var html = '';

    // Direct reference, e.g. "2:255"
    var m = q.match(/^\s*(\d{1,3})\s*[:：.]\s*(\d{1,3})\s*$/);
    if (m) {
      var s = +m[1], a = +m[2];
      if (s >= 1 && s <= 114 && a >= 1 && a <= SURA[s][1]) {
        var ref = s + ':' + a;
        html += '<p class="search-direct"><a class="btn btn-primary" href="reader.html#s' + s + '-' + a + '">' +
          esc(msg('search.open', { ref: ref })) + ' · ' + esc(surahName(SURA[s], lg)) + '</a></p>';
      }
    }

    // Surah names
    var surahs = [];
    for (var i = 1; i <= 114; i++) {
      var sr = SURA[i];
      if (!nq) break;
      if (norm(sr[4]).indexOf(nq) !== -1 || sr[5].toLowerCase().indexOf(q.toLowerCase()) !== -1 ||
          sr[6].toLowerCase().indexOf(q.toLowerCase()) !== -1) surahs.push(i);
    }
    if (surahs.length) {
      html += '<h2 class="small-head">' + esc(msg('search.surahsHead')) + '</h2><ul class="refs">' +
        surahs.slice(0, 12).map(function (n) {
          var sr = SURA[n];
          return '<li><a href="reader.html#s' + n + '">' + n + '. ' + esc(surahName(sr, lg)) +
            ' <span class="quran" lang="ar">' + esc(sr[4]) + '</span></a></li>';
        }).join('') + '</ul>';
    }

    // Verses
    var hits = [], total = 0;
    for (var r = 0; r < rows.length && nq; r++) {
      var row = rows[r];
      if (row.arN.indexOf(nq) !== -1 || (row.trN && row.trN.indexOf(nq) !== -1)) {
        total++;
        if (hits.length < LIMIT) hits.push(row);
      }
    }
    if (hits.length) {
      html += '<h2 class="small-head">' + esc(msg('search.versesHead')) + '</h2><ol class="search-hits">' +
        hits.map(function (h) {
          return '<li><a href="reader.html#s' + h.s + '-' + h.a + '">' +
            '<span class="ref">' + h.s + ':' + h.a + '</span>' +
            '<span class="quran hit-ar" lang="ar">' + esc(snippet(h.ar, 160)) + '</span>' +
            (h.tr ? '<span class="hit-tr" lang="' + esc(lg) + '">' + esc(snippet(h.tr, 200)) + '</span>' : '') +
            '</a></li>';
        }).join('') + '</ol>';
    }

    out.innerHTML = html;
    if (!html) {
      setStatus(msg('search.none', { q: q }));
    } else if (total > hits.length) {
      setStatus(msg('search.countOf', { n: hits.length, total: total }));
    } else {
      setStatus(msg('search.count', { n: total }));
    }
  }

  // ---- wiring -----------------------------------------------------------------
  form.addEventListener('submit', function (e) {
    e.preventDefault();
    search(input.value);
  });

  if (header) {
    header.addEventListener('submit', function (e) {
      e.preventDefault();
      var hi = header.querySelector('input');
      var q = hi ? hi.value : '';
      window.location.hash = '#search';
      input.value = q.trim();
      search(q);
      input.focus({ preventScroll: true });
    });
  }

  if (chips) {
    chips.addEventListener('click', function (e) {
      var b = e.target.closest('button');
      if (!b) return;
      input.value = b.textContent;
      search(b.textContent);
      input.focus({ preventScroll: true });
    });
  }

  document.addEventListener('uqns:lang', function () {
    if (lastQuery) search(lastQuery); else if (out.innerHTML === '') showHint();
  });

  window.UQNS_SEARCH = { run: search };
})();

```

---

## assets/js/share-install.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `share-install.js`
- Extension: `.js`
- Size: `12.78 KB`
- SHA256: `6190196341e9833440374f342ca9a7688d4b05faf506f39a28fc2cf7446c6dad`

### Full Content

```javascript
/* UQNS: install as an Android app, share, and service-worker registration.
   The install and share UI lives on install.html (Menu → Install & share).
   This file is loaded on the home page too, because it registers the service worker.
   Labels use data-sh="key" (text) and data-sh-attr="attr:key" (attributes);
   the language follows the header toggle (uqns:lang). Every UI hook is optional. */
(function () {
  'use strict';

  var SITE_URL = 'https://mj-ahmad.github.io/';

  var STRINGS = {
    en: {
      'install.title': 'Get UQNS on your phone',
      'install.lead': 'Install UQNS as an app on Android. It opens full-screen from your home screen.',
      'install.button': 'Install Android app',
      'install.done': 'UQNS is installed on this device.',
      'perk.full': 'Opens full-screen',
      'perk.home': 'Icon on your home screen',
      'perk.offline': 'Home page opens offline',
      'perk.free': 'Free',
      'steps.title': 'How to install',
      'steps.a1': 'Open this page in Chrome.',
      'steps.a2': 'Tap the ⋮ menu at the top right.',
      'steps.a3': 'Choose “Install app” (or “Add to Home screen”).',
      'steps.a4': 'Open UQNS from the icon on your home screen.',
      'steps.i1': 'Open this page in Safari.',
      'steps.i2': 'Tap the Share button at the bottom of the screen.',
      'steps.i3': 'Choose “Add to Home Screen”.',
      'steps.i4': 'Tap “Add”, then open UQNS from your home screen.',
      'share.title': 'Share UQNS',
      'share.lead': 'Know someone who would benefit from the Qur\'an? Send them this page.',
      'share.text': 'UQNS — A Digital Entrance into the Qur\'an',
      'share.native': 'Share…',
      'share.copy': 'Copy link',
      'share.copied': 'Link copied',
      'share.failed': 'Could not copy. Copy the address from the address bar instead.',
      'share.whatsapp': 'WhatsApp',
      'share.telegram': 'Telegram',
      'share.facebook': 'Facebook',
      'share.x': 'X',
      'share.email': 'Email',
      'qr.title': 'Someone next to you?',
      'qr.text': 'Let them scan this code with their phone camera to open UQNS.',
      'qr.alt': 'QR code that opens UQNS',
      'back.home': 'Back to home'
    },
    bn: {
      'install.title': 'আপনার ফোনে UQNS নিন',
      'install.lead': 'Android-এ UQNS একটি অ্যাপ হিসেবে ইনস্টল করুন। হোম স্ক্রিন থেকে ফুল-স্ক্রিনে খুলবে।',
      'install.button': 'Android অ্যাপ ইনস্টল করুন',
      'install.done': 'UQNS এই ডিভাইসে ইনস্টল করা আছে।',
      'perk.full': 'ফুল-স্ক্রিনে খোলে',
      'perk.home': 'হোম স্ক্রিনে আইকন',
      'perk.offline': 'হোম পেজ অফলাইনেও খোলে',
      'perk.free': 'সম্পূর্ণ বিনামূল্যে',
      'steps.title': 'কীভাবে ইনস্টল করবেন',
      'steps.a1': 'এই পেজটি Chrome-এ খুলুন।',
      'steps.a2': 'উপরের ডানদিকের ⋮ মেনুতে চাপ দিন।',
      'steps.a3': '“Install app” (অথবা “Add to Home screen”) বাছাই করুন।',
      'steps.a4': 'হোম স্ক্রিনের UQNS আইকন থেকে অ্যাপটি খুলুন।',
      'steps.i1': 'এই পেজটি Safari-তে খুলুন।',
      'steps.i2': 'স্ক্রিনের নিচের Share বোতামে চাপ দিন।',
      'steps.i3': '“Add to Home Screen” বাছাই করুন।',
      'steps.i4': '“Add” চাপুন, তারপর হোম স্ক্রিন থেকে UQNS খুলুন।',
      'share.title': 'UQNS শেয়ার করুন',
      'share.lead': 'কুরআন নিয়ে কারো উপকার হবে ভাবছেন? এই পেজটি পাঠিয়ে দিন।',
      'share.text': 'UQNS — কুরআনের একটি ডিজিটাল প্রবেশদ্বার',
      'share.native': 'শেয়ার করুন…',
      'share.copy': 'লিংক কপি করুন',
      'share.copied': 'লিংক কপি হয়েছে',
      'share.failed': 'কপি করা যায়নি। ঠিকানা বার থেকে লিংকটি কপি করুন।',
      'share.whatsapp': 'WhatsApp',
      'share.telegram': 'Telegram',
      'share.facebook': 'Facebook',
      'share.x': 'X',
      'share.email': 'ইমেইল',
      'qr.title': 'পাশে কেউ আছেন?',
      'qr.text': 'ফোনের ক্যামেরা দিয়ে এই কোড স্ক্যান করলেই UQNS খুলে যাবে।',
      'qr.alt': 'UQNS খোলার QR কোড',
      'back.home': 'হোমে ফিরুন'
    },
    ar: {
      'install.title': 'احصل على UQNS على هاتفك',
      'install.lead': 'ثبّت UQNS كتطبيق على أندرويد. يفتح بملء الشاشة من الشاشة الرئيسية.',
      'install.button': 'تثبيت تطبيق أندرويد',
      'install.done': 'UQNS مثبّت على هذا الجهاز.',
      'perk.full': 'يفتح بملء الشاشة',
      'perk.home': 'أيقونة على الشاشة الرئيسية',
      'perk.offline': 'الصفحة الرئيسية تعمل دون إنترنت',
      'perk.free': 'مجاني',
      'steps.title': 'طريقة التثبيت',
      'steps.a1': 'افتح هذه الصفحة في Chrome.',
      'steps.a2': 'اضغط على قائمة ⋮ أعلى الشاشة.',
      'steps.a3': 'اختر «تثبيت التطبيق» (أو «إضافة إلى الشاشة الرئيسية»).',
      'steps.a4': 'افتح UQNS من أيقونته على الشاشة الرئيسية.',
      'steps.i1': 'افتح هذه الصفحة في Safari.',
      'steps.i2': 'اضغط زر المشاركة أسفل الشاشة.',
      'steps.i3': 'اختر «إضافة إلى الشاشة الرئيسية».',
      'steps.i4': 'اضغط «إضافة»، ثم افتح UQNS من الشاشة الرئيسية.',
      'share.title': 'شارك UQNS',
      'share.lead': 'هل تعرف من ينتفع بالقرآن؟ أرسل له هذه الصفحة.',
      'share.text': 'UQNS — مدخل رقمي إلى القرآن الكريم',
      'share.native': 'مشاركة…',
      'share.copy': 'نسخ الرابط',
      'share.copied': 'تم نسخ الرابط',
      'share.failed': 'تعذّر النسخ. انسخ العنوان من شريط المتصفح.',
      'share.whatsapp': 'واتساب',
      'share.telegram': 'تيليجرام',
      'share.facebook': 'فيسبوك',
      'share.x': 'X',
      'share.email': 'بريد إلكتروني',
      'qr.title': 'هل بجانبك أحد؟',
      'qr.text': 'دعه يمسح هذا الرمز بكاميرا هاتفه ليفتح UQNS.',
      'qr.alt': 'رمز QR لفتح UQNS',
      'back.home': 'العودة إلى الرئيسية'
    }
  };

  var lang = (document.documentElement.lang || 'en').slice(0, 2);
  function t(key) {
    var d = STRINGS[lang] || STRINGS.en;
    return d[key] !== undefined ? d[key] : STRINGS.en[key] || '';
  }
  function $(id) { return document.getElementById(id); }

  function shareData() {
    return { title: "UQNS · Universal Qur'an Navigation System", text: t('share.text'), url: SITE_URL };
  }

  /* ---------- Labels ---------- */
  function applyStrings() {
    document.querySelectorAll('[data-sh]').forEach(function (el) {
      el.textContent = t(el.getAttribute('data-sh'));
    });
    document.querySelectorAll('[data-sh-attr]').forEach(function (el) {
      el.getAttribute('data-sh-attr').split(';').forEach(function (pair) {
        var p = pair.split(':');
        if (p.length === 2) el.setAttribute(p[0].trim(), t(p[1].trim()));
      });
    });
    var copy = $('shareCopy');
    if (copy) { copy.setAttribute('aria-label', t('share.copy')); copy.setAttribute('title', t('share.copy')); }
    var qr = $('qrImg');
    if (qr) qr.setAttribute('alt', t('qr.alt'));
    setShareLinks();
    render();
  }

  /* ---------- Install as an app ---------- */
  var deferredPrompt = null;
  var installedNow = false;
  var standalone = (window.matchMedia && window.matchMedia('(display-mode: standalone)').matches) ||
                   window.navigator.standalone === true;
  var isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent || '');

  function render() {
    var installed = standalone || installedNow;
    var btn = $('installBtn'), done = $('installDone'), steps = $('installSteps');
    if (btn) btn.hidden = installed || !deferredPrompt;
    if (done) done.hidden = !installed;
    if (steps) steps.hidden = installed;
    var cta = $('ipCta');
    if (cta) cta.hidden = !!(btn && btn.hidden && done && done.hidden);
  }

  window.addEventListener('beforeinstallprompt', function (e) {
    // Hold the browser's prompt only where we have our own install button.
    if (!$('installBtn')) return;
    e.preventDefault();
    deferredPrompt = e;
    render();
  });
  window.addEventListener('appinstalled', function () {
    installedNow = true;
    deferredPrompt = null;
    render();
  });

  var installBtn = $('installBtn');
  if (installBtn) {
    installBtn.addEventListener('click', function () {
      if (!deferredPrompt) return;
      deferredPrompt.prompt();
      deferredPrompt.userChoice.finally(function () {
        deferredPrompt = null;
        render();
      });
    });
  }

  /* Manual steps: Android or iPhone (starts on the visitor's own device) */
  var osButtons = document.querySelectorAll('.ip-seg [data-os]');
  function showOS(os) {
    osButtons.forEach(function (b) { b.setAttribute('aria-pressed', String(b.getAttribute('data-os') === os)); });
    var a = $('stepsAndroid'), i = $('stepsIos');
    if (a) a.hidden = os !== 'android';
    if (i) i.hidden = os !== 'ios';
  }
  osButtons.forEach(function (b) {
    b.addEventListener('click', function () { showOS(b.getAttribute('data-os')); });
  });
  if (osButtons.length) showOS(isIOS ? 'ios' : 'android');

  /* ---------- Share ---------- */
  function setShareLinks() {
    var d = shareData();
    var msg = encodeURIComponent(d.text + ' ' + d.url);
    var u = encodeURIComponent(d.url);
    var text = encodeURIComponent(d.text);
    var links = {
      whatsapp: 'https://wa.me/?text=' + msg,
      telegram: 'https://t.me/share/url?url=' + u + '&text=' + text,
      facebook: 'https://www.facebook.com/sharer/sharer.php?u=' + u,
      x: 'https://x.com/intent/post?text=' + text + '&url=' + u,
      email: 'mailto:?subject=' + encodeURIComponent(d.title) + '&body=' + msg
    };
    Object.keys(links).forEach(function (k) {
      var a = document.querySelector('[data-share-link="' + k + '"]');
      if (a) a.setAttribute('href', links[k]);
    });
  }

  var status = $('shareStatus'), statusTimer = null;
  function say(msg) {
    if (!status) return;
    status.textContent = msg;
    clearTimeout(statusTimer);
    statusTimer = setTimeout(function () { status.textContent = ''; }, 3000);
  }

  function copyText(text) {
    if (navigator.clipboard && window.isSecureContext) return navigator.clipboard.writeText(text);
    return new Promise(function (resolve, reject) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      var ok = false;
      try { ok = document.execCommand('copy'); } catch (err) { ok = false; }
      document.body.removeChild(ta);
      return ok ? resolve() : reject(new Error('copy failed'));
    });
  }

  var nativeBtn = $('shareNative');
  if (nativeBtn && navigator.share) {
    nativeBtn.hidden = false;
    nativeBtn.addEventListener('click', function () {
      navigator.share(shareData()).catch(function () { /* cancelled */ });
    });
  }

  var copyBtn = $('shareCopy');
  if (copyBtn) {
    copyBtn.addEventListener('click', function () {
      copyText(SITE_URL)
        .then(function () { say(t('share.copied')); })
        .catch(function () { say(t('share.failed')); });
    });
  }

  /* ---------- Language follows the header toggle ---------- */
  document.addEventListener('uqns:lang', function (e) {
    lang = (e.detail && e.detail.lang) || 'en';
    applyStrings();
  });
  applyStrings();

  /* ---------- Offline shell ---------- */
  if ('serviceWorker' in navigator && /^https?:$/.test(window.location.protocol)) {
    window.addEventListener('load', function () {
      navigator.serviceWorker.register('sw.js').catch(function () { /* optional enhancement */ });
    });
  }
})();

```

---

## assets/js/share-install1.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `share-install1.js`
- Extension: `.js`
- Size: `8.59 KB`
- SHA256: `6ba11cb269772c5124569c95bfc84995c1c98f7ac28a3ba9f75693340b1673d9`

### Full Content

```javascript
/* UQNS: share, install as an Android app, and service-worker registration.
   Separate from app.js so the splash and home page logic stay as they are.
   Labels use data-sh="key"; the language follows the header toggle (uqns:lang). */
(function () {
  'use strict';

  var SITE_URL = 'https://mj-ahmad.github.io/';
  var SHARE = {
    title: "UQNS · Universal Qur'an Navigation System",
    text: "UQNS — A Digital Entrance into the Qur'an",
    url: SITE_URL
  };

  var STRINGS = {
    en: {
      'install.title': 'Get UQNS on your phone',
      'install.lead': 'Install UQNS as an app on Android. It opens full-screen from your home screen.',
      'install.button': 'Install Android app',
      'install.done': 'UQNS is installed on this device.',
      'install.ios': 'On iPhone or iPad: tap the Share button in Safari, then "Add to Home Screen".',
      'install.other': 'On Android: open this page in Chrome, then choose "Install app" from the menu.',
      'share.title': 'Share UQNS',
      'share.lead': 'Know someone who would benefit from the Qur\'an? Share this page.',
      'share.native': 'Share…',
      'share.copy': 'Copy link',
      'share.copied': 'Link copied',
      'share.failed': 'Could not copy. Copy the address from the address bar instead.',
      'share.whatsapp': 'WhatsApp',
      'share.telegram': 'Telegram',
      'share.facebook': 'Facebook',
      'share.x': 'X',
      'share.email': 'Email'
    },
    bn: {
      'install.title': 'আপনার ফোনে UQNS নিন',
      'install.lead': 'Android-এ UQNS একটি অ্যাপ হিসেবে ইনস্টল করুন। হোম স্ক্রিন থেকে ফুল-স্ক্রিনে খুলবে।',
      'install.button': 'Android অ্যাপ ইনস্টল করুন',
      'install.done': 'UQNS এই ডিভাইসে ইনস্টল করা আছে।',
      'install.ios': 'iPhone বা iPad-এ: Safari-র Share বোতাম চাপুন, তারপর “Add to Home Screen” বাছাই করুন।',
      'install.other': 'Android-এ: এই পেজটি Chrome-এ খুলুন, তারপর মেনু থেকে “Install app” বাছাই করুন।',
      'share.title': 'UQNS শেয়ার করুন',
      'share.lead': 'কুরআন নিয়ে কারো উপকার হবে ভাবছেন? এই পেজটি শেয়ার করুন।',
      'share.native': 'শেয়ার করুন…',
      'share.copy': 'লিংক কপি করুন',
      'share.copied': 'লিংক কপি হয়েছে',
      'share.failed': 'কপি করা যায়নি। ঠিকানা বার থেকে লিংকটি কপি করুন।',
      'share.whatsapp': 'WhatsApp',
      'share.telegram': 'Telegram',
      'share.facebook': 'Facebook',
      'share.x': 'X',
      'share.email': 'ইমেইল'
    },
    ar: {
      'install.title': 'احصل على UQNS على هاتفك',
      'install.lead': 'ثبّت UQNS كتطبيق على أندرويد. يفتح بملء الشاشة من الشاشة الرئيسية.',
      'install.button': 'تثبيت تطبيق أندرويد',
      'install.done': 'UQNS مثبّت على هذا الجهاز.',
      'install.ios': 'على iPhone أو iPad: اضغط زر المشاركة في Safari ثم «إضافة إلى الشاشة الرئيسية».',
      'install.other': 'على أندرويد: افتح هذه الصفحة في Chrome ثم اختر «تثبيت التطبيق» من القائمة.',
      'share.title': 'شارك UQNS',
      'share.lead': 'هل تعرف من ينتفع بالقرآن؟ شارك هذه الصفحة.',
      'share.native': 'مشاركة…',
      'share.copy': 'نسخ الرابط',
      'share.copied': 'تم نسخ الرابط',
      'share.failed': 'تعذّر النسخ. انسخ العنوان من شريط المتصفح.',
      'share.whatsapp': 'واتساب',
      'share.telegram': 'تيليجرام',
      'share.facebook': 'فيسبوك',
      'share.x': 'X',
      'share.email': 'بريد إلكتروني'
    }
  };

  var lang = (document.documentElement.lang || 'en').slice(0, 2);
  function t(key) {
    var d = STRINGS[lang] || STRINGS.en;
    return d[key] !== undefined ? d[key] : STRINGS.en[key] || '';
  }
  function $(id) { return document.getElementById(id); }

  /* ---------- Labels ---------- */
  function applyStrings() {
    document.querySelectorAll('[data-sh]').forEach(function (el) {
      el.textContent = t(el.getAttribute('data-sh'));
    });
    render();
  }

  /* ---------- Install as an app ---------- */
  var deferredPrompt = null;
  var installedNow = false;
  var standalone = (window.matchMedia && window.matchMedia('(display-mode: standalone)').matches) ||
                   window.navigator.standalone === true;
  var ua = navigator.userAgent || '';
  var isIOS = /iPad|iPhone|iPod/.test(ua);

  function render() {
    var installed = standalone || installedNow;
    var btn = $('installBtn'), done = $('installDone'), hint = $('installHint');
    if (!btn || !done || !hint) return;
    btn.hidden = installed || !deferredPrompt;
    done.hidden = !installed;
    hint.hidden = installed || !!deferredPrompt;
    hint.textContent = isIOS ? t('install.ios') : t('install.other');
  }

  window.addEventListener('beforeinstallprompt', function (e) {
    e.preventDefault();          // show our own button instead of the browser banner
    deferredPrompt = e;
    render();
  });
  window.addEventListener('appinstalled', function () {
    installedNow = true;
    deferredPrompt = null;
    render();
  });

  var installBtn = $('installBtn');
  if (installBtn) {
    installBtn.addEventListener('click', function () {
      if (!deferredPrompt) return;
      deferredPrompt.prompt();
      deferredPrompt.userChoice.finally(function () {
        deferredPrompt = null;
        render();
      });
    });
  }

  /* ---------- Share ---------- */
  function setShareLinks() {
    var msg = encodeURIComponent(SHARE.text + ' ' + SHARE.url);
    var u = encodeURIComponent(SHARE.url);
    var text = encodeURIComponent(SHARE.text);
    var links = {
      whatsapp: 'https://wa.me/?text=' + msg,
      telegram: 'https://t.me/share/url?url=' + u + '&text=' + text,
      facebook: 'https://www.facebook.com/sharer/sharer.php?u=' + u,
      x: 'https://x.com/intent/post?text=' + text + '&url=' + u,
      email: 'mailto:?subject=' + encodeURIComponent(SHARE.title) + '&body=' + msg
    };
    Object.keys(links).forEach(function (k) {
      var a = document.querySelector('[data-share-link="' + k + '"]');
      if (a) a.setAttribute('href', links[k]);
    });
  }

  var status = $('shareStatus'), statusTimer = null;
  function say(msg) {
    if (!status) return;
    status.textContent = msg;
    clearTimeout(statusTimer);
    statusTimer = setTimeout(function () { status.textContent = ''; }, 3000);
  }

  function copyText(text) {
    if (navigator.clipboard && window.isSecureContext) return navigator.clipboard.writeText(text);
    return new Promise(function (resolve, reject) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      var ok = false;
      try { ok = document.execCommand('copy'); } catch (err) { ok = false; }
      document.body.removeChild(ta);
      return ok ? resolve() : reject(new Error('copy failed'));
    });
  }

  var nativeBtn = $('shareNative');
  if (nativeBtn && navigator.share) {
    nativeBtn.hidden = false;
    nativeBtn.addEventListener('click', function () {
      navigator.share({ title: SHARE.title, text: SHARE.text, url: SHARE.url }).catch(function () { /* cancelled */ });
    });
  }

  var copyBtn = $('shareCopy');
  if (copyBtn) {
    copyBtn.addEventListener('click', function () {
      copyText(SHARE.url)
        .then(function () { say(t('share.copied')); })
        .catch(function () { say(t('share.failed')); });
    });
  }

  setShareLinks();

  /* ---------- Language follows the header toggle ---------- */
  document.addEventListener('uqns:lang', function (e) {
    lang = (e.detail && e.detail.lang) || 'en';
    applyStrings();
  });
  applyStrings();

  /* ---------- Offline shell ---------- */
  if ('serviceWorker' in navigator && /^https?:$/.test(window.location.protocol)) {
    window.addEventListener('load', function () {
      navigator.serviceWorker.register('sw.js').catch(function () { /* optional enhancement */ });
    });
  }
})();

```

---

## assets/logo/logo-color.png

**Purpose:** Image asset

### Metadata

- Filename: `logo-color.png`
- Extension: `.png`
- Size: `117.72 KB`
- SHA256: `9fe9f83c4d435033cd161cefe106045dacf9680b0e21087b19401a283833cc58`

---

## assets/logo/logo-white.png

**Purpose:** Image asset

### Metadata

- Filename: `logo-white.png`
- Extension: `.png`
- Size: `72.71 KB`
- SHA256: `7b56f1adbcda60223be22c10c28c8b877cc74639b3cad0f6da80a8fa5fe6cda1`

---

## assets/logo/wordmark-color.png

**Purpose:** Image asset

### Metadata

- Filename: `wordmark-color.png`
- Extension: `.png`
- Size: `39.49 KB`
- SHA256: `1dff62039da5c8f05da5b10d8c686167194f0e8e7c4cb9880300b97e0a1a2403`

---

## assets/share/og-image.png

**Purpose:** Image asset

### Metadata

- Filename: `og-image.png`
- Extension: `.png`
- Size: `71.39 KB`
- SHA256: `d10c6c07ac0ada7c5918b4e02f629a51457c7605ee6b395b6780870f03f84445`

---

## assets/share/qr.svg

**Purpose:** Vector asset

### Metadata

- Filename: `qr.svg`
- Extension: `.svg`
- Size: `1.52 KB`
- SHA256: `60ef3d1971dc87f0e57e29d0bd03ce28f5d5154e883e11d02fb38c380c9ae0d5`

---

## favicon.ico

**Purpose:** Favicon

### Metadata

- Filename: `favicon.ico`
- Extension: `.ico`
- Size: `6.70 KB`
- SHA256: `dbc214dd46b8a1831f0e84f7c6304eaed13624098b78e63bac776e80f9e06886`

---

## index.html

**Purpose:** HTML page

### Metadata

- Filename: `index.html`
- Extension: `.html`
- Size: `19.89 KB`
- SHA256: `b67c00f07253ec74f35c6000de0703d99563bacde80b9d9266fc315ff4affad0`

### Full Content

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>UQNS · Universal Qur'an Navigation System</title>
  <meta name="description" content="UQNS: a digital entrance into the Qur'an. Read the Mushaf, navigate by surah, juz and page, search the Arabic text, and study translations and tafsir in English, Bangla and Arabic.">
  <meta name="keywords" content="Qur'an, Quran reader, Mushaf, Tafsir, Bangla Quran, search Quran, UQNS">
  <meta name="author" content="MJ Ahmad">
  <meta name="robots" content="index, follow">
  <meta name="theme-color" content="#000000">
  <meta name="color-scheme" content="dark light">
  <link rel="canonical" href="https://mj-ahmad.github.io/">
  <link rel="alternate" hreflang="x-default" href="https://mj-ahmad.github.io/">

  <!-- Icons, install and Apple -->
  <link rel="icon" href="assets/icons/favicon-32.png" sizes="32x32" type="image/png">
  <link rel="icon" href="assets/icons/icon-192.png" sizes="192x192" type="image/png">
  <link rel="apple-touch-icon" href="assets/icons/apple-touch-icon.png">
  <link rel="manifest" href="manifest.webmanifest">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-title" content="UQNS">
  <meta name="apple-mobile-web-app-status-bar-style" content="black">

  <!-- Share previews: WhatsApp, Telegram, Facebook, X, LinkedIn, iMessage -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="UQNS">
  <meta property="og:title" content="UQNS · Universal Qur'an Navigation System">
  <meta property="og:description" content="A digital entrance into the Qur'an: read, navigate, search and study.">
  <meta property="og:url" content="https://mj-ahmad.github.io/">
  <meta property="og:image" content="https://mj-ahmad.github.io/assets/share/og-image.png">
  <meta property="og:image:secure_url" content="https://mj-ahmad.github.io/assets/share/og-image.png">
  <meta property="og:image:type" content="image/png">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:image:alt" content="UQNS logo with the tagline: A Digital Entrance into the Qur'an">
  <meta property="og:locale" content="en_US">
  <meta property="og:locale:alternate" content="bn_BD">
  <meta property="og:locale:alternate" content="ar_AR">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="UQNS · Universal Qur'an Navigation System">
  <meta name="twitter:description" content="A digital entrance into the Qur'an.">
  <meta name="twitter:image" content="https://mj-ahmad.github.io/assets/share/og-image.png">
  <meta name="twitter:image:alt" content="UQNS logo with the tagline: A Digital Entrance into the Qur'an">

  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@graph": [
      {
        "@type": "WebSite",
        "@id": "https://mj-ahmad.github.io/#website",
        "url": "https://mj-ahmad.github.io/",
        "name": "UQNS",
        "alternateName": "Universal Qur'an Navigation System",
        "description": "A digital entrance into the Qur'an: read, navigate, search and study in Arabic, English and Bangla.",
        "inLanguage": ["en", "bn", "ar"]
      },
      {
        "@type": "MobileApplication",
        "@id": "https://mj-ahmad.github.io/#app",
        "name": "UQNS",
        "url": "https://mj-ahmad.github.io/",
        "operatingSystem": "Android",
        "applicationCategory": "EducationApplication",
        "image": "https://mj-ahmad.github.io/assets/icons/icon-512.png",
        "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" }
      }
    ]
  }
  </script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Sans+Bengali:wght@400;500;600;700&family=Amiri:wght@400;700&display=swap" rel="stylesheet">
  <script>
    (function () {
      var t = null;
      try { t = localStorage.getItem('uqns.theme'); } catch (e) {}
      if (t !== 'light' && t !== 'dark') {
        t = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
      }
      document.documentElement.setAttribute('data-theme', t);
    })();
  </script>
  <script>
    /* The old #get-app section now lives on its own page. */
    if (location.hash === '#get-app') location.replace('install.html');
  </script>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>

  <!-- Splash -->
  <div class="splash" id="splash" aria-hidden="true">
    <img class="splash-logo" src="assets/logo/logo-color.png" alt="">
    <h1 class="splash-name" data-i18n="splash.name"></h1>
    <p class="splash-tagline" data-i18n="splash.tagline"></p>
    <p class="splash-ayah" data-i18n="splash.ayah"></p>
    <button class="splash-skip" id="splashSkip" type="button" data-i18n="splash.skip"></button>
  </div>

  <!-- Header -->
  <header class="site-header">
    <div class="header-inner">
      <a class="brand" href="#top" aria-label="UQNS">
        <img src="assets/logo/logo-color.png" alt="UQNS logo" width="40" height="40">
        <span class="brand-name">UQNS</span>
      </a>
      <nav class="primary-nav" aria-label="Primary">
        <a href="quran-reader/" data-i18n="nav.read"></a>
        <a href="mushaf.html" data-i18n="nav.mushaf"></a>
        <a href="#navigate" data-i18n="nav.navigate"></a>
        <a href="#discover" data-i18n="nav.discover"></a>
        <a href="#research" data-i18n="nav.research"></a>
        <a href="#tafseer" data-i18n="nav.tafseer"></a>
        <a href="#resources" data-i18n="nav.resources"></a>
        <a href="#community" data-i18n="nav.community"></a>
        <a href="#about" data-i18n="nav.about"></a>
      </nav>
      <form class="header-search" id="headerSearch" role="search">
        <input type="search" data-i18n-attr="placeholder:search.placeholder" aria-label="Search">
      </form>
      <button type="button" class="theme-toggle" id="themeToggle" data-i18n-attr="aria-label:theme.label">
        <svg class="icon-sun" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/></svg>
        <svg class="icon-moon" viewBox="0 0 24 24" aria-hidden="true"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
      </button>
      <div class="lang-toggle" role="group" data-i18n-attr="aria-label:lang.label">
        <button type="button" data-lang="en">EN</button>
        <button type="button" data-lang="bn">BN</button>
        <button type="button" data-lang="ar">AR</button>
      </div>
    </div>
  </header>

  <main id="top">

    <!-- 1. A Message To Humanity -->
    <section class="s s-message" id="read">
      <div class="container center">
        <p class="eyebrow" data-i18n="s1.eyebrow"></p>
        <h2 class="display" data-i18n="s1.headline"></h2>
        <p class="arabic-display" lang="ar" data-i18n="s1.arabic"></p>
        <p class="call" data-i18n="s1.call"></p>
        <p class="lead" data-i18n="s1.text"></p>
        <div class="quote-pair">
          <figure class="quote">
            <figcaption data-i18n="s1.ayahLabel"></figcaption>
            <blockquote data-i18n="s1.ayah" data-ref="2:185" data-kind="verse"></blockquote>
          </figure>
          <figure class="quote">
            <figcaption data-i18n="s1.hadithLabel"></figcaption>
            <blockquote data-i18n="s1.hadith"></blockquote>
          </figure>
        </div>
        <div class="actions">
          <a class="btn btn-primary" href="quran-reader/" data-i18n="s1.cta1"></a>
          <a class="btn" href="#discover" data-i18n="s1.cta2"></a>
          <a class="btn" href="#research" data-i18n="s1.cta3"></a>
        </div>
      </div>
    </section>

    <!-- 2. Why the Qur'an matters -->
    <section class="s" id="navigate">
      <div class="container">
        <p class="eyebrow" data-i18n="s2.eyebrow"></p>
        <h2 class="headline" data-i18n="s2.headline"></h2>
        <div class="split">
          <figure class="quote">
            <figcaption data-i18n="s2.ayahLabel"></figcaption>
            <blockquote class="arabic" lang="ar" data-i18n="s2.ayah" data-ref="96:1" data-kind="ar"></blockquote>
            <p class="translation" data-i18n="s2.ayahTr" data-ref="96:1" data-kind="tr"></p>
          </figure>
          <figure class="quote">
            <figcaption data-i18n="s2.hadithLabel"></figcaption>
            <blockquote data-i18n="s2.hadith"></blockquote>
          </figure>
        </div>
        <div class="cards cards-3">
          <article class="card"><h3 data-i18n="s2.c1t"></h3><p data-i18n="s2.c1d"></p></article>
          <article class="card"><h3 data-i18n="s2.c2t"></h3><p data-i18n="s2.c2d"></p></article>
          <article class="card"><h3 data-i18n="s2.c3t"></h3><p data-i18n="s2.c3d"></p></article>
          <article class="card"><h3 data-i18n="s2.c4t"></h3><p data-i18n="s2.c4d"></p></article>
          <article class="card"><h3 data-i18n="s2.c5t"></h3><p data-i18n="s2.c5d"></p></article>
          <article class="card"><h3 data-i18n="s2.c6t"></h3><p data-i18n="s2.c6d"></p></article>
        </div>
      </div>
    </section>

    <!-- 3. Living knowledge network -->
    <section class="s s-network">
      <div class="container split split-wide">
        <div>
          <p class="eyebrow" data-i18n="s3.eyebrow"></p>
          <h2 class="headline" data-i18n="s3.headline"></h2>
          <p class="lead" data-i18n="s3.text"></p>
          <ul class="features">
            <li data-i18n="s3.f1"></li><li data-i18n="s3.f2"></li><li data-i18n="s3.f3"></li>
            <li data-i18n="s3.f4"></li><li data-i18n="s3.f5"></li>
          </ul>
        </div>
        <svg class="graph" viewBox="0 0 400 300" role="img" aria-label="Knowledge graph">
          <g class="edges">
            <line x1="200" y1="150" x2="90" y2="70"/><line x1="200" y1="150" x2="320" y2="60"/>
            <line x1="200" y1="150" x2="330" y2="200"/><line x1="200" y1="150" x2="110" y2="230"/>
            <line x1="90" y1="70" x2="40" y2="160"/><line x1="320" y1="60" x2="365" y2="130"/>
            <line x1="330" y1="200" x2="250" y2="270"/><line x1="110" y1="230" x2="60" y2="270"/>
          </g>
          <g class="nodes">
            <circle cx="200" cy="150" r="14"/><circle cx="90" cy="70" r="8"/><circle cx="320" cy="60" r="8"/>
            <circle cx="330" cy="200" r="8"/><circle cx="110" cy="230" r="8"/><circle cx="40" cy="160" r="6"/>
            <circle cx="365" cy="130" r="6"/><circle cx="250" cy="270" r="6"/><circle cx="60" cy="270" r="6"/>
          </g>
        </svg>
      </div>
    </section>

    <!-- 4. Invitation to learn -->
    <section class="s" id="discover">
      <div class="container narrow center">
        <p class="eyebrow" data-i18n="s4.eyebrow"></p>
        <h2 class="headline" data-i18n="s4.headline"></h2>
        <figure class="quote">
          <figcaption data-i18n="s4.ayahLabel"></figcaption>
          <blockquote class="arabic" lang="ar" data-i18n="s4.ayah" data-ref="39:9" data-kind="ar"></blockquote>
          <p class="translation" data-i18n="s4.ayahTr" data-ref="39:9" data-kind="tr"></p>
        </figure>
        <figure class="quote">
          <figcaption data-i18n="s4.hadithLabel"></figcaption>
          <blockquote data-i18n="s4.hadith"></blockquote>
        </figure>
        <div class="actions">
          <a class="btn btn-primary" href="#research" data-i18n="s4.cta1"></a>
          <a class="btn" href="#discover" data-i18n="s4.cta2"></a>
          <a class="btn" href="#tafseer" data-i18n="s4.cta3"></a>
        </div>
      </div>
    </section>

    <!-- 5. Discover evidence -->
    <section class="s">
      <div class="container">
        <p class="eyebrow" data-i18n="s5.eyebrow"></p>
        <h2 class="headline" data-i18n="s5.headline"></h2>
        <p class="lead" data-i18n="s5.sub"></p>
        <div class="split">
          <figure class="quote">
            <figcaption data-i18n="s5.ayahLabel"></figcaption>
            <blockquote class="arabic" lang="ar" data-i18n="s5.ayah" data-ref="10:101" data-kind="ar"></blockquote>
            <p class="translation" data-i18n="s5.ayahTr" data-ref="10:101" data-kind="tr"></p>
          </figure>
          <figure class="quote">
            <figcaption data-i18n="s5.hadithLabel"></figcaption>
            <blockquote data-i18n="s5.hadith"></blockquote>
          </figure>
        </div>
        <div class="chips">
          <span data-i18n="s5.c1"></span><span data-i18n="s5.c2"></span><span data-i18n="s5.c3"></span>
          <span data-i18n="s5.c4"></span><span data-i18n="s5.c5"></span><span data-i18n="s5.c6"></span>
        </div>
      </div>
    </section>

    <!-- 5b. Research / knowledge graph (target of #research links) -->
    <section class="s" id="research">
      <div class="container">
        <p class="eyebrow" data-i18n="s13.eyebrow"></p>
        <h2 class="headline" data-i18n="s13.headline"></h2>
        <p class="lead" data-i18n="s13.text"></p>
        <div class="cards cards-3">
          <article class="card"><h3 data-i18n="s13.c1t"></h3><p data-i18n="s13.c1d"></p></article>
          <article class="card"><h3 data-i18n="s13.c2t"></h3><p data-i18n="s13.c2d"></p></article>
          <article class="card"><h3 data-i18n="s13.c3t"></h3><p data-i18n="s13.c3d"></p></article>
        </div>
        <div class="actions">
          <a class="btn btn-primary" href="quran-reader/" data-i18n="s12.cta1"></a>
          <a class="btn" href="#search" data-i18n="s12.cta2"></a>
        </div>
      </div>
    </section>

    <!-- 6. Thoughtful skeptic -->
    <section class="s">
      <div class="container narrow center">
        <p class="eyebrow" data-i18n="s6.eyebrow"></p>
        <h2 class="headline" data-i18n="s6.headline"></h2>
        <figure class="quote">
          <figcaption data-i18n="s6.ayahLabel"></figcaption>
          <blockquote class="arabic" lang="ar" data-i18n="s6.ayah" data-ref="4:82" data-kind="ar"></blockquote>
          <p class="translation" data-i18n="s6.ayahTr" data-ref="4:82" data-kind="tr"></p>
        </figure>
        <p class="lead" data-i18n="s6.text"></p>
        <div class="actions">
          <a class="btn btn-primary" href="quran-reader/" data-i18n="s6.cta1"></a>
          <a class="btn" href="#discover" data-i18n="s6.cta2"></a>
          <a class="btn" href="#navigate" data-i18n="s6.cta3"></a>
        </div>
      </div>
    </section>

    <!-- 7. Open-minded non-believer -->
    <section class="s">
      <div class="container narrow center">
        <p class="eyebrow" data-i18n="s7.eyebrow"></p>
        <h2 class="headline" data-i18n="s7.headline"></h2>
        <figure class="quote">
          <figcaption data-i18n="s7.ayahLabel"></figcaption>
          <blockquote class="arabic" lang="ar" data-i18n="s7.ayah" data-ref="16:125" data-kind="ar"></blockquote>
          <p class="translation" data-i18n="s7.ayahTr" data-ref="16:125" data-kind="tr"></p>
        </figure>
        <figure class="quote">
          <figcaption data-i18n="s7.hadithLabel"></figcaption>
          <blockquote data-i18n="s7.hadith"></blockquote>
        </figure>
        <p class="lead" data-i18n="s7.text"></p>
      </div>
    </section>

    <!-- 8. Challenge -->
    <section class="s">
      <div class="container narrow center">
        <p class="eyebrow" data-i18n="s8.eyebrow"></p>
        <h2 class="headline" data-i18n="s8.headline"></h2>
        <figure class="quote">
          <figcaption data-i18n="s8.ayahLabel"></figcaption>
          <blockquote class="arabic" lang="ar" data-i18n="s8.ayah" data-ref="2:23" data-kind="ar"></blockquote>
          <p class="translation" data-i18n="s8.ayahTr" data-ref="2:23" data-kind="tr"></p>
        </figure>
        <p class="lead" data-i18n="s8.text"></p>
        <p class="verbs" data-i18n="s8.verbs"></p>
        <div class="actions">
          <a class="btn btn-primary" href="quran-reader/" data-i18n="s8.cta1"></a>
          <a class="btn" href="#search" data-i18n="s8.cta2"></a>
          <a class="btn" href="#research" data-i18n="s8.cta3"></a>
        </div>
      </div>
    </section>

    <!-- 9. Platform showcase -->
    <section class="s" id="tafseer">
      <div class="container">
        <p class="eyebrow" data-i18n="s9.eyebrow"></p>
        <div class="cards cards-3">
          <article class="card"><h3 data-i18n="s9.p1t"></h3><p data-i18n="s9.p1d"></p></article>
          <article class="card"><h3 data-i18n="s9.p2t"></h3><p data-i18n="s9.p2d"></p></article>
          <article class="card"><h3 data-i18n="s9.p3t"></h3><p data-i18n="s9.p3d"></p></article>
          <article class="card"><h3 data-i18n="s9.p4t"></h3><p data-i18n="s9.p4d"></p></article>
          <article class="card"><h3 data-i18n="s9.p5t"></h3><p data-i18n="s9.p5d"></p></article>
          <article class="card"><h3 data-i18n="s9.p6t"></h3><p data-i18n="s9.p6d"></p></article>
        </div>
      </div>
    </section>

    <!-- 10. Universal search -->
    <section class="s s-search" id="search">
      <div class="container narrow center">
        <p class="eyebrow" data-i18n="s10.eyebrow"></p>
        <form class="big-search" id="bigSearch" role="search">
          <input type="search" data-i18n-attr="placeholder:s10.placeholder" aria-label="Search the Qur'an">
          <button type="submit" class="btn btn-primary" data-i18n="search.button"></button>
        </form>
        <div class="chips" id="searchChips" data-i18n-list="s10.chips"></div>
        <p class="note search-status" id="searchStatus" role="status" aria-live="polite"></p>
        <div class="search-results" id="searchResults"></div>
      </div>
    </section>

    <!-- 11. Statistics -->
    <section class="s s-stats" id="resources">
      <div class="container">
        <p class="eyebrow center" data-i18n="s11.eyebrow"></p>
        <div class="stats">
          <div><strong>114</strong><span data-i18n="s11.surahs"></span></div>
          <div><strong>6236</strong><span data-i18n="s11.ayat"></span></div>
          <div><strong>30</strong><span data-i18n="s11.juz"></span></div>
          <div><strong>60</strong><span data-i18n="s11.hizb"></span></div>
          <div><strong>604</strong><span data-i18n="s11.pages"></span></div>
        </div>
        <p class="note" data-i18n="s11.topics"></p>
        <p class="note" data-i18n="s11.note"></p>
      </div>
    </section>

    <!-- 12. Final call to action -->
    <section class="s s-final" id="community" aria-label="Begin">
      <div class="container center">
        <img class="final-mark" src="assets/logo/logo-color.png" alt="" width="72" height="72">
        <h2 class="display" data-i18n="s12.headline"></h2>
        <p class="verbs" data-i18n="s12.verbs"></p>
        <div class="actions">
          <a class="btn btn-primary" href="quran-reader/" data-i18n="s12.cta1"></a>
          <a class="btn" href="#search" data-i18n="s12.cta2"></a>
          <a class="btn" href="#research" data-i18n="s12.cta3"></a>
        </div>
      </div>
    </section>

  </main>

  <footer class="site-footer" id="about">
    <div class="container footer-inner">
      <img src="assets/logo/logo-color.png" alt="" width="36" height="36">
      <div>
        <p class="footer-name" data-i18n="footer.name"></p>
        <p class="footer-rights" data-i18n="footer.rights"></p>
        <p class="footer-credit"><a class="footer-install" href="install.html" data-i18n="footer.install"></a></p>
        <p class="footer-credit" data-i18n="footer.credit"></p>
      </div>
    </div>
  </footer>

  <script src="assets/js/i18n.js"></script>
  <script src="assets/js/app.js"></script>
  <script src="assets/js/data-loader.js"></script>
  <script src="assets/js/home-quotes.js"></script>
  <script src="assets/js/search.js"></script>
  <script src="assets/js/share-install.js"></script>
<script src="assets/js/bottom-nav.js" defer></script>
</body>
</html>

```

---

## manifest.webmanifest

**Purpose:** PWA manifest

### Metadata

- Filename: `manifest.webmanifest`
- Extension: `.webmanifest`
- Size: `1.08 KB`
- SHA256: `6afb35f728ac19e74694b93c94df8c49df186cf684606386af1cc7bdc0d147c5`

### Full Content

```xml
{
  "name": "UQNS · Universal Qur'an Navigation System",
  "short_name": "UQNS",
  "description": "A digital entrance into the Qur'an: read, navigate, search and study in Arabic, English and Bangla.",
  "id": "/",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#000000",
  "theme_color": "#000000",
  "lang": "en",
  "dir": "ltr",
  "categories": ["education", "books", "reference"],
  "icons": [
    { "src": "assets/icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "assets/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "assets/icons/maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "shortcuts": [
    { "name": "Read the Qur'an", "short_name": "Read", "url": "/quran-reader/", "icons": [{ "src": "assets/icons/icon-192.png", "sizes": "192x192" }] },
    { "name": "Mushaf pages", "short_name": "Mushaf", "url": "/mushaf.html", "icons": [{ "src": "assets/icons/icon-192.png", "sizes": "192x192" }] }
  ]
}

```

---

## mushaf.html

**Purpose:** HTML page

### Metadata

- Filename: `mushaf.html`
- Extension: `.html`
- Size: `6.36 KB`
- SHA256: `d21d21802a33453f6befa96eb025b2190455c176820ebc3a81bf41a02482d0b5`

### Full Content

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Mushaf · UQNS</title>
  <meta name="description" content="Madinah Mushaf, page by page and juz by juz, with recitation for memorisation.">
  <meta name="theme-color" content="#0B0B0B">
  <link rel="icon" href="assets/logo/logo-color.png">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+Bengali:wght@400;500;600;700&family=Noto+Naskh+Arabic:wght@400;600&display=swap" rel="stylesheet">
  <script>
    (function () {
      var t = null;
      try { t = localStorage.getItem('uqns.theme'); } catch (e) {}
      if (t !== 'light' && t !== 'dark') {
        t = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
      }
      document.documentElement.setAttribute('data-theme', t);
    })();
  </script>
  <link rel="stylesheet" href="assets/css/styles.css">
  <link rel="stylesheet" href="assets/css/mushaf.css">
</head>
<body class="m-body" data-title-key="mushaf.title" data-desc-key="mushaf.desc">

  <header class="m-top" data-chrome>
    <a class="m-home" href="index.html" aria-label="UQNS"><img src="assets/logo/logo-color.png" alt="" width="28" height="28"></a>
    <div class="m-info" id="pageInfo" aria-live="polite"></div>
    <div class="m-tools">
      <a class="m-icon" id="pdfLink" href="#" target="_blank" rel="noopener" data-i18n-attr="aria-label:mushaf.pdf;title:mushaf.pdf">PDF</a>
      <button type="button" class="theme-toggle" id="themeToggle" data-i18n-attr="aria-label:theme.label">
        <svg class="icon-sun" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/></svg>
        <svg class="icon-moon" viewBox="0 0 24 24" aria-hidden="true"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
      </button>
      <div class="lang-toggle" role="group" data-i18n-attr="aria-label:lang.label">
        <button type="button" data-lang="en">EN</button>
        <button type="button" data-lang="bn">BN</button>
        <button type="button" data-lang="ar">AR</button>
      </div>
    </div>
  </header>

  <main class="m-stage" id="stage">
    <button type="button" class="m-arrow m-arrow-next" id="nextBtn" data-i18n-attr="aria-label:mushaf.next" aria-label="Next page">&#8249;</button>
    <div class="m-page">
      <img id="pageImg" alt="" hidden>
      <p class="m-missing" id="pageMissing" hidden data-i18n="mushaf.missing"></p>
    </div>
    <button type="button" class="m-arrow m-arrow-prev" id="prevBtn" data-i18n-attr="aria-label:mushaf.prev" aria-label="Previous page">&#8250;</button>
  </main>

  <footer class="m-bottom" data-chrome>
    <div class="m-row">
      <span class="m-counter" id="pageCounter"></span>
      <form class="m-jump" id="jumpForm">
        <input id="pageJump" type="number" min="1" max="604" inputmode="numeric" data-i18n-attr="aria-label:mushaf.jump;placeholder:mushaf.jump">
        <button type="submit" class="m-btn" data-i18n="mushaf.go"></button>
      </form>
    </div>
    <input class="m-slider" id="pageSlider" type="range" min="1" max="604" step="1" data-i18n-attr="aria-label:mushaf.jump">
    <div class="m-row m-actions">
      <button type="button" class="m-btn" id="juzBtn" data-i18n="mushaf.juzList"></button>
      <button type="button" class="m-btn m-btn-primary" id="audioBtn" data-i18n="mushaf.audio"></button>
    </div>
  </footer>

  <section class="m-sheet" id="juzPanel" hidden aria-labelledby="juzTitle">
    <div class="m-sheet-head">
      <h2 id="juzTitle" data-i18n="mushaf.juzList"></h2>
      <button type="button" class="m-btn" id="juzClose" data-i18n="mushaf.close"></button>
    </div>
    <div class="m-juz-list" id="juzList"></div>
  </section>

  <section class="m-sheet m-audio" id="audioPanel" hidden aria-labelledby="audioTitle">
    <div class="m-sheet-head">
      <h2 id="audioTitle" data-i18n="mushaf.audio"></h2>
      <button type="button" class="m-btn" id="audioClose" data-i18n="mushaf.close"></button>
    </div>
    <p class="m-now" id="audioLabel"></p>
    <p class="m-now-text quran" id="audioText" lang="ar"></p>
    <p class="m-status" id="audioStatus" role="status" aria-live="polite"></p>
    <div class="m-controls">
      <button type="button" class="m-btn" id="nextAyahBtn" data-i18n-attr="aria-label:mushaf.nextAyah" aria-label="Next ayah">&#8249;</button>
      <button type="button" class="m-btn m-btn-primary m-play" id="playBtn" aria-pressed="false"></button>
      <button type="button" class="m-btn" id="prevAyahBtn" data-i18n-attr="aria-label:mushaf.prevAyah" aria-label="Previous ayah">&#8250;</button>
    </div>
    <button type="button" class="m-btn m-wide" id="playPageBtn" data-i18n="mushaf.playPage"></button>
    <div class="m-settings">
      <label><span data-i18n="mushaf.qari"></span>
        <select id="qariSel"></select></label>
      <label><span data-i18n="mushaf.style"></span>
        <select id="styleSel"></select></label>
      <label><span data-i18n="mushaf.speed"></span>
        <select id="speedSel">
          <option value="0.75">0.75×</option><option value="1" selected>1×</option>
          <option value="1.25">1.25×</option><option value="1.5">1.5×</option>
        </select></label>
      <label><span data-i18n="mushaf.repeatAyah"></span>
        <select id="repAyahSel">
          <option value="1">1×</option><option value="2">2×</option><option value="3">3×</option>
          <option value="5">5×</option><option value="10">10×</option>
        </select></label>
      <label><span data-i18n="mushaf.repeatPage"></span>
        <select id="repPageSel">
          <option value="1">1×</option><option value="2">2×</option><option value="3">3×</option>
          <option value="5">5×</option><option value="10">10×</option>
        </select></label>
    </div>
  </section>

  <script src="data/quran-data.js"></script>
  <script src="data/reciters.js"></script>
  <script src="assets/js/i18n.js"></script>
  <script src="assets/js/app.js"></script>
  <script src="assets/js/data-loader.js"></script>
  <script src="assets/js/mushaf.js"></script>
</body>
</html>

```

---

## reader.html

**Purpose:** HTML page

### Metadata

- Filename: `reader.html`
- Extension: `.html`
- Size: `6.30 KB`
- SHA256: `477ddd0da8d7fd920657b222f530a96507d9e6039c50ae3f0ea7ffec328483ab`

### Full Content

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Qur'an Reader · UQNS</title>
  <meta name="description" content="Read the Qur'an by sura, juz, hizb or page.">
  <link rel="icon" href="assets/logo/logo-color.png">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Sans+Bengali:wght@400;500;600;700&family=Amiri:wght@400;700&display=swap" rel="stylesheet">
  <script>
    (function () {
      var t = null;
      try { t = localStorage.getItem('uqns.theme'); } catch (e) {}
      if (t !== 'light' && t !== 'dark') {
        t = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
      }
      document.documentElement.setAttribute('data-theme', t);
    })();
  </script>
  <link rel="stylesheet" href="assets/css/styles.css">
  <link rel="stylesheet" href="assets/css/reader.css">
</head>
<body data-title-key="reader.title" data-desc-key="reader.desc">

  <!-- Header: same markup and behaviour as the home page (theme + language toggles) -->
  <header class="site-header">
    <div class="header-inner">
      <a class="brand" href="index.html" aria-label="UQNS">
        <img src="assets/logo/logo-color.png" alt="UQNS logo" width="40" height="40">
        <span class="brand-name">UQNS</span>
      </a>
      <nav class="primary-nav" aria-label="Primary">
        <a href="reader.html" data-i18n="nav.read" aria-current="page" class="is-current"></a>
        <a href="mushaf.html" data-i18n="nav.mushaf"></a>
        <a href="index.html#navigate" data-i18n="nav.navigate"></a>
        <a href="index.html#discover" data-i18n="nav.discover"></a>
        <a href="index.html#research" data-i18n="nav.research"></a>
        <a href="index.html#tafseer" data-i18n="nav.tafseer"></a>
        <a href="index.html#resources" data-i18n="nav.resources"></a>
        <a href="index.html#community" data-i18n="nav.community"></a>
        <a href="index.html#about" data-i18n="nav.about"></a>
      </nav>
      <button type="button" class="theme-toggle" id="themeToggle" data-i18n-attr="aria-label:theme.label">
        <svg class="icon-sun" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/></svg>
        <svg class="icon-moon" viewBox="0 0 24 24" aria-hidden="true"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
      </button>
      <div class="lang-toggle" role="group" data-i18n-attr="aria-label:lang.label">
        <button type="button" data-lang="en">EN</button>
        <button type="button" data-lang="bn">BN</button>
        <button type="button" data-lang="ar">AR</button>
      </div>
    </div>
  </header>

  <main class="reader" id="top">

    <!-- Navigation bar: mode tabs + prev / select / next -->
    <div class="reader-bar">
      <div class="container reader-bar-inner">
        <div class="seg" id="modeTabs" role="group" data-i18n-attr="aria-label:reader.navBy">
          <button type="button" data-mode="s" data-i18n="reader.mode.sura"></button>
          <button type="button" data-mode="j" data-i18n="reader.mode.juz"></button>
          <button type="button" data-mode="h" data-i18n="reader.mode.hizb"></button>
          <button type="button" data-mode="p" data-i18n="reader.mode.page"></button>
        </div>
        <div class="pager">
          <button type="button" class="pg-btn js-step" data-step="-1">
            <svg class="chev" viewBox="0 0 24 24" aria-hidden="true"><path d="M15 18l-6-6 6-6"/></svg>
            <span data-i18n="reader.prev"></span>
          </button>
          <select id="unitSelect" class="pg-select" data-i18n-attr="aria-label:reader.goto"></select>
          <button type="button" class="pg-btn js-step" data-step="1">
            <span data-i18n="reader.next"></span>
            <svg class="chev chev-next" viewBox="0 0 24 24" aria-hidden="true"><path d="M9 18l6-6-6-6"/></svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Text options -->
    <div class="container reader-opts">
      <label class="opt">
        <span data-i18n="reader.text"></span>
        <select id="scriptSelect"></select>
      </label>
      <label class="opt">
        <span data-i18n="reader.tr.label"></span>
        <select id="trSelect"></select>
      </label>
      <p class="reader-info" id="readerInfo" role="status" aria-live="polite"></p>
    </div>

    <!-- Reading area -->
    <div class="container reader-wrap">
      <div id="readerBody" aria-live="polite"></div>
      <nav class="pager pager-bottom" aria-label="Pagination">
        <button type="button" class="pg-btn js-step" data-step="-1">
          <svg class="chev" viewBox="0 0 24 24" aria-hidden="true"><path d="M15 18l-6-6 6-6"/></svg>
          <span data-i18n="reader.prev"></span>
        </button>
        <button type="button" class="pg-btn js-step" data-step="1">
          <span data-i18n="reader.next"></span>
          <svg class="chev chev-next" viewBox="0 0 24 24" aria-hidden="true"><path d="M9 18l6-6-6-6"/></svg>
        </button>
      </nav>
      <p class="reader-credit" id="readerCredit"></p>
    </div>
  </main>

  <footer class="site-footer" id="about">
    <div class="container footer-inner">
      <img src="assets/logo/logo-color.png" alt="" width="36" height="36">
      <div>
        <p class="footer-name" data-i18n="footer.name"></p>
        <p class="footer-motto" data-i18n="footer.motto"></p>
        <p class="footer-rights" data-i18n="footer.rights"></p>
        <p class="footer-credit"><span data-i18n="footer.credit"></span> <a href="https://mj-ahmad.github.io/qn" target="_blank" rel="noopener">mj-ahmad.github.io/qn</a></p>
      </div>
    </div>
  </footer>

  <!-- Small files load up front. The large text/translation files are added on demand by reader.js
       with <script> tags, so this page also works when opened straight from disk (file://). -->
  <script src="data/quran-data.js"></script>
  <script src="assets/js/i18n.js"></script>
  <script src="assets/js/app.js"></script>
  <script src="assets/js/reader.js"></script>
</body>
</html>

```

---

## robots.txt

**Purpose:** Text configuration

### Metadata

- Filename: `robots.txt`
- Extension: `.txt`
- Size: `0.07 KB`
- SHA256: `bc94aec1eeefadc16c35074d9098ac789d420b6aac8e4e721e1acf132bdc99bf`

### Full Content

```text
User-agent: *
Allow: /

Sitemap: https://mj-ahmad.github.io/sitemap.xml

```

---

## sitemap.xml

**Purpose:** XML configuration

### Metadata

- Filename: `sitemap.xml`
- Extension: `.xml`
- Size: `0.56 KB`
- SHA256: `ee950fa57b054d261cd7dc925787093f805108e29ae1c092cb3d2eaac7e37f3e`

### Full Content

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://mj-ahmad.github.io/</loc><changefreq>weekly</changefreq><priority>1.0</priority></url>
  <url><loc>https://mj-ahmad.github.io/quran-reader/</loc><changefreq>monthly</changefreq><priority>0.9</priority></url>
  <url><loc>https://mj-ahmad.github.io/mushaf.html</loc><changefreq>monthly</changefreq><priority>0.8</priority></url>
  <url><loc>https://mj-ahmad.github.io/reader.html</loc><changefreq>monthly</changefreq><priority>0.6</priority></url>
</urlset>

```

---

## sw.js

**Purpose:** JavaScript functionality

### Metadata

- Filename: `sw.js`
- Extension: `.js`
- Size: `2.23 KB`
- SHA256: `378d016e16662794320482381c3b59f10b3bf8dfc414c05830882809d087b48e`

### Full Content

```javascript
/* UQNS service worker: makes the site installable and lets the shell open offline.
   Bump VERSION whenever a cached file changes, so visitors get the new files. */
const VERSION = "uqns-v5";
const SHELL = [
  "./",
  "index.html",
  "mushaf.html",
  "reader.html",
  "install.html",
  "manifest.webmanifest",
  "assets/css/styles.css",
  "assets/css/reader.css",
  "assets/css/mushaf.css",
  "assets/css/install.css",
  "assets/js/i18n.js",
  "assets/js/app.js",
  "assets/js/share-install.js",
  "assets/js/data-loader.js",
  "assets/js/home-quotes.js",
  "assets/js/search.js",
  "assets/js/bottom-nav.js",
  "assets/logo/logo-color.png",
  "assets/share/qr.svg",
  "assets/icons/icon-192.png",
  "assets/icons/icon-512.png",
  "assets/icons/maskable-512.png",
  "assets/icons/apple-touch-icon.png",
];

self.addEventListener("install", (event) => {
  event.waitUntil(caches.open(VERSION).then((c) => c.addAll(SHELL)).then(() => self.skipWaiting()));
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys()
      .then((keys) => Promise.all(keys.filter((k) => k !== VERSION).map((k) => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

function keep(request, response) {
  if (!response || !response.ok || response.type !== "basic") return;
  caches.open(VERSION).then((c) => c.put(request, response.clone()));
}

self.addEventListener("fetch", (event) => {
  const req = event.request;
  const url = new URL(req.url);
  if (req.method !== "GET" || url.origin !== self.location.origin) return;
  // The reader is its own app with its own caching; leave its requests alone.
  if (url.pathname.startsWith("/quran-reader/")) return;

  if (req.mode === "navigate") {
    // Pages: network first so updates show, cached copy when offline.
    event.respondWith(
      fetch(req)
        .then((res) => { keep(req, res); return res; })
        .catch(() => caches.match(req).then((hit) => hit || caches.match("index.html")))
    );
    return;
  }

  // Assets: cache first, then network. Mushaf page images are large, so they are not cached here.
  event.respondWith(
    caches.match(req).then((hit) => hit || fetch(req).then((res) => {
      if (!url.pathname.includes("/mushaf/")) keep(req, res);
      return res;
    }))
  );
});

```

---

# Statistics

- Total Files: 38
- Total Size: 0.83 MB
- Snapshot Type: Historical Application Archive
- Scope: UQNS V1
- Preservation Goal: Long-Term Reference

# Architecture Notes

- Includes HTML pages.
- Includes CSS stylesheets.
- Includes JavaScript modules.
- Includes branding assets.
- Includes PWA configuration.
- Includes offline service worker.
- Suitable for migration analysis.
