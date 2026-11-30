# GlutenPilot v2.6 — Preconfigured Radar

Deploy the complete folder to GitHub Pages over HTTPS. Existing product and recipe data remains in the same local storage key. This release replaces the old Overpass search with Geoapify's hosted Places and Geocoding APIs. The map and results remain inside the app. No local curated venue list is included.

## Deployment (preconfigured)
1. Upload all files to GitHub Pages and update the app. The supplied Geoapify browser key is already configured in `radar-config.js`; there is no user setup screen.
2. In your Geoapify project, restrict this key to your exact GitHub Pages origin (e.g. `https://YOURNAME.github.io`). A browser key is visible in the repository and network tools; it is not a secret. The supplied key was previously shared in chat. Rotate it if necessary and replace it in the config. No paid plan or payment card is needed for the free tier.
3. Open Radar, choose 2/5/10/20/30 km and Use my location, or search for a city. Results are filtered by `conditions=gluten_free` and straight-line distance. The map is optional.

## Limits and safety
- Free plan: 3,000 credits/day at time of release, subject to provider terms and quota. Up to 200 Places results cost up to 10 credits (one per 20); a city lookup is separate. Do not add a paid plan if you want no billing. See https://www.geoapify.com/pricing/.
- Geoapify uses mainly OpenStreetMap data. It avoids public Overpass queries, but coverage can be incomplete, especially where dietary information is missing. The condition is a listing signal, not verification of the current menu. Explicit `diet:gluten_free=only` raw tags are labeled separately; explicit contradictory tags are rejected. No guarantee of cross-contact safety.
- Key, location/city, and query go to Geoapify for the requested search. No location history is persisted. The optional Leaflet/OSM map makes separate tile requests; directions links open an external map only on tap.
- Internet is required for live results. A blank key, authorization error, quota error, timeout, malformed response and successful empty result are handled separately. Previous results may be shown from the current session on a failure, marked as earlier results.
- API reference: https://apidocs.geoapify.com/docs/places/index.html and https://apidocs.geoapify.com/docs/geocoding/. Powered by Geoapify; © OpenStreetMap contributors.

## Update
Replace all files, then use More → Check for updates → Update now.

## Verification
The supplied key is preconfigured; the existing search and filtering code is unchanged. Local request construction and mock responses tested; live provider access and allowed-origin configuration are not verified. Config is fetched network-first on each app load when the new service worker is active, with offline fallback.
