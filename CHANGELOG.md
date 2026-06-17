# CHANGELOG

All notable changes to FuguCert are documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for the tetrodotoxin incident pipeline dropping reports when the health ministry endpoint returns a 202 instead of 200 — this was silently failing for at least two weeks in the Korean region (#1337)
- Fixed chain of responsibility attribution breaking when a certified chef clocks out mid-service and a second chef takes over the same plating session
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Insurer integration module now pulls regional incident history at premium recalculation time instead of caching a 30-day-old snapshot — adjustments should be noticeably more accurate for high-volume restaurants (#892)
- Added support for the new MHLW certification tier that rolled out in February; the old three-tier mapping was causing some Fugu Torafugu specialists to show as lapsed when they weren't
- Post-incident legal hold automation refactored to consistently hit the sub-400ms trigger window under load; was occasionally creeping to ~600ms on the Seoul nodes during dinner service peaks
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched chef certification expiry alerts that were firing 30 days early for certifications issued in South Korea due to a timezone offset bug in the KST normalizer (#441)
- Kitchen audit result ingestion now handles the new PDF export format from the Japanese regulatory portal — the old parser had been silently skipping the equipment compliance section since sometime in December

---

## [2.3.0] - 2025-09-19

- Overhauled the plating event log schema to include prep-station assignment alongside chef ID; this was the main thing blocking proper chain of responsibility docs for multi-station kitchens and a few insurers had been asking about it for a while
- Real-time certification dashboard now supports the 14 non-JP/KR jurisdictions — previously you could add them in settings but the alert routing didn't actually work for most of them (#719)
- Improved PDF generation for legal hold packages; page ordering was inconsistent when an incident spanned a shift boundary and honestly I'm not sure how nobody caught this sooner