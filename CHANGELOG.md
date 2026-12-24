# Changelog

All notable changes to Wandermark. This project uses loose [semantic
versioning](https://semver.org/) while pre-1.0 (expect rough edges; the data
format may still shift).

The version that ships in the app is the `WANDERMARK_VERSION` constant near the
top of the `<script>` in `wandermark.html`, and it's shown at the bottom of the
⋯ menu.

---

## [0.9.103] — Remove import reminder notes

### Fixed
- The Ramen Tokyo 百名店 and Taipei/Taichung/Tainan import files added a line to
  every place's notes saying the pin was approximate and to run Enrich from
  Google. Those exact lines are now removed when maps load from the browser,
  an import or Drive. Other note text (closing days, award notes) is kept.

## [0.9.102] — Google Places back on

### Changed
- `CONFIG.googlePlacesEnabled` is `true` again. Search uses Google Places
  (autocomplete with session tokens, "Search Google for …" for full Text
  Search), tapping a Google POI opens its details, popups offer "📷 Load photo",
  and ⋯ → Enrich from Google is available. The cost-saving behaviour from 0.9.101
  stays in place. Keep a requests-per-day quota on the Places API in the Cloud
  console as the hard spending cap.

## [0.9.101] — Cheaper Google Places usage

Preparation for turning `CONFIG.googlePlacesEnabled` back on (still `false`).

### Changed
- **Search:** typing runs Places Autocomplete only, with one session token per
  search, so the keystrokes and the final pick are billed as one session rather
  than per request. Results are cached per query (refocusing the box doesn't
  search again). The full Text Search — better for some kanji names, but a
  pricier per-request call — used to run alongside every autocomplete; it now
  runs only when you tap the **🔎 Search Google for "…"** row.
- **Popup photos:** opening a popup no longer makes a Place Details call to
  refresh the photo. If a place has no photo or its saved photo link has expired,
  a **📷 Load photo** button fetches it once on tap.
- **Place list:** no longer loads Google photo thumbnails (each load is billed);
  photos appear in popups only.
- **Enrich from Google / Refresh from Google** ask for confirmation with an
  estimate of how many paid requests the run will make.

---

## [0.9.100] — Paste a location from Google Maps

