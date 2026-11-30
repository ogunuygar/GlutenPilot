# GlutenPilot v1.7.0 — Barcode scanner + Gluten-Free Kitchen

English, mobile-first PWA. No account or app backend. Scan a barcode; Open Food Facts is checked first and USDA FoodData Central (exact GTIN only, DEMO_KEY limits) is a fallback if ingredients are missing. If no reliable information is retrieved, read the current package manually. No ingredient-photo/OCR feature or manufacturer/web search links. Database product pictures are optional.

## Result meanings
- Red: possible gluten ingredient, allergen or warning found.
- Green: explicit gluten-free wording in the database with an ingredient list and no detected conflicting terms. **Not a safety guarantee.**
- Amber: insufficient information, wheat-free only, oats, ambiguous or unidentified cross-contact. Explicit traces of only recognized non-gluten allergens (e.g. eggs, milk, soy, lupin) no longer block a green claim. Other allergen information remains visible; unknown or gluten-related trace warnings still require review.

Affirmative free-from wording (including Weizenfrei, Weizenfree, wheat-free, gluten-free, glutenfrei, without gluten) is not itself a warning. Independent ingredients, allergen tags and trace warnings remain active. Negated claims are treated cautiously. Always verify the actual package. Wheat allergy is distinct from coeliac disease. Database records can be stale, incomplete or incorrect.

## Install / update
Upload all ZIP contents, including icons/, to your existing GitHub Pages repository root. Open HTTPS in Safari or Chrome and allow camera access. More → Check for updates → Update now. Your previous storage key is unchanged; old personal recipes, shopping lists and diary entries remain in the JSON export. The new curated recipe library is separate from those records. Recheck old saved scans; old results are not recalculated automatically.

