# Source monitor report — 2026-12-01T06:29:41Z

_monitor v3.11 · schema mode off (whole-page fallback)_

5 changed · 0 suspect · 0 schema-suspect · 1 manual-review · 0 error · 9 total

## 🔶 CHANGED (5)
- **UN treaty status**
    - was `sha256:2ef128e0c91df0456b209e95b5a4fdb0740f33fdc2fb7ae757c556ed09eae0e1`
    - now `sha256:07ab60e4eac37bb2a2a7d8c021189ef89eb9e9c1c9f38053a0271b89aedf6cc6`
    - diff: `monitoring/snapshots/pages/un-treaty-status.change-20261201-062941.md`
- **UNOOSA treaties & principles index**
    - was `sha256:98a405561de3ef83702586f7d1b2cfcb8ad253aa6fbd852650dd016453f7bb79`
    - now `sha256:f518c1e025e341f3a3b2373b69cb0c8b1e511a2a0312a085279078416aec9873`
    - diff: `monitoring/snapshots/pages/unoosa-treaties-principles-index.change-20261201-062941.md`
- **UNOOSA space law resolutions**
    - was `sha256:d66c08977d0d391a8389e2caae3c29ee3b042101f61291961408260b4f0b4de7`
    - now `sha256:ae1e1c26d82d841e498609d25a1988b53ca2d25ea98c1e464c2adb6a83434947`
    - diff: `monitoring/snapshots/pages/unoosa-space-law-resolutions.change-20261201-062941.md`
- **UNOOSA national space law**
    - was `sha256:030e5e9a8749555cba2dbf65c4f8bbbf8d89bc45dbd546b1d50212226fe6643b`
    - now `sha256:917c5ac17f36e8f026c06396a1bb6cd70d1f7b613dff47dfbe79af9623b86d4d`
    - diff: `monitoring/snapshots/pages/unoosa-national-space-law.change-20261201-062941.md`
- **UNOOSA non-binding instruments compendium**
    - was `sha256:ac484afeadeb1fed3512adc523f5ef46289bf257a71dfd5cc478296931a94cfc`
    - now `sha256:c8ceabf789944dafd1c0eac94694bd4cd4718e406a0cea51fddbe0173fbe6915`
    - diff: `monitoring/snapshots/pages/unoosa-non-binding-instruments-compendium.change-20261201-062941.md`

## 🟠 MANUAL — JS-rendered source, auto-monitor cannot see the law (1)
- **ASTRO database**

## ✅ unchanged (3)
- **ODS record copy - A/RES/1721(XVI)**
- **ODS record copy - A/RES/1962(XVIII)**
- **ODS record copy - A/RES/1884(XVIII)**

_Automation only watches and queues. A flag may be a genuinely new or amended instrument OR a cosmetic page update — the maintainer triages. **MANUAL** sources are JavaScript apps a stdlib fetch cannot see. **SUSPECT** means too little text to trust. **SCHEMA SUSPECT** means selectors probably broke. Nothing is ingested automatically._

_Each page source's comparable text is retained at `monitoring/snapshots/pages/`, and a CHANGED source leaves a bounded word-level diff note beside it as `…/<slug>.change-<YYYYMMDD-HHMMSS>.md` — one per movement. A flag can therefore be triaged after the fact, from a clone, long after the page itself has moved on._