### Added
- The search bar accepts things copied from Google Maps, so you can add exact
  spots that OpenStreetMap search doesn't know — all decoded in the app, with no
  Places API calls:
  - a full Google Maps link (uses the place's own pin coordinates and its name);
  - coordinates, decimal (`35.6613, 139.7006`) or degrees/minutes/seconds
    (`35°39'40.7"N 139°42'02.2"E`);
  - a plus code, full (`8Q7XMP62+X6`) or short with a locality
    (`MP62+X6 Shibuya, Tokyo`, resolved against that locality, or the visible
    map area if none is given).
  A "📍 … ＋ Add" result opens the Drop-a-pin dialog with the name filled in;
  pasted links are saved so "Open in Google Maps" goes to that exact listing.
- Google's short share links (`maps.app.goo.gl/…`) can't be opened from a
  browser page; if the share text includes a name/address it's looked up
  approximately, otherwise the result explains how to copy the plus code or
  coordinates instead.

---

## [0.9.99] — Google base map back, Places still off

### Changed
- Split the cost switch in two: `CONFIG.googleMapsEnabled` (now `true`) brings the
  Google base map back, and the new `CONFIG.googlePlacesEnabled` (`false`) keeps
  every Places/Geocoding call off — the part that was actually billed.
- With Places off on the Google map: the Maps script loads without the Places
  library; place search and address lookup use OpenStreetMap Nominatim (biased to
  the visible area of whichever map is showing); Google's own POIs aren't
  tappable (tapping one would fetch billed details); saved Google photos stay
  hidden; "Enrich from Google" stays hidden.

---

## [0.9.98] — Switch to turn off billed Google Maps APIs

### Added
- `CONFIG.googleMapsEnabled` (set to `false`): a site-wide switch for everything
  in Google Maps Platform, which is billed per use to the project that owns the
  shared key — for everyone who opens the site. When off:
  - the map always uses OpenStreetMap (even if someone has entered their own
    Google key), and the Google option in Map style is replaced by a note;
  - no Places autocomplete/search/details, geocoding, or the per-popup photo
    refresh (previously a billed Place Details call every time a popup opened);
  - saved Google place-photo links aren't loaded in popups or list thumbnails
    (each load is billed); places show their emoji instead;
  - "Enrich from Google" is hidden.
- Google Drive sync and sign-in use separate, non-billed APIs and keep working.
  Set the switch back to `true` to restore Google Maps.

---

## [0.9.97] — Day filter as a dropdown

### Changed
- The seven "Open on" day chips are replaced by one compact dropdown next to
  **🕔 Open now**: "📅 Any day", then "Open Mon (n)" … "Open Sun (n)" with the
  number of places open that day and today marked. It turns teal while a day is
  selected; choose "Any day" to clear.

---

## [0.9.96] — "Open on" day chips

### Added
- A row of day chips (Mon–Sun) next to **🕔 Open now**. Tap a day to show only
  places open at some point that day; tap it again to clear. Each chip shows how
  many places with known hours are open that day, and today's chip is outlined.
  Places with no hours data stay visible, as with the existing hours filter.
  (This drives the same filter as More filters → Filter by opening hours, which
  still offers specific times.)

### Fixed
- **Open now** always checks today; before, if a different day was chosen in
  More filters, it checked that day at the current time.

---

## [0.9.95] — Fix: popups randomly disappearing

### Fixed
- **Open popups closed on their own.** Every map refresh (`renderAll` → engine
  `refresh`) removed and recreated every pin. That runs after each Drive sync
  (every 2 min, on returning to the app, on window focus), after each autosave to
  Drive, and on filter changes — and removing a pin closes the popup attached to
  it. Both engines now keep pins whose position, icon, color and name are
  unchanged, and only rebuild the ones that differ; if the pin with the open
  popup does change, the popup is re-attached to its replacement. Pins look up
  their place by id when tapped, so they always show current data.
- The automatic sign-in renewal (0.9.93) no longer reloads the page while a
  popup is open.
- Fewer pin rebuilds also means less work on every refresh.

---

## [0.9.94] — Fix: edits lost when a background sync ran mid-edit

### Fixed
- **Place edits (icon, category, notes, tags) sometimes didn't save.** Drive sync
  (every 2 min, on returning to the app, and after sign-in renewal) replaced every
  clean map's places with fresh copies — even when the Drive file hadn't changed.
  An open popup still held the old copy, so Save edited an object that was no
  longer in the map. Sync now only replaces a map when its Drive file's
  `modifiedTime` actually changed, and the popup's Save applies the edit to the
  current copy of the place (looked up by id).
- Same protection for the category editor's Save.

---

## [0.9.93] — Automatic sign-in renewal

Google's browser sign-in tokens last one hour, and a server-less app can't get a
refresh token, so renewal is a `prompt=none` redirect bounce to Google and back
(no UI while your Google session is alive).

### Changed
- The silent bounce now also runs when you **come back to a tab Android kept
  alive** (previously only on a full page load, so returning to the app after
  putting the phone down always left you signed out), and when the page has sat
  **idle for 2 minutes** with an expired token.
- Bounces send `login_hint` with your account email (remembered after sign-in),
  so Google can renew silently even when the phone has several Google accounts.
- The map returns to the **same view** after any sign-in round trip instead of
  re-fitting to all places.
- Skipped while a dialog is open or the search box has text; throttled to one
  failed attempt per 30 min per tab so a session that needs input can't cause
  repeated reloads. A failed renewal's reason shows in the 🔑 badge tooltip.
- The 🔑 badge pulses when sign-in is needed (the CSS existed; the class was
  never applied).

---

## [0.9.92] — Faster Google Maps zoom; clear button on search

### Changed
- **Google Maps zoom performance** (the engine the hosted site uses — 0.9.90 only
  touched the OpenStreetMap engine). Each pin's emoji was a marker `label`, which
  forces Google to render every pin as its own DOM element. The emoji is now drawn
  into the pin's SVG icon (cached per color+emoji) and markers are
  `optimized:true`, so Google batches them onto canvas tiles.
- Place-name labels are hidden while a zoom is in progress and laid out once when
  the map settles, instead of every label being repositioned on every frame.

### Added
- ✕ button in the main "Search a place to add…" bar to clear it in one tap.

---

## [0.9.91] — Fix: sign-in completely broken (back to redirect flow)

### Fixed
- **Sign-in loop**: since 0.9.61 sign-in has had to use a full-page OAuth
  redirect, because GitHub Pages' COOP headers stop the Google Identity popup
  from handing its token back to the page. 0.9.74–0.9.89 reintroduced popup-based
  token requests (`trySilentDriveToken`, an every-tap re-auth listener, and the
  🔑 badge's `ensureDriveToken`), so signing in "worked" in the popup but the app
  never received the token, and every tap opened the sign-in screen again.
  All sign-in paths (badge, Maps menu, read-only bar, access dialog, folder
  picker, switch account) now use the redirect flow; the popup code and the
  every-tap listener are removed.
- Re-auth after the first sign-in skips the consent screen (no `prompt=consent`),
  so it's a quick bounce to Google and back.
- **Silent sign-in on open**: if your token has expired and you've signed in
  before, the app does one `prompt=none` redirect bounce on load (at most once per
  30 min per tab). If your Google session is alive you come back signed in with
  no UI; if not, Google returns an error quietly and the 🔑 badge pulses.
- After coming back signed in, maps with unsynced edits are pushed to Drive
  (previously only never-uploaded maps were).
- The periodic Drive poll keeps syncing (via the API key) while the token is
  expired, instead of stopping.

---

## [0.9.90] — Faster zoom on mobile (Leaflet)

### Changed
- **`markerZoomAnimation: false`**: Leaflet's default animates every marker
  individually on every frame of a zoom gesture — with 50+ places that's
  hundreds of per-frame DOM writes. With this off, the whole marker pane
  hides during the animation (one CSS change) and markers snap into position
  once the gesture ends. The tile scaling animation is still smooth; markers
  briefly disappear while pinching and reappear when you lift your fingers.
  Panning is unaffected (still uses one CSS translate on the whole pane).
- **`updateWhenZooming: false`** on the tile layer: stops the tile layer from
  requesting fresh tiles mid-gesture. Tiles stay at the previous level during
  the pinch and load the new level once the gesture completes, reducing
  mid-gesture network/render work.

---

## [0.9.89] — Fix: sign-in broken by racing token requests

### Fixed
- **Badge tap did nothing** (regression from 0.9.88): the on-tap re-auth listener
  fired on every click including the 🔑 badge tap. `prompt:"none"` fails
  immediately when the Google session is expired, sets `needsReAuth=true` again,
  and raced against the badge's own `ensureDriveToken` call. The on-tap listener
  now skips clicks on the badge itself so the badge can do its own sign-in flow
  uninterrupted.
- Restored `prompt:""` for the silent on-tap attempt — `prompt:"none"` is too
  strict and can fail even when the Google session is still active.

---

## [0.9.88] — Fix: eliminate all background sign-in prompts

### Fixed
- **Sign-in prompts during use**: two more paths were calling `requestAccessToken`
  from `setTimeout` callbacks (not user gestures), which can trigger FedCM
  account-picker UI on Android Chrome:
  - `scheduleTokenRefresh` fired 10 min before token expiry and called
    `requestAccessToken` from a timer. It now just sets the pulsing 🔑 badge
    2 min before expiry and waits.
  - `runAutoPush` (fires 12 s after a map edit) called `requestAccessToken`
    whenever the token had expired and `needsReAuth` hadn't been set yet. It
    now sets `needsReAuth=true` immediately and nudges instead.
- `trySilentDriveToken` (called only from the on-tap listener, a real gesture)
  now uses `prompt:"none"` — Chrome's truly-silent mode that never shows any UI.
  If the Google session is still active the token refreshes invisibly; if not,
  the badge stays pulsing until the user taps 🔑 to sign in explicitly.
- Clear `needsReAuth` on successful silent refresh so the badge stops pulsing.

**Net result**: `requestAccessToken` is now only ever called (a) when the user
taps anywhere on the page and `needsReAuth` is set (silent, no UI unless Google
session is gone), or (b) when the user explicitly taps the 🔑 badge.

---

## [0.9.87] — Fix: stop sign-in prompt on every page open

### Fixed
- **Sign-in prompt on page load**: at boot, when a Drive token had expired,
  `requestAccessToken` was called from inside a Promise callback (not a user
  gesture). Android Chrome's FedCM treats this as a non-gesture call and shows
  a bottom-sheet sign-in prompt every time the page is opened fresh. Now the
  boot path simply sets the pulsing 🔑 badge (`needsReAuth=true`) and waits;
  the existing on-tap re-auth listener handles the actual token request the next
  time the user taps anything — which IS a user gesture, so Chrome stays quiet.
- Also properly schedule the proactive token refresh (`scheduleTokenRefresh`)
  when a still-valid token is found at boot.

---

## [0.9.86] — Category legend shows emoji instead of color dot

### Changed
- **Category chips** (sidebar legend) now display the category emoji instead of a
  small color dot, making them easier to scan at a glance.

---

## [0.9.85] — Fix: category changes not saved to Drive

### Fixed
- **Category icon/name/color edits** were saved to localStorage but not marked
  `dirty`, so the next Drive sync would download the old version and overwrite the
  change. Added `markDirty()` to all four category operations: edit, add, merge,
  and delete. Changes now auto-push to Drive the same way place edits do.

## [0.9.84] — Stop sign-in prompts when switching back to the tab

### Fixed
- **Root cause identified**: `visibilitychange` and the Drive sync interval were
  both calling `requestAccessToken` directly — no user gesture. On Android Chrome
  115+, that triggers a FedCM bottom sheet ("Sign in as…") every time the tab is
  foregrounded with an expired token, which is what the user experienced as being
  "asked to sign in."
- **`visibilitychange`**: no longer calls `requestAccessToken`. When the token is
  expired on tab-foreground, sets `needsReAuth` and shows the pulsing badge instead.
  The on-tap listener (v0.9.83) handles re-auth silently on the next user tap.
- **Drive sync interval** (`pollDriveIfDue`): no longer tries to silently refresh
  the token from a timer. When expired, sets `needsReAuth` and skips that sync cycle.
  Sync resumes automatically after the next tap-triggered re-auth.
- **Auto-push** (`runAutoPush`): when `needsReAuth` is already set, skips directly
  to the nudge toast rather than making another `requestAccessToken` call that
  would also trigger FedCM.

The only places that now call `requestAccessToken` are: boot (page load, treated
as user-initiated navigation), `scheduleTokenRefresh` (fires before expiry while
the page is active and the token has not yet expired), and the on-tap re-auth
listener (genuine user gesture).

## [0.9.83] — Reduce hourly sign-in prompts on Android Chrome

### Changed
- **Proactive refresh window** extended from 10 → 15 minutes before token expiry, with
  an automatic second attempt 5 minutes later if the first fails — two chances to
  silently renew before the token actually expires.
- **On-tap re-auth**: when the token expires and the user next taps anything on the
  map (or anywhere on the page), `requestAccessToken` is retried immediately using
  that tap as the user gesture. On Android Chrome, a user gesture is required for
  the GIS popup mechanism; piggybacking on the natural next tap means auth usually
  completes silently with no visible prompt.
- **Sign-in badge pulses** when re-auth is needed (subtle opacity animation), so the
  badge is easy to spot when the automatic tap-triggered retry hasn't fired yet.
- **Nudge toast** simplified: shorter message pointing to the pulsing badge rather
  than requiring navigation through the ⋯ menu.

## [0.9.82] — Popup: collapsible hours and readable notes

### Changed
- **Hours grid** now shows only today's hours by default (day label + time, styled
  with the existing "today" teal highlight). A small "▾ Hours" button expands the
  full 7-day grid; clicking again collapses it back.
- **Notes (read-only)**: rendered in a card-style block with slightly larger text
  (14 px), comfortable padding, and a border — easier to read without scrolling a
  tiny textarea.
- **Notes (editable)**: textarea increased from 2 to 4 rows so short notes no
  longer require scrolling to read while editing.

## [0.9.81] — Re-auth when switching back to the page

### Fixed
- **On page-visible** (`visibilitychange`): if the Drive token expired while the
  page was suspended / frozen in the background (iOS kills and freezes tabs
  aggressively), a silent re-auth is now attempted immediately as the page
  becomes visible again — before the next sync poll runs. The sign-in badge
  updates to reflect the result. No auth gate shown.

---

## [0.9.80] — Stop hourly sign-in prompts; proactive token refresh

### Fixed
- **Hourly sign-in overlay**: the full-screen auth gate was shown at every page
  load whenever the OAuth token had expired and silent re-auth failed — even for
  users who already have a folder connected and just want to read maps. Now the
  gate only appears for initial setup (no folder configured yet); returning users
  see the sign-in badge instead and are prompted only when they actually need to
  push a change.
- **Root cause (iOS Safari)**: ITP (Intelligent Tracking Prevention) blocks
  third-party cookies, so `prompt:""` silent re-auth frequently fails on mobile
  Safari — that's why the gate kept appearing. The two fixes above address both
  the symptom and the frequency.

### Added
- **Proactive token refresh** (`scheduleTokenRefresh`): after any successful
  token acquisition, a timer fires 10 minutes before expiry and silently refreshes
  in the background. As long as the page is open and the Google session is active,
  the token never expires during a session. The timer chains itself on each
  successful refresh.

---

## [0.9.79] — Smooth heading cone interpolation

### Added
- **Smooth cone rotation**: the heading fan now interpolates toward the GPS
  heading each animation frame (exponential ease, ~12% of remaining delta per
  frame) instead of jumping on each `watchPosition` update (~1 Hz). The
  displayed angle glides smoothly to the new reading.
- Leaflet engine: DOM-mutates only the `<g transform>` attribute each frame —
  no icon swap, no marker re-creation, zero Leaflet API calls during animation.
- Google Maps engine: calls `setIcon` with an updated data URI each frame while
  animating; stops the loop once within 0.3° of target.
- Animation state (`meDisplayHeading`, `meTargetHeading`, `meAnimFrame`) is
  reset cleanly when switching map engines or when heading becomes unavailable.

---

## [0.9.78] — Bigger heading cone; fix version label

### Fixed
- **Version label** in the ⋯ menu was stuck showing "0.9.74" — `WANDERMARK_VERSION`
  constant was never updated past that; now correctly shows the current version.

### Changed
- **Heading cone** is 33% larger (80×80 px SVG, up from 60×60), making it easier
  to see while navigating on mobile.

---

## [0.9.77] — Fix location tracking and heading fan

### Fixed
- **`meSvgHtml` was never defined** — the function was called by `showMe` for the
  heading fan (v0.9.75) but its definition was missing. When a device reports a
  heading while moving, `showMe` would throw and silently stop location updates.
  Definition added.
- **`getCurrentPosition` error message** now says "Location permission denied —
  check Settings" when the browser returns `PERMISSION_DENIED` (error code 1),
  rather than the generic "Couldn't get your location", so iOS/Android users know
  where to look.
- Switched `getCurrentPosition` to `enableHighAccuracy:false` so the first fix
  arrives quickly from WiFi/cell, with the `watchPosition` doing the GPS refine.

### Changed
- Both `getCurrentPosition` and `watchPosition` callbacks now pass
  `heading: pos.coords.heading` through to `showMe`, completing the heading-fan
  feature properly.

---

## [0.9.76] — Smooth zoom: embedded labels instead of Leaflet tooltips

### Changed
- **Leaflet engine**: place-name labels are now embedded directly in the marker
  `divIcon` HTML as a `<span class="mk-lbl">` rather than bound as permanent
  Leaflet tooltips. Because the label is part of the marker element, it moves
  with the CSS transform Leaflet applies during zoom animation — zero JS runs
  per animation frame, eliminating the zoom jank caused by Leaflet repositioning
  each tooltip on every frame.
- Collision-detection logic (`updateLeafletLabelVisibility`) updated to read label
  elements via `querySelector('.mk-lbl')` instead of the tooltip API.
- Removed the now-unused `.leaflet-tooltip.place-label` / `::before` CSS rules.

---

## [0.9.75] — Heading fan on "you are here" dot

### Added
- **Direction-of-travel cone** on the "you are here" dot: a translucent blue 90°
  fan appears behind the dot while moving, pointing in the direction of travel —
  the same visual cue as Google Maps.
- Works in both Leaflet (OSM) and Google Maps engines via an inline SVG icon.
- Fan is hidden when the device is stationary or the browser can't determine
  heading (`heading` is `null` or `NaN` from the Geolocation API).
- Location marker updates efficiently via `setLatLng`/`setIcon` without
  recreating the marker on each position tick.

---

## [0.9.74] — Silent Drive re-auth (stay signed in across sessions)

### Fixed
- **Drive sign-in now persists across page loads and tab closes.** When the
  one-hour Google access token expires, `trySilentDriveToken` now actually
  calls Google Identity Services with `prompt:""` (no popup, no consent
  screen) to get a fresh token silently — as long as the browser still has
  an active Google session. Previously this function was a stub that
  immediately returned "failed", forcing a manual sign-in click every hour.

---

## [0.9.73] — Filter UX: clear button + Open now chip

### Added
- **✕ clear button** on the text filter input — appears when the field has text,
  one click empties it and re-renders.
- **"Open now" chip** always visible below the text filter — one click enables
  the hours filter set to the current time; clicking again turns it off.
  State stays in sync with the manual controls inside "More filters".

---

## [0.9.72] — Label collision avoidance

### Changed
- **Place name labels no longer overlap**: a greedy collision-detection pass runs
  after every pan or zoom and hides labels whose bounding boxes intersect an
  already-placed label. Only non-overlapping labels are shown, reducing noise on
  dense maps.
- Leaflet: recalculates on `moveend` (covers both pan and zoom end).
- Google Maps: recalculates on `idle` (fires after any pan/zoom animation
  settles, ensuring `OverlayView` projections are ready).

---

## [0.9.71] — Place name labels on the map

### Added
- **Place name labels** appear directly on map pins (like Google Maps) at zoom
  level 13 and above. Labels are hidden at lower zooms to avoid clutter.
- Works in both map engines: Leaflet uses permanent tooltips; Google Maps uses a
  custom `OverlayView` overlay per marker.
- Names longer than 22 characters are truncated with an ellipsis.

---

## [0.9.70] — Persistent text filter + no duplicate from search

### Changed
- **Text filter is now always visible** at the top of the sidebar, outside the
  collapsible "More filters" section. Previously it was hidden inside the collapsed
  Filter section and easy to miss.

### Fixed
- **Clicking an "✓ On this map" search result no longer adds a duplicate.** It now
  zooms to and opens the existing place on the map instead of calling `addPlace`.

---

## [0.9.69] — Category mapping UI for imports and merges

### Added
- **Category mapping step** on all import and merge paths (KML/KMZ and Wandermark
  JSON): when source category names don't match the destination map's categories, a
  "Map categories" modal appears before the merge/import confirmation.
- Each source category gets a dropdown to map it to an existing destination category
  or keep it as a new category ("+ Create new: …").
- **Fuzzy pre-fills** automatically suggest the most likely destination for common
  category names (e.g. "Restaurants" → Eat, "Bars" → Drinks, "Museums" → See,
  "Hotels" → Stay).
- Mapping is applied to all four paths: `importKMLText` (new map from KML/KMZ),
  `importWandermarkData` (new map from JSON), `mergeKMLText` (KML/KMZ into existing
  map), and `mergeWandermarkJSON` (JSON into existing map).
- Unmapped categories ("Create new") are still added as custom categories, preserving
  the existing behaviour when mapping is not needed.
- Mapping modal is skipped entirely when all source categories already match the
  destination by name.

---

## [0.9.68] — Fix map duplication from Drive sync

### Fixed
- **Deleting a local map no longer leaves an orphan Drive file**: the Drive file is
  now deleted alongside the local map (silently, best-effort). Previously, Drive
  sync would resurrect deleted maps on the next pull because the Drive file remained.
- **Auto-push of new maps no longer shows an unexpected "connect a folder" modal**:
  `publishNewMap` now only fires when a Drive folder is already configured, and uses
  the silent path so it never prompts. Maps created before Drive is set up are pushed
  the first time you explicitly save to Drive.

---

## [0.9.67] — Enrich from Google: guard against deleted categories

### Fixed
- **Places assigned to non-existent category after enrichment**: `applyDetails`
  now checks that the category ID returned by `autoCategoryGoogle` actually exists
  in the current map before assigning it. Previously, if the standard categories
  (Eat, Coffee, etc.) had been deleted from the map, enrichment would set
  `categoryId` to values like `"eat"` that matched no chip, causing those places
  to display as "Other" but not respond to the Other filter.

---

## [0.9.66] — Enrich from Google resets category filter on completion

### Fixed
- **Newly categorised places invisible after enrichment**: "Enrich from Google"
  now resets all category filters (`ui.activeCats = {}`) when it finishes. If any
  category chips were toggled off before enrichment ran, the places moved into
  those categories would appear missing. Now the full result is always visible.

---

## [0.9.65] — Enrich from Google now auto-categorizes places

### Fixed
- **Category never updated after enrichment**: `applyDetails` now copies the
  `categoryId` returned by `autoCategoryGoogle` onto the place when it is still
  `"other"`. Previously, `placeFromDetails` correctly mapped Google Places types to
  Wandermark categories but `applyDetails` never wrote it back, so every enriched
  place stayed in "Other" regardless of its type.

---

## [0.9.64] — Fix Enrich from Google: coordinates and city-scale search

### Fixed
- **Coordinates never updated after enrichment**: `applyDetails` now copies
  `lat`/`lng` from Google's response onto the place. Previously, `placeFromDetails`
  computed the real GPS coordinates from Google but `applyDetails` didn't write
  them back, so enriched places stayed at their original (e.g. city-centre) position
  forever.
- **200 m bias too tight for city-level imports**: `findPlaceFromQuery` now uses a
  50 km location bias for places with no street address (address field empty or just
  a city name), instead of the 200 m radius intended for already-precise pins. This
  allows Google's Places API to find places across the whole city rather than
  failing to match anything outside a tiny circle around the city centre.

---

## [0.9.63] — Merge also supports Wandermark JSON

### Added
- **Merge from Wandermark JSON**: the "Merge from KML / KMZ / JSON" option now also
  accepts `.json` Wandermark export files. Unlike a KML merge (name + coordinates
  only), a JSON merge preserves the full enriched place record — `placeId`, photo
  URL, hours, website, rating, genre, and tags — so already-enriched places arrive
  with all their data intact.
- Source categories are mapped to the current map's categories by name
  (case-insensitive), exactly as the KML path does.
- Duplicate detection is the same: match by `placeId` first, then by name +
  proximity (<100 m).

---

## [0.9.62] — Merge from KML / KMZ with duplicate detection

### Added
- **"Merge from KML / KMZ into this map"** in the ⋯ menu. Unlike the existing
  Import (which always creates a new map), Merge adds places directly into the
  currently active map.
- **Duplicate detection**: before merging, each incoming place is checked against
  the current map's places. A place is considered a duplicate if:
  - Both have matching non-empty `placeId` values, OR
  - Names match (case-insensitive) AND coordinates are within 100 m of each other.
- **Preview modal**: shows the total count, how many places are new, and how many
  are duplicates (with a collapsible list of duplicate names). The user confirms
  before anything is added — Cancel leaves the map untouched.
- **Category mapping**: incoming KML folder names are mapped to existing categories
  by name (case-insensitive). New folders become new categories only on confirm.

---

## [0.9.61] — OAuth redirect flow replaces GIS popup (fixes sign-in on GitHub Pages)

### Fixed
- Google sign-in now uses a standard OAuth2 implicit redirect instead of the GIS
  popup flow. GitHub Pages serves pages with COOP (`Cross-Origin-Opener-Policy`)
  security headers that block the GIS popup from sending the access token back to
  the parent window, so the sign-in callback never fired. The redirect flow
  navigates to Google's OAuth page and back, bypassing the popup entirely.
- Simplified silent token refresh (`trySilentDriveToken`): removed the GIS
  `prompt:none` popup attempt, which was already failing silently in the same way
  (visible in the console as "Failed to open popup window"). The function now just
  checks the stored token's expiry, which is sufficient.
- After returning from OAuth redirect, boot detects the fresh token and jumps
  directly to folder connection (auto-detect or step-2 UI) rather than showing the
  sign-in screen again.

## [0.9.60] — Two-step auth gate with auto-detect and paste-link fallback

### Fixed
- The "Welcome to Wandermark" auth gate could get permanently stuck if Google's
  visual folder picker failed silently (e.g. if the Google Picker API wasn't
  enabled on the GCP project, or the API key was blocked). The gate now has two
  steps: sign-in (unchanged), then folder connection.
- After signing in, Wandermark first searches Drive for an existing folder named
  "Wandermark" and auto-connects if exactly one is found (no picker needed).
- If no folder is auto-detected, the gate shows two options: "Browse & pick a
  folder" (the visual picker, unchanged) and "Paste a Drive folder link" (a URL
  input that extracts the folder ID from any Drive folder URL and connects
  directly — useful when the visual picker is unavailable).
