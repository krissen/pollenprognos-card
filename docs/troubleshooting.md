# Troubleshooting

This guide covers the most common issues reported with pollenprognos-card and how to resolve them. If your issue is not listed here, please [open a GitHub issue](https://github.com/krissen/pollenprognos-card/issues/new/choose) with the diagnostic information described in [What to include when reporting a bug](#what-to-include-when-reporting-a-bug).

## Before you report an issue

Most reported issues fall into a few well-known categories. Please work through this checklist before opening an issue:

1. **Verify your running card version** (see [How to check the running version](#how-to-check-the-running-version))
2. **Force-refresh your browser cache** (see [Cache and version problems](#cache-and-version-problems))
3. **Check for conflicting cards** (see [Conflicting card installations](#conflicting-card-installations))
4. **Test with a minimal config** to rule out config-related issues
5. **Enable debug mode** and check the browser console for clues (see [Debug console output](#6-debug-console-output-helpful-for-detection-issues))

If the issue persists after these steps, open an issue with the diagnostic info from the template.

---

## Common issues

### Cache and version problems

**This is the single most common cause of issues.** The Marketplace (or HACS) downloading a new version does not mean your browser is running it. The browser (or the HA Companion app) may serve a cached old version.

**Symptoms:**

- "Custom element doesn't exist: pollenprognos-card"
- `dict.forecast is undefined` or `dict.forecast.state` errors
- Editor text unreadable or missing options
- Features from a new version not appearing

**How to fix:**

_First: check that the resource is registered._

The card must be registered as a Lovelace resource to load. The Marketplace and HACS do this automatically, but manual installations (or failed installs) may be missing it:

1. Go to **Settings > Dashboards**, click the three-dot menu (top right), then **Resources**
   (Note: the Resources tab requires **Advanced Mode** enabled in your user profile)
2. Verify an entry exists with type **JavaScript Module** pointing to one of:
   - `/hacsfiles/pollenprognos-card/pollenprognos-card.js` (HACS install; the Marketplace serves dashboard resources from `/local/community/` instead)
   - `/local/pollenprognos-card.js` (manual install)
3. If missing, click **Add Resource** and add the appropriate URL
4. Reload the page

If the resource exists, the problem is likely a stale browser cache:

_Desktop browser (quick method):_

1. Press Ctrl+Shift+R (or Cmd+Shift+R on Mac) to force-reload
2. If that is not enough, open the browser's developer tools (usually F12 or right-click > "Inspect"), go to the **Network** tab, check **Disable cache**, and reload again

_Home Assistant Companion app (iOS/Android):_

1. Open the Companion App
2. Go to **Settings** (gear icon, bottom right) > **Companion App**
3. Scroll down to **Debug**
4. Tap **Reset Frontend Cache**
5. Restart the app

_The Marketplace (or HACS) shows the right version but the card still behaves like the old one?_

- In the Marketplace, open the pollenprognos-card page, use the three-dot menu and select **Install another version** to force a re-fetch of the file (in HACS > Frontend > pollenprognos-card the equivalent is the three-dot menu > **Redownload**)
- Restart Home Assistant: Settings > System > three-dot menu (top right) > Restart Home Assistant
- On some setups, the browser needs to be fully closed and reopened (not just refreshed)

### How to check the running version

The card prints its version to the **browser console** on load. The browser console is a built-in panel in all desktop browsers that shows technical messages from the page. You do not need to install anything to use it.

1. Open your dashboard with the card
2. Open the browser console:
   - **Chrome/Edge**: Press F12 (or Ctrl+Shift+J on Windows, Cmd+Option+J on Mac), then click the **Console** tab
   - **Firefox**: Press F12 (or Ctrl+Shift+K on Windows, Cmd+Option+K on Mac)
   - **Safari**: First enable the Develop menu (Safari > Settings > Advanced > Show features for web developers), then press Cmd+Option+C
   - **HA Companion app**: The console is not directly accessible. Enable **Log version to console** in the card editor (see tip below) and check the version on a desktop browser instead.
3. Look for a line like: `Pollenprognos Card: version v3.1.0`

This is the **actually running** version. The value after `version` is either a git tag (e.g. `v3.1.0`) or a short commit hash when the build is not on an exact tag. If it does not match what the Marketplace (or HACS) shows as installed, you have a cache problem (see above).

> **Tip:** To ensure the version is always logged to the console: in the **visual editor**, open the **Advanced** section and enable **Log version to console**. In YAML mode, add `show_version: true` to your card config.

### Conflicting card installations

This card and its predecessors (Isabella Alstrom's `lovelace-pollenprognos-card` and Nidayand's `lovelace-pollen-card`) all register the same custom element name: `custom:pollenprognos-card`. If more than one is installed, they conflict silently, and the wrong version may load.

**How to check:**

1. In the Marketplace (or HACS > Frontend), search for "pollen". You should only have **one** pollen card installed.
2. Check your `/config/www/` directory (via File Editor, SSH, or Samba) for leftover files:
   - `pollenprognos-card.js`
   - `lovelace-pollenprognos-card.js`
   - Any folder named `pollenprognos` or `pollen-card`
3. Check Settings > Dashboards > Resources for duplicate entries pointing to old card files. (Note: the Resources tab is only visible when **Advanced Mode** is enabled in your user profile.)

**How to fix:**

- Remove any old card files from `/config/www/`
- Remove any duplicate resource entries
- Uninstall old cards from the Marketplace (or HACS) if still listed
- Clear your cache (see above)

---

### "No pollen sensors found"

The card could not find any sensors matching your integration and location.

**Common causes:**

1. **Integration not installed or not configured.** Check Developer Tools > States (if not in your sidebar, use quick search: Ctrl+K or Cmd+K) and search for your pollen sensors (e.g., `sensor.pollen_`, `sensor.dwd_pollenflug_`, `sensor.silam_pollen_`, `sensor..._pollen_..._level_at_...` for MSW). If no sensors appear, the issue is with the integration, not the card.

2. **Wrong integration selected.** Make sure the `integration` field in your card config matches your installed integration. Valid values: `pp`, `dwd`, `peu`, `silam`, `kleenex`, `plu`, `atmo`, `gpl`, `gp`, `msw`.

3. **Wrong location/city/region.** The configured value must match what the integration created. If you are using a location/city/region slug, check your sensor entity IDs in Developer Tools > States to find the correct value. If you selected the location in the visual editor and the stored value is a `config_entry_id` (a 26-character ULID), that ID usually will not appear in entity IDs; use the visual editor location dropdown again, or check the matching device/config entry in Home Assistant, to verify the correct location.

4. **Sensors renamed in Home Assistant.** Since v3.2.0 the card uses device-registry-based discovery as its primary path for PP, DWD, PEU, SILAM, Atmo, GPL, GP and MSW, and Kleenex now uses it too, so renamed entity IDs no longer break detection. Kleenex entities are identified by their registry entry rather than by the older `sensor.kleenex_pollen_radar_<location>_<category>` pattern, and locations are matched on the device (its identifier, then its name), so renaming either the device or its entities keeps working. The one Kleenex exception is the optional per-allergen detail sensors: see the Kleenex notes below. If discovery fails on any adapter for some other reason, two fallbacks remain:
   - Rename entities back to their defaults, or
   - Use `manual` mode with `entity_prefix`/`entity_suffix` (see [configuration.md](configuration.md))

5. **Integration version incompatible with card version.** See [integrations.md](integrations.md) for the compatibility matrix.

6. **Integration reinstalled with a new `config_entry_id`.** If your card was configured (via the visual editor) with a `config_entry_id` and you later removed and re-added the integration, the saved ID will no longer match any discovered location. The card auto-recovers for all adapters that accept a `config_entry_id` (DWD, GPL, GP, SILAM, Atmo and MSW via an explicit retry-as-autodetect path, and PP and PEU via their legacy template-fallback path) by falling back to the first discovered location. No user action is required. To make the new `entry_id` permanent in your config, open the card in the visual editor and re-pick the location. (Kleenex normally stores the device's own location name instead of a `config_entry_id`, and that name is recreated unchanged when the integration is re-added, so those configs are unaffected. Kleenex does **not** auto-recover the remaining case: a device that exposes no usable identifier is stored as a `config_entry_id`, and after a remove/re-add that saved ID matches neither the new discovery key nor the device name. The card shows no data rather than guessing which location you meant — open it in the visual editor and re-pick the location.)

**Quick test:** Try adding the card with only the minimum config to see if auto-detection works:

```yaml
type: custom:pollenprognos-card
```

If the card finds sensors with this minimal config, the issue is in your config, not in sensor detection.

---

### Allergens missing from the card

Some or all allergens are not showing even though sensors exist.

**Common causes:**

1. **`pollen_threshold` filtering them out.** The default threshold is 1, which hides allergens with level 0 ("none"). Set `pollen_threshold: 0` to show all allergens regardless of level.

2. **Integration updated and changed sensor/allergen names.** When an integration changes how it names sensors or attributes, the card may not recognize them until it is updated. Check [integrations.md](integrations.md) for version requirements.

3. **Allergen names not in the `allergens` list.** If you specify an `allergens` array in your config, only those allergens are shown. Remove the `allergens` key to show all detected allergens, or check that the names match the valid keys for your integration (see [configuration.md](configuration.md#valid-allergen-keys)).

4. **Localized entity names.** Some integrations create entity IDs in the user's language (e.g., Dutch `bomen` instead of English `trees`). The card handles most known localizations, but if your language is not yet covered, please report it with the exact entity IDs.

---

### Editor problems

**Can't select integration, region, or allergens in the visual editor:**

- Verify that you typed the integration name in lowercase (e.g., `silam`, not `SILAM`)
- Check that the integration's sensors are available in Developer Tools > States (if not in your sidebar, use quick search: Ctrl+K or Cmd+K)
- Enable debug mode (visual editor: **Advanced** > **Debug**; YAML: `debug: true`) and check the console for detection messages

**Allergen list resets when opening the editor:**

- This was fixed in v2.7.1. Update the card.

**Editor text unreadable (wrong colors):**

- This was a CSS theme compatibility issue fixed in v2.3.4. Update the card.

---

### Card freezes the browser

If selecting an integration or loading the card causes the browser tab to freeze:

1. This is usually caused by the underlying integration being in a broken state (e.g., returning errors instead of data).
2. Check your Home Assistant logs (Settings > System > Logs) for errors from the pollen integration.
3. Try removing and re-adding the integration.
4. If the issue is with SILAM, check that the integration itself is working: verify that the weather entity (e.g., `weather.silam_pollen_home`) has valid attributes.

This was specifically addressed for SILAM in card v3.0.1 by fixing a reactive-property infinite microtask loop that could freeze the browser.

---

### Integration-specific notes

#### Pollenprognos (PP)

- Requires card v1.0.6+ for integration v1.1.0+
- If allergens changed names (e.g., `Ambrosia` to `Malortsambrosia`), update both the card and your config

#### DWD Pollenflug

- Keep default sensor names; renaming breaks detection
- Uses a 0-3 scale internally (mapped to the card's 0-6 scale)
- If minimal mode shows wrong colors, update to card v2.7.0+

#### Polleninformation EU (PEU)

- Requires card v2.4.2+ for integration v0.4.0+
- Multi-part location names (e.g., "Le Blanc-Mesnil") are supported from card v2.4.2
- Forecast modes (hourly, twice_daily) only work with `allergy_risk` sensors and integration v0.4.4+
- Dock/sorrel, plantain, sweet chestnut, tree of heaven and linden need integration v0.5.3+ and card v4.1.0+. Which of them a location reports varies, so a missing row is usually the location, not the card
- A config written before v4.1.0 may name Tilia `lime`, a key that never matched an entity. It still resolves: an allergen key with no literal entity match is retried as its canonical key, so `lime` finds the `linden` sensor (and naming both spellings yields one row, not two)

#### SILAM Pollen

- The card uses the entity registry for detection when available; renamed entities fall back to pattern matching
- If location is not detected, set `location` explicitly in your config
- Daily mode and hourly/twice_daily modes may show slightly different levels (this is expected; the integration reports different values per source)

<a id="kleenex"></a>

#### Kleenex Pollen Radar

- Detected by the `kleenex_pollenradar` platform. Entities and devices can be renamed freely; the card identifies sensors by their registry entry, not by entity ID, so the older `sensor.kleenex_pollen_radar_<location>_<category>` naming is a fallback rather than a requirement
- One exception to free renaming: the per-allergen **detail sensors** (disabled by default) are all registered under the same translation key, so the allergen is read from the end of the entity ID or the friendly name. Home Assistant's frontend does not always expose the registry `unique_id` that would identify them otherwise, so if you enable and rename them, keep the allergen as the **last** word: `Bedroom birch` is recognised, `Birch bedroom` is not. Per-allergen data coming from the category sensors is unaffected
- Pick the location in the visual editor's dropdown, or set `location` to the name you gave the integration instance (e.g. `utrecht`) or the device name. A `config_entry_id` also works, but only for as long as that entry exists: it is stored for devices that expose no usable identifier, and stops matching if the integration is removed and re-added (re-pick the location in that case)
- If two instances share a name, the card renders nothing for that value rather than guessing between them: rename one of the devices to tell them apart
- Multi-location setups are supported via separate config entries
- `location: manual` with `entity_prefix`/`entity_suffix` remains available as an override when discovery cannot see the entities at all
- Entity names may be localized (e.g., Dutch `bomen`/`kruiden`/`gras` instead of `trees`/`weeds`/`grasses`). Supported from card v2.6.0.
- The integration reports "low" level even for 0 ppm; the card shows 0 ppm as "none". This is intentional.
- **US zones**: the upstream API does not return per-allergen breakdowns for North America, only the category totals for trees, grasses and weeds. If your config lists individual allergens (e.g. `birch`, `oak`, `chenopod`), none of them can be filled, so from card v4.0.1 the card shows those three category totals instead and says so once in the console. You do not have to change anything; setting `allergens: [trees_cat, grass_cat, weeds_cat]` (they are in the editor's allergen picker) makes the same result explicit and silences the message. A category reading 0 ppm across the whole forecast is hidden by `pollen_threshold`, exactly like any allergen that stays at zero; set `pollen_threshold: 0` to show it anyway. Configuring a raw category name (`trees` rather than `trees_cat`) keeps the card on that key alone and leaves the other categories out.
- **EU/UK zones with missing allergens**: try enabling the per-allergen DetailSensor entities in Home Assistant's entity registry. They are disabled by default. Enable them under **Settings → Devices & Services → Kleenex Pollen Radar → entity list**. The card will detect and use them automatically as a fallback when category-sensor details are empty.

#### Google Pollen Levels (GPL)

- Entities can be renamed freely; the card detects them by platform attribute, not entity ID
- Works with any HA language
- Multi-location setups are supported via separate config entries

#### Google Pollen (GP, svenove)

- Detected by `google_pollen` platform or `sensor.google_pollen_*` entity prefix
- Allergens are classified via the `display_name` attribute, which is localized by the integration's language setting; English names are supported out of the box
- The API provides up to 4 forecast days (today + 3)
- If you have both `pollenlevels` and `google_pollen` installed, the card auto-detects GP first; set `integration: gpl` explicitly if you prefer the other adapter

#### MeteoSwiss (MSW, hass-swissweather)

- Detected by the `swissweather` platform; entity IDs follow the pattern `sensor.<device-slug>_pollen_<allergen>_level_at_<station>`
- The `<device-slug>` prefix comes from the device name and changes if you rename the device via Home Assistant's "rename device" UI (`name_by_user`). Discovery is device-registry-based so renames do not break detection
- MeteoSwiss publishes only current-day measurements; `days_to_show` is fixed at 1 by the card regardless of config (synthetic future days are never rendered)
- Multi-station setups (multiple `hass-swissweather` config entries) are supported. Pick the station via the visual editor's location dropdown, or set `location` explicitly to a `config_entry_id` (Crockford-base32 ULID), the device label (e.g. `Bern`), or the postal code (e.g. `8000`)
- Stale `config_entry_id` after integration reinstall: the card falls back to the first discovered station automatically
- The seven supported allergens are birch, grass, alder, hazel, beech, ash, oak (matching what hass-swissweather exposes)

---

## What to include when reporting a bug

When reporting an issue, include the following. This information lets us diagnose the problem without multiple rounds of back-and-forth questions.

### 1. Card version (required)

The **running** version from the browser console (not what the Marketplace or HACS shows). See [How to check the running version](#how-to-check-the-running-version) for step-by-step instructions.

### 2. Environment (required)

- **Home Assistant Core version** (Settings > About, or click the version number at the bottom of the sidebar)
- **Integration name and version** (Settings > Devices & Services > click your pollen integration > three-dot menu > About)
- **Browser/platform** (e.g., Chrome on Windows, Safari on iOS, HA Companion on Android)

### 3. Card YAML config (required)

Copy your card config from the YAML editor:

1. Edit your dashboard
2. Click "Edit" on the card
3. Switch to the YAML editor (if in visual mode, click "Show code editor")
4. Copy the full YAML

### 4. Sensor entity IDs (required for "sensors not found" issues)

Go to Developer Tools > States (if not in your sidebar, use quick search: Ctrl+K or Cmd+K) and search for your pollen sensors. Copy 2-3 example entity IDs exactly as shown, e.g.:

```
sensor.silam_pollen_home_birch_2
sensor.dwd_pollenflug_31_hasel
sensor.pollen_stockholm_bjork
```

### 5. Sensor attributes (helpful for display issues)

For a relevant sensor, click on it in Developer Tools > States and copy the full attributes section. This shows us the data structure the integration provides.

### 6. Debug console output (helpful for detection issues)

1. Enable debug mode using one of these methods:
   - **Visual editor:** Edit the card, open the **Advanced** section, and toggle **Debug** on.
   - **YAML mode:** Add `debug: true` to your card config:
     ```yaml
     type: custom:pollenprognos-card
     debug: true
     # ... rest of your config
     ```
2. Reload the page
3. Open the browser console (F12 > Console tab, see [How to check the running version](#how-to-check-the-running-version) for details)
4. Copy all lines that mention "pollenprognos" or your integration name

### 7. Browser console errors (required for error/crash issues)

Open the browser console (F12 > Console tab) and copy any red error messages. Include the full error text, not just a screenshot.

### 8. Home Assistant logs (helpful for integration errors)

Check Settings > System > Logs for errors from your pollen integration. Search for the integration name (e.g., "silam", "pollenprognos", "polleninformation"). Copy any relevant error entries.

---

## Badge troubleshooting

### Badge not appearing in the badge picker

The badge picker lists `pollenprognos-badge` only after the browser has loaded the current JS bundle. If it is missing after installation, the most likely cause is a stale browser cache (the same root cause as the card not loading).

**How to fix:**

1. Force-reload the page (Ctrl+Shift+R / Cmd+Shift+R); this is enough in most cases
2. If the badge still does not appear, follow the full cache-clearing steps in [Cache and version problems](#cache-and-version-problems)
3. Restarting Home Assistant (Settings > System > Restart) after a new Marketplace (or HACS) install ensures the resource is registered before the browser tries to use it

### Badge renders empty

If the badge appears but shows nothing (no icon, no ring content):

1. **Verify integration and location.** The badge uses the same sensor detection as the card. If a card with the same `integration` and location fields (`city`, `region_id`, or `location`, depending on the integration) finds sensors, the badge will too. Test with the matching card config first.

2. **Check `badge_content: single`.** When using single-allergen mode, `badge_single_allergen` must be set to a valid key for your integration. Check [configuration.md](configuration.md#valid-allergen-keys) for the correct keys.

3. **Check `badge_content: aggregate`.** This mode uses the integration's overall-risk sensor, available out of the box for GPL and Atmo. SILAM also has one (the index), but it is not in SILAM's default allergens, so add `index` to the badge's `allergens`. On a low-pollen day the index sits at level 0, which the default `pollen_threshold: 1` filters out, so also set `pollen_threshold: 0` on the badge to keep the index visible when it is low. For every other case it falls back to `worst` automatically, so an empty badge here usually means no allergen data was found at all (see step 1).

4. **Enable debug mode** on a card with the same config and check the browser console for detection messages (see [Debug console output](#6-debug-console-output-helpful-for-detection-issues)).

---

## Is it a card issue or an integration issue?

Many reported issues turn out to be problems with the underlying integration, not the card itself. Here is how to tell:

| Symptom                                                   | Likely issue in |
| --------------------------------------------------------- | --------------- |
| No pollen sensors in Developer Tools > States             | **Integration** |
| Sensor state is "unavailable" or "unknown"                | **Integration** |
| Sensor attributes empty or have unexpected values         | **Integration** |
| HA logs show errors from the pollen integration           | **Integration** |
| Card shows "No sensors found" but sensors exist in States | **Card**        |
| Card shows wrong levels or colors for existing sensors    | **Card**        |
| Editor options missing or broken                          | **Card**        |

If the issue is in the integration, report it on the integration's GitHub repository (linked in [integrations.md](integrations.md)).
