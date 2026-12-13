# The Pizza Shop Surf Report

Built from the shared core (`core/`) plus the `pizzashop` theme (`themes/pizzashop/`). Change the core or the theme and rebuild with `python3 build.py pizzashop`; don't edit these files by hand.

- Customer app: this folder. Upload everything here to the repo `pizzashop-surf-report`, then Settings > Pages > Deploy from branch > main / root.
- Owner app: `admin/`, served at `.../pizzashop-surf-report/admin/`. It posts the one promotion by saving `promo.json` in the separate repo `pizzashop-promo` through the GitHub API, using a fine-grained key limited to that repo only (Contents: read and write). The key is entered once on the owner's phone and never stored in either repo. It cannot change this app.

Forecast: Open-Meteo.com (CC BY 4.0). Fonts under the SIL Open Font License (see fonts/).
