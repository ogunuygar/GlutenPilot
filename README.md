# GlutenPilot 2.7 — Google Maps developer demo (not for production)

Private development/test build. Keep your normal v2.6 site unchanged. Unzip to a private folder and serve locally (e.g. `python -m http.server 8000 --bind 127.0.0.1` from this folder, then open http://localhost:8000). Do not publish this demo key or build to the public repository. GPS requires localhost or a secure HTTPS origin.

Radar defaults to Google Maps demo and offers Geoapify as a separate fallback. No key entry is needed. Google searches return possible matches, not verified gluten-free venues. Exact straight-line radius is enforced locally; queries use a location bias and up to 20 results each, not exhaustive. Google results are not persisted, not mixed with Geoapify or plotted on its OSM map. City lookup uses the existing Geoapify key. Google demo quotas and restrictions apply; production use requires standard billing. Rotate exposed credentials and restrict them before broader use.

Google privacy: https://policies.google.com/privacy ; terms: https://maps.google.com/help/terms_maps/ ; developer demo: https://developers.google.com/maps/documentation/javascript/demo-key

Existing barcode scanning, recipes and storage code are unchanged. Geoapify mode retains its map and dietary filters.