- `showAuthGate()` now resets to step-1 when shown again (e.g. after a token
  expiry, it goes back to the sign-in button rather than getting stuck on step-2).

## [0.9.59] — Popup photos now use background-image (silent failure) + proactive refresh

### Fixed
- Popup photos are now rendered as a CSS `background-image` div (the
  same technique as the list-view thumbnail) rather than an `<img>` tag.
  CSS `background-image` fails completely silently when a URL is broken or
  expired — no broken-image X icon. This fixes the crossed-out photos on
  shared maps where the stored Google Places photo URLs had expired.
- In Google Maps mode, each popup open now also proactively fetches a
  fresh photo URL from Places API (single `fields:["photos"]` request),
  so the photo slot fills in with a working image even if the stored URL
  is stale.

## [0.9.58] — (superseded by 0.9.59)

## [0.9.57] — Live-tracking location dot

### Changed
- The "you are here" dot now follows your live position via
  `navigator.geolocation.watchPosition`, instead of being fixed at the
  spot you were in when it first appeared. Started both when you tap the
  locate button and on load.
- The on-load location dot no longer requires the Permissions API to
  report `"granted"` first (many browsers default sites to "ask every
  time", which made the dot never appear automatically). It now just
  starts watching on load — the browser still shows its normal one-time
  permission prompt if needed.

## [0.9.56] — Unified, searchable category icon picker

### Changed
- The category icon pickers (Categories ▸ Add a category, and Edit category)
  now use the same searchable picker as the per-place icon picker: type to
  search emoji by name (e.g. "torii", "ramen", "shrine"), or paste any emoji
  directly, with a scrollable grid of results.
- Factored the picker UI into a shared `buildIconPicker()` helper, used by
  both `makePopupNode` (per-place icon) and `categoryModal()` /
  `editCategoryModal()` (category icon). The "✨ Automatic" option remains
  place-only, since categories always have an explicit icon.

## [0.9.55] — Quick map/directions buttons at the top of place popups

### Added
- Place popups now have two small round icon buttons next to the category
  badge, at the top of the popup: 🗺️ opens the place in Google Maps, and
  🧭 opens turn-by-turn directions from your current location (via Google
  Maps' directions URL, which defaults to your current location as the
  origin). Both work the same in read-only ("view this map") popups too.

### Removed
- The "↗ Google Maps" button at the bottom of the popup — it required
  scrolling past hours/notes/tags to reach; the new top icons replace it.

## [0.9.54] — "My location" zooms in, shown automatically when permitted

### Changed
- The 📍 "My location" button now zooms in to a set level (16) if the
  map is currently zoomed out further than that, matching the behavior
  of Google Maps' own locate button. If you're already zoomed in closer
  than that, your zoom level is left alone.

### Added
- The "you are here" dot now appears automatically on load (without
  panning or zooming) if you've previously granted location permission —
  no need to tap the locate button first. If permission hasn't been
  decided yet, nothing is requested automatically (no surprise prompt);
  tapping the button still asks as before.

## [0.9.53] — Fix kanji search-to-add requiring 3+ characters

### Fixed
- **Found the actual cause of 永吉 (and other short kanji place names)
  not appearing in "search to add"**: the search box ignored any query
  shorter than 3 characters, so a 2-character kanji name never even
  triggered a search. 2-character kanji place names are common and
  often fully specific in Japanese (unlike 2-letter Latin queries).
  Queries containing kana/kanji now only need 1 character before
  searching. The earlier `language:"ja"` override (0.9.47) and merged
  text-search (0.9.46) were both correct but never got a chance to run
  for this query.

## [0.9.52] — Fix duplicate emoji in icon search results

### Fixed
- The icon picker's name search could show the same emoji twice (e.g.
  searching "lev" showed 🕴 "man in suit levitating" twice) when the
  generated Unicode-name table and the travel-synonym list pointed to
  the same emoji with and without a variation selector (️). Results are
  now deduped ignoring that selector.

