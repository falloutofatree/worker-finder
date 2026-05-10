# Small Engine Repair Finder

A single-page web app to find nearby small engine repair shops with phone numbers.

## How it works

- Asks for your location via the browser's Geolocation API.
- Queries the free [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) for OpenStreetMap data on shops/services tagged for small engine, lawn mower, or outdoor power equipment repair.
- Filters to results that have a phone number on file.
- Sorts by distance and renders tap-to-call buttons (`tel:` links) plus a map link for each shop.

## Use

Just open `index.html` in any modern browser. No build step, no API keys, no server.

For the geolocation prompt to work, browsers require either `localhost` or HTTPS. Easiest local options:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Or host the file on any static host (GitHub Pages, Netlify, Cloudflare Pages, etc.).

## Notes

- Coverage depends on OpenStreetMap data quality in your region. Rural areas may be sparse — try a larger radius.
- The query includes multiple tag patterns (`shop=outdoor_power_equipment`, `craft=small_engine_repair`, `repair=lawn_mower`, name regex matches, etc.) to catch shops tagged inconsistently.
- Three Overpass mirrors are tried in order, so a single endpoint outage won't break the app.
