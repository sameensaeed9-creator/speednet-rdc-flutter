SpeedNet RDC Flutter - Full Language Global Rebuild Fix

Updated:
1. Bottom menu bar now listens to appLang and rebuilds immediately after language selection.
2. Main tab pages are recreated with language keys so Home, Special Offers, Bundles, My Subscriptions and Menu update A-to-Z.
3. Shell/AppBar listens to appLang for opened pages.
4. Hardcoded payment/order labels moved to translation functions.
5. Package availability text now uses translated keys.
6. Web-style SpeedNet package fit matching remains preserved: data-only packages available, voice/SMS/non-data unavailable, fallback live package matching same as previous fixed version.

If any single word still appears in English, search that exact text in lib/main.dart and wrap it with trText('...') or add it into tr()/trText maps.
