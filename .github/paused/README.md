# Travel map

This folder mirrors the paths used by the live site. The map, its data, and Leaflet are kept together here while Travel is offline.

## Restore the page

From the repository root, move the files in this folder back to their original locations. Merge the assets into the existing assets directory.

```sh
mkdir -p assets/data assets/vendor
git mv .github/paused/travel travel
git mv .github/paused/assets/css/travel.css assets/css/
git mv .github/paused/assets/js/travel.js assets/js/
git mv .github/paused/assets/data/travel.json assets/data/
git mv .github/paused/assets/vendor/leaflet assets/vendor/
```

Add `<a href="/travel/">Travel</a>` after News in the navigation on the homepage, Publications, and News. Refresh the place list as needed and preview the site before publishing.

## Update the map

`travel/index.html` is the travel page. All places live in `assets/data/travel.json` so one edit updates the map and place lists together. The map uses locally bundled Leaflet 1.9.4 (license in `assets/vendor/leaflet/LICENSE`) and OpenStreetMap tiles with visible attribution.

To add a place, append an object to `places` with a unique lowercase `id`, `name`, `country`, `status` (`visited`, `planned`, or `wishlist`), numeric `lat` and `lng`, and optional `when` and `note` strings. Coordinates should describe the destination, not a street address. Keep country names consistent so counts remain accurate. Move a wishlist place to `visited` after a trip. No build step is needed; commit and push the data file to publish updates.

You can also tell Codex the city/region, country, visited/planned/wishlist status, and optional dates or notes to add. Nothing is inferred from the academic bio.

Coordinate reference: Natural Earth’s worldwide `ne_10m_admin_1_states_provinces` and `ne_10m_populated_places` datasets, matched locally. State/province pins use approximate label locations; they do not imply visits to a particular city. Source: https://www.naturalearthdata.com/ and https://github.com/nvkelso/natural-earth-vector .

The initial list contains 24 visited destinations, with Jiangsu and Texas labelled as home bases. Sydney is planned for December 2026; Vienna is tentative for 2027. Future trips appear separately from visited places. The public page keeps the map and compact country-grouped lists, without dashboard counters, search, or filter controls. Panama City is interpreted as Panama, and New York as the state, matching the surrounding state entries.
