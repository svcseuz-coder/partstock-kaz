# PartStock Kaz — ASC Kazakhstan

Offline spare-parts catalog for the Kazakhstan ASC warehouse.
Search parts by code, description or model, see ASC prices (KZT) and live
warehouse stock (Kazakhstan-MWH), browse brand → model → part type, and check
CRM interchangeability (alternative part codes).

The app works fully offline. No account, no internet connection and no data
collection are required after install. Separate app from PartStock (UZ) —
both can be installed on the same phone.

## Download

**Latest APK (stable link):**

https://github.com/svcseuz-coder/partstock-kaz/releases/latest/download/PartStock-Kaz.apk

All versions: [Releases](../../releases)

## Install (Android)

1. Open the download link on the phone (Telegram / browser).
2. Allow "Install unknown apps" for the app you opened the file with
   (Settings → Apps → Special access → Install unknown apps).
3. If Google Play Protect shows a warning, tap "Install anyway" — the APK is
   signed with a development key, not distributed via Play.
4. The app is ~8 MB; installing an update over an old version works, but if
   install is rejected, uninstall the previous PartStock Kaz first (catalog
   data is re-imported from the bundled snapshot).

## Current version

PartStock Kaz 1.0.0 — December 2026 (catalog snapshot 2026-12-08)

Catalog: 1,111 parts · 229 models · 27 categories · TECNO, Infinix, itel,
VILLAON. Warehouse: Kazakhstan-MWH.

- Warehouse stock per warehouse: available, quantity and frozen, plus the total.
  Bin (cell) codes are not shown.
- Fits models card from the CRM interchangeability list (Alternative badges).
- Share a part to Telegram or any other app (description, code, price, stock).
- Visual parts guide: one example code per part type, category photos,
  exploded phone-layout diagram with zoom, RU one-line descriptions.
- XLSX catalog update from the CRM ASC Price export (KZ rows).

## Notes

- Prices and quantities are shown exactly as imported from the CRM export;
  missing data is never estimated.
- Price is not stock: a part can have an ASC price but no warehouse rows.
- Compatibility is taken only from the CRM interchangeability list.
- The same CRM export file contains UZ and KZ rows; the app imports only
  Kazakhstan rows.