## [0.9.51] — Fix mobile header overflow when signed out

### Fixed
- On phones, the "🔑 Sign in to Google" badge (shown only when signed
  out) was sharing the header's first row with the map-name button and
  ⋯ menu, overflowing it and pushing the layout from 0.9.45's mobile
  header fix out of place. The badge now gets its own full-width row.

## [0.9.50] — Icon search against official Unicode emoji names

### Changed
- The icon picker's name search is now backed by a generated table of the
  official Unicode character names (~1,850 entries, covering the main
  emoji blocks), so far more searches find a match — e.g. "lev" finds
  🕴 (MAN IN BUSINESS SUIT LEVITATING), "run" finds 🏃 (RUNNER). A smaller
  set of everyday/travel synonyms (ramen, onigiri, matcha, etc., which
  aren't official Unicode names) is layered on top. Results are capped
  at 60 matches.

## [0.9.49] — More emoji names for icon search

### Added
- Expanded the icon picker's name→emoji lookup with more activity, people,
  and weather terms (e.g. "run"/"running", "levitating man", "climbing",
  "cycling", "selfie", "rain", "shrug") so more searches by name find a
  match instead of falling back to the default quick-pick grid.

## [0.9.48] — Emoji name search, fix double-tap dialog popup

### Added
- The icon picker's emoji text field now also matches by emoji name (e.g.
  typing "owl" or "sushi" filters the quick-pick grid to matching emoji),
  using a new curated name→emoji lookup. Pasting an actual emoji still
  works as before.

### Fixed
- On Google Maps, double-tapping to zoom no longer also pops up the
  "add place"/place-info dialog. The pending tap-to-add dialog (debounced
  300ms to distinguish a single tap from the first half of a double-tap)
  is now also cancelled by any map pan or zoom started within that window
  — not just a recognized `dblclick` — since some double-tap gestures are
  reported as a pan rather than a `dblclick` event. Same fix applied to
  the OpenStreetMap/Leaflet engine for consistency.

## [0.9.47] — Free-text emoji icon, Japanese-aware Google search

### Added
- The per-place icon picker now has a text field for typing or pasting any
  Unicode emoji, in addition to the curated quick-pick list below it.

### Fixed
- Google search-to-add requests (`AutocompleteService` and `textSearch`)
  now set `language:"ja"` for the request when the query itself contains
  Japanese kana/kanji, overriding the page's overall display language for
  that search. The page-level language (set once at load from
  `appSettings.lang` or the browser default) could otherwise cause Places
  matching to rank or omit a kanji-named place even though it exists.

## [0.9.46] — Always-merged Google search, collapsible icon picker

### Fixed
- Google search-to-add (`GoogleEngine.suggest`) now always queries
  `PlacesService.textSearch` alongside `AutocompleteService` and merges the
  results (deduped by `place_id`), instead of only falling back to text
  search when autocomplete returned nothing. Autocomplete almost always
  returns *some* predictions, so the previous fallback rarely triggered —
  this ensures an exact-name text-search hit (e.g. a place's kanji name)
  isn't dropped just because autocomplete returned other results first.

### Changed
- The per-place icon picker in the place popup (added in 0.9.43) is no
  longer always expanded — it's now a small button next to the category
  dropdown showing the current icon, which opens the icon grid on tap.

## [0.9.45] — Mobile header fix, Google search fallback, "already on map" hint

### Fixed
- Mobile header: the "Wandermark" title text shared the first row with the
  map-name button, leaving no room for it and pushing the ⋯ menu and then
  the search bar each onto their own row. The title text is now hidden on
  small screens (just the 🧭 glyph remains), so the map name and ⋯ menu fit
  on one row again.
- Google "search to add" (`GoogleEngine.suggest`) now falls back to
  `PlacesService.textSearch` when `AutocompleteService` returns no
  predictions. Autocomplete is tuned for as-you-type predictions and can
  miss exact-name matches (reported: searching a place's kanji name found
  nothing, but its hiragana reading did) that the regular Maps search box
  finds.

### Added
- Search-to-add results that match a place already on the active map are
  now flagged with a "✓ On this map" badge (matched by Google `placeId`, or
  by coordinates for OSM results) to reduce accidental duplicates.

## [0.9.44] — Fix lost edits on backgrounded/closed tabs

### Fixed
- `save()` debounced writes to storage by 300ms. If the tab was hidden or
  closed within that window (e.g. switching apps right after adding a place
  on mobile), the edit was never written and appeared lost on next launch.
  The pending write is now flushed immediately on `visibilitychange`
  (hidden) and `pagehide`.
- Similarly, a dirty map's auto-push to Drive waited up to 12s before
  starting. That pending push is now also kicked off immediately when the
  tab is hidden/closed, instead of potentially never running.

## [0.9.43] — Live default categories, per-place icons

### Changed
- **Built-in categories (Eat, Coffee, Bakery, Drinks, Stay, See, Shop,
  Other) are no longer frozen into each map at creation time.** A map's
  "Eat" category now keeps tracking the app's current default name,
  icon, and color — so a future change to the defaults (like 0.9.42's
  🍴 swap) reaches every map that hasn't customized that category.
  As soon as you edit a category via ⋯ → Categories → tap it → Save,
  that category's name/icon/color are frozen to your choices for that
  map and stop tracking future default changes. Custom categories you've
  added are unaffected either way.
  - Maps saved before this version have no record of which built-in
    categories were customized, so they're treated as not-yet-customized
    and will pick up live defaults until edited.

### Added
- **Per-place icons.** Each place's popup now has an "Icon" picker
  (below the category dropdown) with an "✨ Automatic" option plus a set
  of more specific icons (🍕 🍣 🍜 🍔 🌮 🍰 🍷 🥩 🦞 etc.). "Automatic"
  uses a more specific icon based on the place's genre when known (e.g.
  🍕 for a pizza restaurant, 🍣 for sushi) — set when looking up a place
  via Google — and otherwise falls back to the category's icon. Picking
  an icon overrides this for that place on the map marker and in the
  sidebar list.