Data: Open Food Facts (ODbL; https://world.openfoodfacts.org/), USDA FoodData Central (https://fdc.nal.usda.gov/). ZXing browser 0.1.5 via jsDelivr is the fallback scanner. Internet required for lookups and first fallback library load. Local data is not encrypted. Real hardware and live API results require device testing.

## Gluten-Free Kitchen
The new Recipes tab contains 100 published recipe references: 51 Turkish, 47 German & Alpine, and 2 international. Browse by cuisine, category (main dishes, starters/snacks, soups, salads, bread/dough, desserts), or text search. Save favourites locally and tick ingredients while preparing a dish.

68 entries include English recipe notes with source-based quantities and paraphrased preparation. 32 are source-only entries, explicitly marked as such. Every entry links to the original recipe, names the publisher, and shows cooking method plus time, heat and yield when available. Missing or unclear values are not guessed. Original recipes may be Turkish, German or English. No food photos are copied. The recipes have not been independently kitchen-tested. Check the original for details, verify ingredients and prevent cross-contact.

Recipe notes and categories are bundled for offline use after successful PWA caching; original external recipes need internet. The barcode assessment and camera implementation are unchanged from 1.4.0, including the saved-scan rules version.

## v1.6 expansion
100 unique recipe references; 68 with English offline recipe notes, 32 with original-source links only. The 54 additions include 33 with ingredient amounts and preparation notes and 21 reference-only entries. Source availability and recipe detail vary. No recipe was independently kitchen-tested. Added an Offline notes filter. Original v1.5 recipe IDs and all barcode decision and camera logic retained; release strings updated.

## v1.7 Motion edition
Presentation-only improvements: animated home scanner motif, tap feedback, live scan sweep, lookup animation, verdict reveal, recipe and navigation transitions, reduced-motion support. No intentional changes to camera, database, gluten assessment, stored data or recipe content. No extra libraries.

## v1.8 — Studio edition
- New dark evergreen hero with animated radar, electric-lime scanner button, lavender recipe shortcut, new app icon and floating navigation.
- All verdict logic, scanner behavior, recipe data and local storage unchanged. CSS respects reduced motion.
- No new third-party dependencies. App shell update version 1.8.0.

## v1.9 — Midnight & Merlot
- Navy scanner, champagne accents, merlot recipe surfaces, warm ivory canvas and matching icons.
- No changes to barcode logic, verdict meanings, recipe content or local storage.
- Design guidance: https://accessibility.huit.harvard.edu/color

## v2.0 — Neon / Futuristic
- Full circular animated scanner button, four real shortcuts, luminous floating navigation and matching icons.
- Holographic product stage uses actual database photo when supplied, otherwise a generic scan icon. No simulated product photos.
- Horizontal recipe cards, quick category chips and collapsible filters. Existing 100 recipes and source links retained; category icons rather than dish photographs.
- Original barcode assessment, API lookup and camera code preserved. Local data key unchanged.
- Local wave.svg is cached with app shell. CSS/SVG animation, no new dependencies; reduced motion supported.
- Chromium simulation: four viewport sizes, navigation, recipe category filter and detail, all three verdict states, camera overlay and reduced motion. Live phone camera, network APIs and service worker update not retested.

## v2.1.0 — Gluten-free Radar

- New Radar tab and home shortcut. Scan history remains under More; saved products remain accessible from Home. Existing scanner, assessment rules and 100 recipe data are unchanged.
- Search with your browser location (explicit permission) or choose a city via Open-Meteo's non-commercial geocoding API (GeoNames data). No location is saved to persistent storage. The requested search centre is transmitted to the map provider; the map tile provider receives the displayed tile area if Show map is tapped. No account or API key. Internet required.
- Overpass endpoint: `https://overpass.private.coffee/api/interpreter`. Only named food venues explicitly tagged `diet:gluten_free=yes` or `only` in OpenStreetMap are shown; distances are straight-line. `only` is an OSM tag, not a medical certification. No live menu parsing, no cross-contact certification, no inferred gluten-free status. Links to the listed website/menu, external menu search, OSM record and directions. Coverage depends on community contributions; no results does not mean no gluten-free restaurants exist. A failed request is separately reported.
- 2, 5, 10, 20, 30 km radius, diet and venue-type filters. In-memory five-minute query cache; manual searches only, no background polling. Public community API is suitable for light personal use only; if usage scales, migrate to a supported hosted provider. Optional map uses Leaflet 1.9.4 and standard OSM tiles (no prefetch or offline tile caching).
- Sources and policies: https://wiki.openstreetmap.org/wiki/Key:diet:gluten_free ; https://www.openstreetmap.org/copyright ; https://operations.osmfoundation.org/policies/tiles/ ; https://overpass.private.coffee/ ; https://open-meteo.com/en/docs/geocoding-api ; https://www.geonames.org/ ; https://leafletjs.com/ . Open-Meteo free API is for non-commercial use; check provider terms before broader deployment.
- Always verify the current menu and preparation with the venue. Location permission, live endpoints and map tiles must be checked on the actual HTTPS deployment.

## v2.2.0 — Radar connection recovery

- Central Europe: Dresel Europe (regional OSM), then Private.coffee, then FOSSGIS. Elsewhere: the two global providers. Provider changes are automatic on timeout, HTTP error, network/CORS failure or invalid/incomplete response. A successful empty result is not an error.
- Single dietary tag query with a bounded rectangle and local exact-radius and venue-type filtering. The regional mirror uses form POST, global mirrors use GET. Request timeouts are 10/11/12 seconds; user may cancel. Server-side query timeout is 8 seconds.
- Visible provider progress and expandable diagnostics. Successful results may be reused for 5 minutes, or up to 1 hour on failure (clearly labelled), in memory only. No new persistent location data. No unverified external search results.
- Provider documentation: https://ovp.dresel.systems/ ; https://overpass.private.coffee/ ; https://wiki.openstreetmap.org/wiki/Overpass_API . All public services are best effort; live network access from the build environment was blocked by DNS. Simulated tests do not establish live availability.

## v2.3.0 — Google Maps Radar (no key, no billing)

- Replaces the v2.2 Overpass, city-geocoding and Leaflet Radar entirely with official Google Maps search URLs (`https://www.google.com/maps/search/?api=1&query=...`). The `api=1` parameter is a URL version marker, **not** a paid API or key. No Google Cloud setup, card, or API credentials are required for Radar. See https://developers.google.com/maps/documentation/urls/get-started .
- Choose an optional city and German/English/Turkish search terms, then open all places or a category (restaurants, cafés, bakeries, pizza, desserts, specialist venues). Without a city, Google Maps attempts to find nearby listings based on its own location settings. GlutenPilot never requests GPS for Radar, never stores the city, never reads or caches Maps results. A search link opens the external Google Maps app or browser. The animated radar is decorative, with no fake pins or live scanning progress. No radius or distance filter is implied.
- Google search results are candidates, not verified gluten-free establishments. Check the actual menu and staff guidance before ordering; even specialist search terms do not certify a venue. Internet is required for Google Maps. No scraping or embedding of Maps listings.
- Existing barcode lookup (Open Food Facts and USDA fallback), gluten assessment, recipes and local data remain unchanged. Barcode lookups still use their existing free data APIs.
