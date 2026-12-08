# Los Angeles Cannabis Dispensary Map

A responsive, mobile-friendly map of licensed cannabis storefront retailers in the City of Los Angeles.

- Live map: https://devmanmike.github.io/la-dispensary-map/
- Map library: Leaflet 1.9.4 (inlined), OpenStreetMap tiles.
- Data: `dispensaries-la.json` and `dispensaries-la.csv`.

## Data source

California Department of Cannabis Control (DCC) retailer licenses, cross-checked against the Los Angeles Department of Cannabis Regulation (DCR) list. Addresses were geocoded with Nominatim / the US Census geocoder. Opening hours and websites were added on 2026-12-08 from public listings (Leafly, Weedmaps), shop websites and a brand store locator. Each record names its source in `hours_source` / `website_source`, and how it was matched in `hours_match` / `website_match`. Hours and websites that could not be found are left blank. Hours may have changed; confirm with the shop.

Last checked: 2026-12-08 (licenses 2026-12-06).

Verify any shop with the licensing agency before relying on it. Licenses change.