## [0.9.42] — Don't eat the first tap of a double-tap, generic "Eat" icon

### Fixed
- **Tapping the map to drop a pin (or the new "add this POI" popup)
  fired immediately on the first tap**, which on mobile interrupted the
  standard double-tap(-and-hold-drag) zoom gesture before it could
  register — every attempt to zoom that way dropped a pin/POI dialog
  instead. Map clicks now wait ~300ms; if a second tap/click (the start
  of a double-tap) arrives in that window, the pin/POI dialog is
  cancelled and the map's own double-tap zoom handles it.

### Changed
- **Default "Eat" category icon is now 🍴** (fork and knife) instead of
  🍜 (ramen), for new maps. 🍴 is also now in the icon picker for
  existing categories — open ⋯ → Categories → tap "Eat" → pick a new
  icon to update an existing map.

## [0.9.41] — POI "add" popup matches the normal place popup

### Changed
- **The "add this place" popup for Google Maps POIs (0.9.40) now reuses
  the same popup layout as an existing place** — photo, category badge,
  rating/price, address, hours grid, and website/Tabelog/Instagram links —
  with editable category, notes, and tags fields, and a single "＋ Add"
  button. Previously it was a separate bare modal with just a category
  dropdown.

## [0.9.40] — Tapping a Google Maps POI offers to add it, not a blank pin

### Changed
- **Clicking a labeled point of interest on Google Maps** (a restaurant,
  shop, landmark, etc.) now looks up that place's details — name,
  address, hours, rating, and a guessed category — and shows an "＋ Add
  to map" dialog for it, the same data you'd get by searching for it.
  Previously every map click, including taps on POIs, dropped a generic
  "Drop a pin" with no name or details.
- Clicking empty map area (no POI under the tap) still opens the plain
  "Drop a pin" dialog as before.

## [0.9.39] — Lock down category editing in view-only mode

### Fixed
- **Categories could still be added/renamed/recolored/merged/deleted while
  viewing a shared map read-only.** The "＋ New category" button is now
  hidden, and the Categories dialog opens in a view-only list (no add
  form, no "Edit ›" links) when `ui.readOnly` is set.

## [0.9.38] — Maps always need a place to live

### Changed
- **"Local only" maps are no longer a thing.** A map should always have a
  place it's saved to (your Drive folder) or, for view-only links, a place
  it's read from. If you arrive without a `?map=` link and you're not
  signed in to Google with a Drive folder connected, a full-screen "Welcome
  to Wandermark" gate now asks you to sign in and pick/create a folder
  before you can create or edit any map.
- Opening a shared map link (`?map=...`) is unaffected — it still opens
  view-only without requiring sign-in.
- Any maps that were already saved locally before this change get
  automatically pushed to your Drive folder the moment one is connected
  (`publishAllUnpublished`), so nothing is lost.

## [0.9.37] — Don't attempt silent re-auth on devices that never signed in

### Fixed
- **On boot, a window could briefly flash open and close on mobile**,
  even while signed out. This was Wandermark trying a silent Google
  re-auth (`prompt:"none"`) on every boot if Drive was configured —
  Google Identity Services implements that "silent" check with a
  popup/tab on some mobile browsers. Now skipped entirely on devices that
  have never signed in to Drive, since there's no session to refresh.
  Devices that have signed in before are unaffected.

---

## [0.9.36] — Maps always have a place to live

### Added
- **"Connect a Drive folder" dialog**: if you create a new map (or
  duplicate/import one) and no Drive folder is connected yet, Wandermark
  now asks you to pick one immediately, then pushes the new map (and any
  other unpublished maps you own) there right away — instead of silently
  leaving it as a browser-only map with just a toast you could miss.
- **"Heads up" nudge for orphaned edits**: if a map somehow has unsaved
  changes but still isn't connected to Drive, you'll get a toast (at most
  once every 10 minutes) pointing you at 🗂️ Map ▾ to connect a folder.

### Philosophy
- Wandermark maps are meant to be available anywhere and shareable — a
  map that only exists in one browser's local storage is treated as a gap
  to close, not a normal state. View-only "Shared with you" maps are
  unaffected; they already read from someone else's Drive file.

---

## [0.9.35] — Drop the redundant "Update on Drive" button

### Changed
- **Removed "⤴ Update on Drive"** for maps that are already published to
  Drive and have no unsaved changes — there was nothing for it to push.
  "⤴ Publish to Drive" (for new/unpublished maps) and "⤴ Push edits" (for
  maps with pending changes) are unchanged; edits to published maps still
  auto-push to Drive ~12s after you make them.

---

## [0.9.34] — Map type and a proper rename dialog

### Added
- **"Rename" (in the "Your maps" list) now opens a dialog** instead of a
  bare browser `prompt()`, and it also lets you set the map's **type**:
  🧳 Personal or ⭐ Curated.

### Changed
- **Personal maps now show a 🧳 suitcase icon** (next to the map name and
  in "Your maps") instead of 🗂️, which read more like a Drive/folder
  status indicator than "this is your map". Curated maps still show ⭐.

---

## [0.9.33] — The actual ghost circle, take two

### Fixed
- **The "second circle" overlapping "My location" on Google Maps** was
  Google's unified "camera control" — a circular pan/zoom/rotate widget
  that Google Maps adds separately from (and in addition to) the legacy
  zoom/rotate controls, and which defaults to the bottom-right regardless
  of `zoomControlOptions`/`rotateControlOptions`. Disabled it with
  `cameraControl:false`.

---

## [0.9.32] — Mobile header layout, sign-in box, and the real ghost-circle fix

### Changed
- **Map name button** (top of page) no longer truncates with `…` on
  mobile — it now shares a row with the ⋯ menu and wraps onto a second
  line for long names.
- **"Switch account" / "Sign out"** buttons in the Drive sign-in box now
  sit together on their own row below the "Signed in as…" text, instead
  of one wrapping awkwardly below the other on narrow screens.
- **Removed the 🗺️ Map / ▦ Table tab toggle from the header.** Map is
  now the only view shown by default; switch to the spreadsheet via
  ⋯ → "Spreadsheet view" (still has its own "✕ Back to map" button).

### Fixed
- **The actual "second circle" overlapping "My location"** turned out to
  be Leaflet's attribution control — on narrow screens it collapses to a
  small circular "i" toggle, anchored bottom-right by default, right on
  top of our button. Moved Leaflet's attribution control to the
  bottom-left (Google Maps' zoom/rotate controls were already moved
  there in 0.9.31).

---

## [0.9.31] — Map ownership on new devices, account info, control overlap

### Fixed
- **Your own maps no longer show up under "Shared with you" on a device
  where they were pulled down via Drive sync** (e.g. signing in on
  mobile after a map was created/published on desktop). New maps added
  during a sync now check Drive's `owners(me)` field to determine
  whether you own the file; already-synced maps that were
  misclassified are corrected on the next sync too.
