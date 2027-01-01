# Source monitor report — 2027-01-01T06:19:48Z

_monitor v3.11 · schema mode off (whole-page fallback)_

5 changed · 0 suspect · 0 schema-suspect · 1 manual-review · 0 error · 9 total

## 🔶 CHANGED (5)
- **UN treaty status**
    - was `sha256:07ab60e4eac37bb2a2a7d8c021189ef89eb9e9c1c9f38053a0271b89aedf6cc6`
    - now `sha256:df46613fea4e2ab70c42dc0e4b5a37f96957f0ead98c181bc520d1a32ec83577`
    - diff: `monitoring/snapshots/pages/un-treaty-status.change-20270101-061948.md`
- **UNOOSA treaties & principles index**
    - was `sha256:f518c1e025e341f3a3b2373b69cb0c8b1e511a2a0312a085279078416aec9873`
    - now `sha256:42a4e1c015943e2c055f09f8aeb04106aaa6ad3cb5ec3302e0f015837e3249ea`
    - diff: `monitoring/snapshots/pages/unoosa-treaties-principles-index.change-20270101-061948.md`
- **UNOOSA space law resolutions**
    - was `sha256:ae1e1c26d82d841e498609d25a1988b53ca2d25ea98c1e464c2adb6a83434947`
    - now `sha256:e0a164fcee5d43613537148acbc290ce8a16a2d62141530c4eff37d15a7341af`
    - diff: `monitoring/snapshots/pages/unoosa-space-law-resolutions.change-20270101-061948.md`
- **UNOOSA national space law**
    - was `sha256:917c5ac17f36e8f026c06396a1bb6cd70d1f7b613dff47dfbe79af9623b86d4d`
    - now `sha256:a69536c3abcddd42fa7a955ac32d7e9c355ca52f13d9680509c7c35ec712704b`
    - diff: `monitoring/snapshots/pages/unoosa-national-space-law.change-20270101-061948.md`
- **UNOOSA non-binding instruments compendium**
    - was `sha256:c8ceabf789944dafd1c0eac94694bd4cd4718e406a0cea51fddbe0173fbe6915`
    - now `sha256:afe06df03fb8f34979079fb8c1153e204c4a5392fb2b7ce00bcc8e03559c6d2c`
    - diff: `monitoring/snapshots/pages/unoosa-non-binding-instruments-compendium.change-20270101-061948.md`

## 🟠 MANUAL — JS-rendered source, auto-monitor cannot see the law (1)
- **ASTRO database**

## ✅ unchanged (3)
- **ODS record copy - A/RES/1721(XVI)**
- **ODS record copy - A/RES/1962(XVIII)**
- **ODS record copy - A/RES/1884(XVIII)**

_Automation only watches and queues. A flag may be a genuinely new or amended instrument OR a cosmetic page update — the maintainer triages. **MANUAL** sources are JavaScript apps a stdlib fetch cannot see. **SUSPECT** means too little text to trust. **SCHEMA SUSPECT** means selectors probably broke. Nothing is ingested automatically._

_Each page source's comparable text is retained at `monitoring/snapshots/pages/`, and a CHANGED source leaves a bounded word-level diff note beside it as `…/<slug>.change-<YYYYMMDD-HHMMSS>.md` — one per movement. A flag can therefore be triaged after the fact, from a clone, long after the page itself has moved on._