- **The "second circle" next to the "My location" button was Google
  Maps' own zoom/rotate control**, which defaults to the bottom-right
  corner — directly under our button. It's now anchored bottom-left
  instead, so the two no longer overlap. (The `filter:drop-shadow`
  change from 0.9.30 is harmless but wasn't the actual fix.)

### Added
- **The Drive sign-in box now shows who you're signed in as** (email or
  name, via Drive's `about` endpoint), with **"Switch account"** and
  **"Sign out"** buttons — previously it just said "Signed in to
  Google" with no way to change or clear the session short of clearing
  site data.

---

## [0.9.30] — Map name layout + another ghost-circle attempt

### Changed
- **"Your maps" list:** the map name now always sits on its own line
  above its action buttons (Rename/Duplicate/Delete/etc.), instead of
  being squeezed into the remaining horizontal space to their left on
  narrow screens.

### Fixed
- Another attempt at the faint duplicate "ghost" circle next to the "My
  location" button, which 0.9.28's `transform:translateZ(0)` didn't
  resolve (still present on Android and Windows Chrome). Switched the
  button's shadow from `box-shadow` to `filter:drop-shadow(...)`, which
  follows the rendered alpha shape rather than a separate rounded-rect
  geometry and shouldn't suffer the same subpixel mismatch.

---

## [0.9.29] — Longer-lived Google Drive sign-in

### Changed
- The cached Google Drive access token now lives in `localStorage`
  instead of `sessionStorage`, so signing in once carries over across
  browser/tab restarts (not just page refreshes within the same tab).
  It's still a real OAuth access token, so it still expires after about
  an hour either way.
- On boot, if there's no valid cached token but Drive is configured,
  Wandermark now tries a silent (no-popup) re-auth via Google Identity
  Services first. If that succeeds you're signed back in with no action;
  if it fails (e.g. no active Google session, or third-party cookies
  blocked), the "🔑 Sign in to Google" badge appears as before.

---

## [0.9.28] — Attempt fix for ghost circle next to "My location" button

### Fixed
- On Chrome/Windows (commonly with display scaling other than 100%), a
  faint duplicate circle outline could appear offset next to the "My
  location" button — likely a subpixel rendering artifact from
  `box-shadow` + `border-radius:50%` on an absolutely positioned element.
  Forced the button onto its own compositor layer with
  `transform:translateZ(0)`, which typically resolves this class of
  Chrome rendering glitch.

---

## [0.9.27] — Replace "My location" icon with inline SVG

### Fixed
- The ⌖ Unicode glyph used for the "My location" button rendered with
  extra/offset strokes on some Android fonts, looking like a duplicate
  circle or broken shadow next to the button. Replaced with a small
  inline SVG crosshair icon for consistent rendering everywhere.

---

## [0.9.26] — Wrap long map names in "Your maps"

### Fixed
- On narrow screens (e.g. Android Chrome), map names in the "Your maps"
  list were truncated with `…` because there wasn't enough horizontal
  room next to the action buttons. Names now wrap onto additional lines
  instead of being cut off.

---

## [0.9.25] — Fix "My location" button cut off on mobile Chrome

### Fixed
- The ⌖ "My location" button was anchored to `bottom: 24px` of an `#app`
  shell sized with `100vh`. On mobile Chrome, `100vh` is taller than the
  visible viewport when the address bar/bottom toolbar are showing, so the
  button could render below the fold and be inaccessible. The app shell now
  uses `100dvh` (with a `100vh` fallback), and the button additionally
  insets by `env(safe-area-inset-bottom)` for devices with a home indicator.

---

## [0.9.24] — "My location" button

### Added
- New ⌖ "My location" button at the bottom-right of the map. Tapping it
  asks for your browser/device location, drops a Google-Maps-style blue
  dot at your position, and pans the map there — so you can see where
  places are relative to you on mobile. Works in both OpenStreetMap and
  Google Maps modes, and the dot persists across map refreshes and engine
  switches.

---

## [0.9.23] — Fix "Enrich from Google" crash on findPlaceFromQuery

### Fixed
- Every lookup for a place without a `placeId` threw `Uncaught
  InvalidValueError: in property locationBias: ...` and was skipped. The
  Maps JS API's `findPlaceFromQuery` requires `locationBias` as a `Circle`
  object (`{center:{lat,lng},radius}`), not the web-service
  `"circle:radius@lat,lng"` string format used by `enrichFromGoogle`.

---

## [0.9.22] — Enrich from Google: diagnostic logging

### Added
- "✨ Enrich from Google" now logs the Places API status code to the console
  (`[enrich] ...`) for any lookup that doesn't return `OK`, to help diagnose
  why places aren't being found/updated.

---

## [0.9.21] — Enrich from Google: don't hang on blocked requests

### Fixed
- "✨ Enrich from Google" could hang indefinitely (no toast, no update) if a
  single Places API request was silently dropped — e.g. by an ad blocker or
  privacy extension. Each lookup now has an 8s timeout and falls through to
  the next place if it doesn't respond. Progress toasts now appear every 10
  places so it's clear it's working.

---

## [0.9.20] — Enrich from Google

### Added
- **"✨ Enrich from Google" (⋯ menu, Google Maps mode).** A one-time pass over
  every place on the map that fills in (without overwriting existing data):
  - Photo and Google Maps link
  - A coarse genre badge (e.g. "Italian", "Cocktail bar", "Café")
  - Star rating and price level ($–$$$$)
  - Hours, website, and address for places that don't have them yet

  Places that already have a Google place ID are refreshed directly; places
  imported without one (e.g. from CSV/curated lists) are matched by name +
  address via a "Find Place" lookup first. Results are saved into the map
  data, so it's a one-time cost for the map owner, not per-viewer.
- Genre, star rating, and price level now show in the place list and in the
  map popup for any place that has them.

---

## [0.9.19] — Share link fixes + collaborator management

### Added
- **Collaborator management.** New "👥 Manage access" button in the share
  modal and a "👥 Share" button on each of your Drive-published maps in the
  maps list. Opens an "Access" modal showing:
  - The share link with a copy button
  - A toggle for "Anyone with the link can view" (creates/removes the Drive
    `anyone → reader` permission, no sign-in required to view)
  - Current collaborators (name, email, role) with a Remove button
  - "Add person" form: enter any Google email, pick Editor or Viewer, hit Add
  Changes sync immediately to the Drive file's permissions.

### Changed
- **Single share link instead of two.** The old `?view=<id>` (always read-only)
  and `?map=<id>` (editable after sign-in) links have been merged into one:
  `?map=<id>`. Access level is determined by whether the recipient is signed in
  and has Drive write access. Old `?view=` links from v0.9.18 still open
  correctly (treated as `?map=` links going forward).

### Fixed
- **Empty "My map" no longer appears** when opening a shared link in a fresh
  browser session. The default placeholder map created at boot is removed as
  soon as the linked map loads.
- **Opening the same link twice no longer creates duplicates.** If a map with
  the same Drive file ID is already in the map list, it's updated in place
  rather than added as a second entry.

---

## [0.9.18] — Link-based map sharing

### Added
- **Share links for public and collaborative access.** The "Share this map
  (code)" modal (`⋯` menu → Share) now shows two copyable URLs when the
  active map has been published to Drive:

  - **Public link** (`?view=<driveFileId>`) — view-only, no sign-in needed.
    Set the Drive file's sharing to "Anyone with the link → Viewer" and
    anyone can open the map and explore it. Editing controls (Save/Delete
    in place popups, search to add places) are hidden.
  - **Collaborative link** (`?map=<driveFileId>`) — opens in view-only mode
    for anyone not signed in, but shows a "Sign in to edit" bar at the top.
    After signing in, the full editing UI unlocks. You must share the Drive
    file with specific people as Editor for them to save changes.

  If the map hasn't been published to Drive yet, the share modal shows a
  hint to publish first.

- **URL param routing.** Opening `wandermark.html?view=<id>` or
  `?map=<id>` fetches the Drive file at boot and shows it as the active
  map. The link can be opened by anyone — they don't need to have ever
  used Wandermark before.

- **`index.html` redirect now preserves query parameters**, so short links
  like `kabigone.github.io/Wandermark/?view=<id>` (without `wandermark.html`)
  also work correctly.

---

## [0.9.17] — Make sidebar always accessible regardless of browser mode

### Fixed
- **The ☰ sidebar toggle and the sidebar itself were inaccessible on some
  phones regardless of how the CSS media queries were tuned.** The entire
  "show the toggle / make the sidebar off-canvas" mechanism was conditional
  on a CSS media query matching. On some devices (e.g., "Request Desktop
  Site" mode in Chrome Android, unusual browser configurations, WebViews
  with non-standard viewport or pointer reporting) no combination of
  `max-width` and `pointer: coarse` was reliably matching.

  The fix removes the dependency on media queries for the two critical
  behaviors:
  1. **The ☰ toggle is now always visible** — `display:inline-flex` in the
     base CSS, no media query required.
  2. **The sidebar is now always off-canvas** — `position:absolute` +
     `transform:translateX(-104%)` in the base CSS (moved out of the media
     query). It slides in/out the same way at every viewport width.

  On a non-touch desktop (mouse/keyboard), the sidebar opens automatically
  on boot so the experience is identical to before. On any touch device —
  phone or tablet, narrow or wide, normal or "Request Desktop Site" — the
  sidebar starts closed and ☰ always opens it.

---

## [0.9.16] — Fix sidebar toggle disappearing with "Request Desktop Site"

### Fixed
- **The ☰ sidebar toggle (and mobile layout) vanished when Chrome Android's
  "Request Desktop Site" was enabled.** The mobile layout was gated purely on
  viewport width (`max-width: 820px`). "Request Desktop Site" tells Chrome to
  report a ~980 px desktop viewport, which is wider than 820 px — so the
  mobile media query never fired, `.mobile-toggle` stayed `display: none`,
  and the ☰ button was completely gone (invisible and non-tappable). The
  sidebar still existed in the DOM but only as a 344 px desktop side-panel
  scaled down to ~145 px physical pixels — completely impractical.

  The media query now also matches any touch-only device
  (`(hover: none) and (pointer: coarse)`), which remains true on a phone
  regardless of the desktop-site flag. Any phone or tablet — whether or not
  "Request Desktop Site" is on — now always gets the proper off-canvas drawer
  layout with a working ☰ toggle.

---

## [0.9.15] — Fix the squished mobile search bar

### Fixed
- **The search bar could shrink down to an unusable bare icon on phones.**
  In the header, the search box sat in the same flex row as the map-name
  button and the "🔑 Sign in to Google" badge. At very common phone widths
  (roughly 360-430px — most current Android and iPhone models), the row just
  barely fit without wrapping, so the search box — the only flexible item —
  got squeezed down to almost nothing instead of wrapping to its own line.
  It now always gets its own full-width row on phones, so it's reliably
  visible and tappable regardless of how long the active map's name or the
  sign-in badge happen to be.

---

## [0.9.14] — Maps are organized by ownership now, not by where they live

### Changed
- **Merged "My maps" and "☁️ Shared from Drive" into "Your maps" / "Shared with
  you"** — the same ownership model Google My Maps uses. The old idea of a map
  living only in your browser until you remembered to "Publish" it is gone:
  every map you create now publishes to your connected Drive folder right
  away (and shows up immediately under "Your maps" with its ☁️/Drive status),
  and any older map that was still sitting locally gets swept up to Drive the
  moment you connect a folder. "Yours" is always fully editable — rename,
  duplicate, delete, like before; "shared with you" stays editable only if its
  owner gave your account Drive edit access, exactly as collaborative editing
  already worked.
- The 🗂️ map-button badge and the ⭐ "curated/imported" cue now reflect
  ownership rather than publish status, so duplicating one of your own already-
  published maps correctly says "Duplicated" (not "Copied to your maps"), and
  renaming an owned map now pushes the new name to Drive instead of going
  stale until some unrelated edit syncs it.

---

## [0.9.13] — See whose folder you've connected to

### Added
- **The "Connected to ___" confirmation now names the folder's owner** when
  it isn't you — e.g. "Connected to Wandermark — shared by Alex" instead of
  just "Connected to Wandermark." When a friend shares their Wandermark
  folder with you and you land on it (whether auto-detected or hand-picked),
  you immediately know it's *theirs* and that you're in the right place,
  rather than wondering whether you've actually found the shared folder or
  just something of your own with a similar name. (Best-effort: quietly
  omitted if the lookup fails, or you connected without signing in.)

---

## [0.9.12] — Background sync survives a long session

### Fixed
- **Quiet Drive updates could go stale mid-session.** The background pull
  (the thing that shows collaborators' new places without you refreshing)
  reads the folder using your signed-in Google account when you're connected
  — but if your ~hour-long token quietly expired while the tab stayed open,
  it silently fell back to the public API key, which can't see a **privately
  shared** folder. Updates would then stop appearing — looking like "spotty"
  sync — until you noticed the 🔑 Sign in badge and reconnected by hand. Now
  the periodic check refreshes an expired-but-known token silently first (the
  same no-popup trick auto-push already relies on), so a long session keeps
  pulling fresh data without you having to do anything.

---

## [0.9.11] — Sign-in sticks, and folder pick is automatic

### Changed
- **Sign-in now survives refreshes and tab switches.** The OAuth access token
  used to live only in a JS variable, so any reload wiped it and brought back
  the sign-in prompt — even though the token itself was still valid for ~an
  hour. It's now mirrored to `sessionStorage` and restored on launch, so you
  only have to sign in again when the token actually expires (or you close the
  tab), not on every refresh. (Note: this is `sessionStorage`, not
  `localStorage` — it's scoped to the browser tab/session on purpose, since an
  access token is a short-lived credential that shouldn't outlive it.)
- **Folder selection is now automatic when it can be.** Right after you sign
  in, Wandermark looks for a Drive folder whose name contains "wandermark"
  (owned by you or shared with you) and connects to it straight away — no
  picker, no clicking around. The picker only appears if it finds none or more
  than one candidate, so you can point it at the right one by hand.

---

## [0.9.10] — Read access for privately-shared folders

### Added
- **Drive sync now works with folders shared privately with specific people**,
  not only ones shared "Anyone with the link." When you're signed in, listing
  the folder and downloading its map files (`driveListFolder`/`driveFetchFile`)
  now authenticate as **you** (your OAuth token) instead of relying solely on
  the embedded public API key — falling back to the API key automatically when
  you're signed out, so public-folder sync keeps working exactly as before.

### Why this matters
- This unlocks a better sharing model for privacy-conscious owners: share your
  folder directly with named friends' Google accounts (Viewer, or Editor to
  let them edit too) instead of "Anyone with the link." That keeps the folder
  out of public reach **and** — as a bonus — makes it actually show up in their
  📁 folder picker, since Drive only surfaces folders that were explicitly
  shared with an account in "Shared with me" / browsing views.
- Friendlier error message when a folder genuinely isn't accessible: it now
  tells you whether to double-check the link (public-folder path) or to sign in
  with the account the folder was shared with (private-folder path).

---

## [0.9.9] — Reverted: silent sign-in on launch

### Changed
- **Backed out the 0.9.8 "try silent re-auth on launch" change.** In practice,
  for an OAuth app still in Google's **"testing"** publishing status with the
  restricted full-`drive` scope, the silent (`prompt:"none"`) flow doesn't
  succeed quietly — Google flashes its **own** brief error popup ("you don't
  have access / you're not a test user") on every page load before failing,
  which is more disruptive than just showing the **🔑 Sign in to Google** badge
  and letting you click it (the manual `consent` flow reliably works because it
  lets you pick the right account). One click to reconnect remains the way to
  go until the OAuth app is verified — at which point silent re-auth should
  behave better and this could be revisited.

---

## [0.9.8] — Sign-in sticks across reloads

### Changed
- **No more re-clicking "Sign in to Google" on every reload.** A Drive OAuth
  token only ever lived in memory, so a page refresh always showed the sign-in
  badge/button again — even though Google itself remembered you. On launch,
  Wandermark now tries a **silent** re-authentication (no popup; the same
  no-prompt flow auto-push already used for stale tokens) if you've connected
  before, so returning with an active Google session just works, and the badge
  only appears when you genuinely need to act.

---

## [0.9.7] — Picker "developer key is invalid" fix

### Fixed
- The new folder picker (introduced in 0.9.6) could fail with **"There was an
  error! The API developer key is invalid"**. It now also passes a **Drive App
  ID** — derived from the OAuth Client ID's project number — alongside the
  developer key, matching Google's own sample wiring for `PickerBuilder`. If
  the picker still errors (e.g. the Cloud project doesn't have the **Google
  Picker API** enabled, or the API key's restrictions don't allow it), you now
  get a clear toast naming the fix instead of a silent dead end — and "Advanced:
  Drive connection settings" still has the manual paste-a-link fallback.

---

## [0.9.6] — "Your maps" is the front door for shared maps

### Changed
- **Sign-in and folder setup moved to 🗂️ Map ▾ ("Your maps")**, since that's
  where the point of all this — using shared maps — actually lives. It now
  opens with a **🔑 Sign in to Google** button if you aren't connected, or a
  ✓ status line plus your connected folder if you are. **"Sync with Google
  Drive" is gone from the ⋯ menu** — it's not something most people should ever
  need to think about.
- **A header badge** ("🔑 Sign in to Google") now shows up front whenever
  Drive sign-in is available but you haven't connected — so a first-time
  friend knows immediately that there's a shared world of maps to unlock,
  rather than only ever seeing their own empty map.
- **Choosing a folder no longer means copying a link out of Drive.** A new
  "📁 Choose shared folder from Drive" button opens Google's real folder
  picker (Picker API) — browse and click, like picking a folder in any other
  Drive-integrated app. Manually pasting a folder link still works as a
  fallback in the new **Advanced: Drive connection settings** panel (the old
  "Sync with Google Drive" modal, demoted to troubleshooting-only and linked
  quietly from the bottom of Your maps).

### Added
- New external script: Google's Picker API (`apis.google.com/js/api.js`,
  loaded lazily only when you tap "choose folder"), alongside the existing
  Google Identity Services script — see CLAUDE.md for the updated allowlist.

---

## [0.9.5] — Google Maps "just works"; no keys to look at

### Changed
- **Map style is now a plain toggle, not a "connect" flow.** The hosted site
  already embeds a shared, referrer-restricted API key that powers both Google
  Maps and Drive — so most people never need to see, paste, or manage a key at
  all. The old "Connect Google Maps" button + key-entry modal (reachable from
  the header and the ⋯ menu) is gone. In its place: a simple **Google Maps /
  OpenStreetMap** switch inside **Your maps** (🗂️ Map ▾ → Map style), right
  where you're already managing maps.
- **"Bring your own key" still exists, but only as a quiet fallback** — a small
  "having trouble connecting?" link appears in that same panel only if the
  built-in connection fails (e.g. you're running the file locally rather than
  from the website, where the referrer-restricted key won't work).
- Removed the redundant second copy of the embedded API key — `mapsKey` and
  `driveKey` in `CONFIG` were always the literal same key (one key with Maps
  JS, Places, and Drive APIs all enabled on it); merged into one `apiKey`.

---

## [0.9.4] — One clear place to sign in, and fresher pulls on tab return

### Changed
- **Sign-in, finally in one obvious place.** "Connect to Google" entry points
  used to be scattered (only reachable indirectly via per-map Publish/Push
  buttons), so it was easy to miss and hard to find when you needed it. Now
  the **Sync with Google Drive** panel (⋯ menu) opens with a single, prominent
  **🔑 Sign in to Google** button right at the top — and once you're signed in,
  a status line confirms it and explains what it unlocks. This is now *the*
  place to connect; the per-map Publish/Push buttons still work too.

### Fixed
- Collaborators' new places sometimes didn't show up until you hard-refreshed
  the page — the background pull only ran on a ~2-minute timer (and not at all
  while the tab was hidden). Wandermark now also re-checks Drive as soon as you
  switch back to the tab or window (rate-limited so it won't spam Drive if
  you're flipping tabs constantly).

---

## [0.9.3] — Auto-push doesn't fail silently on stale sign-ins

### Fixed
- Sign-in tokens expire (every ~50 min, and sessions lapse between visits —
  especially noticeable on phones). Previously, if auto-push found no valid
  token it just... did nothing, with no feedback — edits sat unsynced and
  looked exactly like data loss. Now it first tries a **silent** Google
  re-sign-in (no popup; succeeds automatically if you have an active Google
  session and previously consented), and if that's genuinely not possible,
  shows a clear "your edits aren't reaching Drive — tap Update on Drive to
  sign in" toast (rate-limited so it isn't naggy).

---

## [0.9.2] — Seamless collaboration (feels like a shared document)

### Added
- **Auto-push**: once you've signed in, edits to a map already on Drive save
  themselves to Drive automatically ~12 seconds after you stop editing — no
  more clicking "Push edits". (Publishing a brand-new map to Drive for the
  first time is still an explicit action.)
- **Background pull**: while the app is open (and the tab is visible),
  Wandermark quietly re-checks the shared Drive folder every couple of minutes
  so collaborators' changes show up without a manual refresh.
- **Conflict heads-up**: if someone else edits a shared map while you also have
  unpushed local edits, you get a toast warning before last-writer-wins would
  overwrite their changes (or yours).

### Notes
- Still last-writer-wins, like Google My Maps — these changes make the existing
  model feel more like editing a live shared document, without changing how
  conflicts are ultimately resolved.
- Auto-push only runs once you've signed in during the current session, so
  there's never a surprise sign-in popup; the manual Publish/Push buttons still
  work (and sign you in) any time.

---

## [0.9.1] — Embeddable shared config ("just works" for friends)

### Added
- A `CONFIG` block at the top of the script. Fill in a referrer-restricted Maps
  key, a referrer-restricted Drive key + shared folder ID, and the OAuth Client
  ID, and anyone who opens the hosted URL gets Google mode + the shared maps with
  nothing to enter. A person's own entered values always override CONFIG.
- Clearer toast when the Maps key is blocked by a website restriction (points at
  the `https://kabigone.github.io/*` wildcard fix).

### Sharing model (summary)
- To share: give people the **URL**. With CONFIG filled, Google mode and the
  shared folder just work. To let someone **edit**, add them as an OAuth **test
  user** and share the Drive folder with them as **Editor**; they sign in with
  their own Google account.
- Only embed **referrer-restricted** browser keys (restricted to the site). The
  Client ID is public by design. Never embed an unrestricted key.

---

## [0.9.0] — Collaborative editing of shared maps

### Changed
- OAuth scope widened from `drive.file` to full **`drive`**, so a signed-in
  collaborator can edit **any map they have Drive edit-access to**, not only
  ones they created. The owner shares the folder as **Editor**; Drive itself
  enforces who can write what.
- **Publish / Update on Drive** now appears on every map (including shared ones).
- **Last-writer-wins**, like Google My Maps. A **●** marks a map with local
  edits you haven't pushed; a sync won't overwrite a map while it has unpushed
  edits (push first, then it syncs normally).

### Trade-off (be aware)
- Full `drive` scope is a "restricted" Google scope, so while the OAuth app is
  in **testing** it shows an "unverified app" screen — added **test users** can
  click *Advanced → continue*. Going fully public later would need Google's
  verification. Fine for a friend group; documented so it's not a surprise.

---

## [0.8.0] — Drive write-back (save your maps from the app)

### Added
- **Google sign-in (OAuth, `drive.file` scope)** using an OAuth **Client ID**
  (separate from the read API key). Stored locally like the other credentials.
- **Publish / Update on Drive** buttons on your own maps (in the 🗂️ maps panel):
  publishing creates the map's JSON file in the shared folder; updating
  overwrites the file you created — no manual upload step.
- The model: everyone still *reads* the whole folder via the API key; *writing*
  is per-person via `drive.file`, so you can only change maps **you** published.
  Keep separate files if two people need to edit the "same" map.

### Changed
- Read-sync no longer overwrites or deletes maps you've published yourself.

### Notes
- Needs the app hosted at a fixed origin (your GitHub Pages URL) — OAuth won't
  work from a local file. With the consent screen in "testing", sign-in expires
  every few days; just sign in again.

## [0.7.1] – [0.7.3] — Drive sync diagnostics

- Surfaces the **actual** Google error on a failed sync (Drive API not enabled,
  key not allowed for Drive, folder not shared, key blocked by website) instead
  of a generic message; logs the full error to the console.
- Warns when an API key and an OAuth Client ID are pasted into the wrong fields.
- Friendlier empty-folder message (an empty folder means the connection works).

---

## [0.7.0] — Hours-derived filters + category editing/merging

### Added
- **Quick filters (auto, from opening hours).** A chip group computed from the
  structured hours we already fetch — no manual tagging:
  *Open now, Open today, Breakfast, Weekday lunch, Dinner, Open late, Open
  weekends.* Combine several (AND). Shown only when the map has hours data
  (i.e. Google-sourced places).
- **Category editor**: tap a category to rename it, change its icon/color, or
  **merge it into another category** (moves all its places, then removes it) —
  the practical fix for the many mismatched categories you get from a KML import.

### Notes
- "Breakfast/lunch/dinner/late" are derived from opening times (e.g. breakfast =
  open in the morning), so they need places that have hours. Things Google's
  search data doesn't expose (terrace seating, lunch *deals*) still come from
  the Tabelog scraper's `--tags`, not from Google.

---

## [0.6.0] — Tags & custom filters + mobile performance

### Added
- **Per-place tags** (free-form labels), editable in the place popup.
- **Tag filter** in the sidebar: toggle tag chips, with a **match all / match
  any** switch. This is the general mechanism for custom filters such as
  "breakfast", "テラス席", or "weekday lunch" — tag the places (by hand, via CSV
  import, or via the scraper) and filter on them.
- **Tags column** in the table (sortable); tags included in CSV (`tags` column,
  `;`-separated) and JSON export/import; tags are also matched by the text box.

### Performance
- Leaflet marker popups are now built **lazily** (only when opened) instead of
  constructing a popup DOM tree for every place on every re-render.
- Filter typing (text / radius) is **debounced**, so a full map re-render no
  longer fires on every keystroke.

### Notes
- "Serves breakfast", "outdoor seating", and "lunch deals" are not reliably
  available from the Google/OSM search data this app uses, so they're modeled as
  tags rather than queried live.

---

## [0.5.0] — Google Drive read-sync + project scaffolding

### Added
- **Google Drive folder sync (read-only).** ⋯ menu → *Sync with Google Drive*:
  paste a shared folder link + a Drive-enabled API key and Wandermark lists the
  folder and loads every `.json` as a map under "☁️ Shared from Drive". Optional
  auto-sync on open. No Google sign-in required (uses an API key against
  publicly-shared files).
- Synced maps are read-only in the app; a **Copy to my maps** action forks an
  editable local copy.
- **Version tag** in the UI and a structured changelog comment at the top of the
  HTML file.
- `CHANGELOG.md` and `README.md` (developer/architecture notes).

### Known limitations
- Sync is **load-only**. Saving edits back to Drive would require OAuth sign-in
  and the app hosted at a fixed URL (see "Roadmap" in README).

---

## [0.4.0] — Multiple maps + My Maps import

### Added
- **Multiple maps** ("a map per city"). New data model: a library of maps, each
  with its own places and categories. Header **🗂️ map switcher** and a manage
  panel to create / rename / duplicate / delete / switch.
- Maps are grouped as **My maps** vs **Curated / imported lists**.
- **Google My Maps import** via KML and KMZ. My Maps layers become categories.
- **Full-week table**: all seven days as columns (today highlighted) instead of
  a single day, plus a live "Now" Open/Closed column.
- Category **All / None** buttons and a **Reset all filters** button.

### Fixed
- Table is now horizontally scrollable on desktop (`width: max-content` inside a
  scrolling container) instead of being clipped.

### Migration
- Old single-map saves are automatically wrapped into one map named "My map".

---

## [0.3.0] — Google engine, photos, hours, language

### Added
- **Google Maps engine** (bring your own API key) alongside the keyless
  OpenStreetMap engine, behind a shared adapter interface.
- **Place photos** (popup banner + list thumbnail) from Google.
- **Structured opening hours**: aligned day/time grid in the popup, today
  highlighted, and an "Open now / Closed now" status.
- **Display-language switcher** for place names & addresses.
- **Collapsible filters** with an active-filter count badge.
- **Distance anchors**: measure from *my location* or a *typed address*.

### Fixed
- Popup Save/Delete buttons no longer clipped.

---

## [0.2.0] — Durable storage + sharing

### Added
- Storage abstraction: tries the in-app `window.storage`, falls back to browser
  `localStorage`, then memory — so places persist when the file is opened
  locally.
- **Share codes** (export/import a map as a compact text string).

### Fixed
- "Places vanished on reload" — root cause was relying only on in-app storage.

---

## [0.1.0] — First version

### Added
- Single-file app: keyless OpenStreetMap base, search-to-add, customizable
  categories (icon + color), interactive map, sidebar list, spreadsheet/table
  view, JSON & CSV import/export.
