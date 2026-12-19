# Installation Guide

This guide will walk you through installing both the pollenprognos-card and one of the supported pollen data integrations.

## Prerequisites

You need Home Assistant installed and running. This card is designed for the Lovelace UI.

## Step 1: Install a Pollen Data Integration

Before installing the card, you need one of the supported pollen data integrations. Choose the one that provides data for your region.

### Installing an integration

#### Marketplace (recommended, Home Assistant 2026.11+)

1. Go to **Settings** → **Marketplace**
2. Search for the integration by the name given in its option below
3. Open it, select **Install** and confirm
4. When Home Assistant can load the integration immediately, its setup page opens after the installation. Otherwise add it via **Settings** → **Devices & services**; the Marketplace tells you when a restart is needed
5. If an integration is not in the catalog, add its repository (the link in its option below) with **Add from link** in the Marketplace. The first time, the Marketplace asks you to connect GitHub

#### HACS (Home Assistant 2026.10 and older)

1. Open HACS → Integrations
2. Click the "+" button
3. Search for the integration by the name given in its option below
4. Install the integration
5. Restart Home Assistant
6. Add the integration via Settings → Devices & Services

### Option A: Pollenprognos (Sweden)

**Search for**: "Pollenprognos"

**Repository**: [homeassistant-pollenprognos](https://github.com/JohNan/homeassistant-pollenprognos)

### Option B: DWD Pollenflug (Germany)

**Search for**: "DWD Pollenflug"

**Repository**: [hacs_dwd_pollenflug](https://github.com/mampfes/hacs_dwd_pollenflug)

### Option C: Polleninformation EU (Europe)

**Search for**: "Polleninformation"

**Repository**: [polleninformation](https://github.com/krissen/polleninformation)

### Option D: SILAM Pollen Allergy Sensor

**Search for**: "SILAM Pollen"

**Repository**: [silam_pollen](https://github.com/danishru/silam_pollen)

### Option E: Kleenex Pollen Radar (Netherlands, UK, France, Italy, USA)

**Search for**: "Kleenex Pollen Radar"

**Repository**: [kleenex_pollenradar](https://github.com/MarcoGos/kleenex_pollenradar)

### Option F: Pollen.lu (Luxembourg)

**Search for**: "Pollen.lu"

**Repository**: [pollen_lu](https://github.com/Foxi352/pollen_lu)

### Option G: Atmo France (France)

**Search for**: "Atmo France"

**Repository**: [atmofrance](https://github.com/sebcaps/atmofrance)

### Option H: Google Pollen Levels (Global)

**Search for**: "Google Pollen Levels" or "pollenlevels"

**Repository**: [pollenlevels](https://github.com/eXPerience83/pollenlevels)

### Option I: Google Pollen (Global)

**Search for**: "Google Pollen" or "home-assistant-google-pollen"

**Requires**: a Google Cloud API key

**Repository**: [home-assistant-google-pollen](https://github.com/svenove/home-assistant-google-pollen)

### Option J: MeteoSwiss / hass-swissweather (Switzerland)

**Search for**: "Swiss Weather"

**Repository**: [hass-swissweather](https://github.com/izacus/hass-swissweather) (by [@izacus](https://github.com/izacus))

If the integration is not in the catalog, add it as a custom repository first: in the Marketplace use **Add from link** with `https://github.com/izacus/hass-swissweather` (in HACS: menu (⋮) → "Custom repositories", type "Integration").

After installing, add the integration via Settings → Devices & Services. Pick a Swiss postal code, weather station and pollen station; the integration creates one device per config entry.

The card-side adapter was contributed by [@r3turnNull](https://github.com/r3turnNull) (#212). MeteoSwiss publishes only current-day measurements; `days_to_show` is fixed at 1 by the card. Supports multi-station setups via `config_entry_id`.

## Step 2: Install Pollenprognos Card

### Marketplace (recommended, Home Assistant 2026.11+)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=krissen&repository=pollenprognos-card&category=plugin)

1. Select the button above, or go to **Settings** → **Marketplace** and search for "Pollenprognos Card"
2. Open **pollenprognos-card**, select **Install** and confirm
3. Reload your browser cache (Ctrl+F5 or Cmd+Shift+R). If you manage dashboard resources in YAML, the Marketplace cannot add the resource; add `/local/community/pollenprognos-card/pollenprognos-card.js` as a **JavaScript Module** yourself

### HACS (Home Assistant 2026.10 and older)

1. Open HACS in your Home Assistant
2. Go to "Frontend"
3. Click the "+" button in the bottom right
4. Search for "Pollenprognos Card"
5. Click "Install"
6. Reload your browser cache (Ctrl+F5 or Cmd+Shift+R)

### Manual Installation

1. Download the latest `pollenprognos-card.js` from the [releases page](https://github.com/krissen/pollenprognos-card/releases)
2. Copy the file to your Home Assistant `config/www/` directory
3. Add the resource in your Lovelace configuration:
   - Go to Settings → Dashboards → Resources
   - Click "Add Resource"
   - URL: `/local/pollenprognos-card.js`
   - Resource type: JavaScript Module
4. Reload your browser cache

## Using the badge

The card bundle also includes `pollenprognos-badge`, a compact badge element that shows the current pollen level directly in your dashboard's badge area. Because it ships in the same JS file as the card, no extra installation step is needed.

**Add via the badge picker (recommended):**

1. Open your dashboard and click **Edit Dashboard**
2. Click **Add Badge** (or the badge area at the top of a view)
3. Search for "Pollenprognos Badge" and select it
4. Configure the badge in the visual editor (integration, location, content mode, visual style, scale, etc.; an allergen selector only appears for the `single` content mode)
5. Click **Save**

**Add via YAML:**

Badges live in the `badges:` list of a view, not under `cards:`:

```yaml
badges:
  - type: custom:pollenprognos-badge
    integration: pp
    city: Stockholm
    badge_content: worst
    badge_visual: icon_in_ring
```

See [configuration.md](configuration.md#badge) for all badge options.

> **Badge not appearing in the picker?** This is usually a stale browser cache. See [troubleshooting.md](troubleshooting.md#badge-not-appearing-in-the-badge-picker) for steps.

## Step 3: Verify Installation

1. Check that your pollen integration is creating sensors:
   - Go to Developer Tools → States
   - Search for your pollen sensors (e.g., `sensor.birch_stockholm` for Pollenprognos)
2. If you see pollen sensors, you're ready to add the card!

> **"Custom element doesn't exist"?** The card resource may not have registered properly. See the [troubleshooting guide](troubleshooting.md#card-not-found--old-version-still-running) for how to verify and fix resource registration.

## Next Steps

- See [quick-start.md](quick-start.md) for adding your first card
- See [configuration.md](configuration.md) for all available options
- See [integrations.md](integrations.md) for integration-specific compatibility notes

## Troubleshooting

For detailed troubleshooting, see the [Troubleshooting Guide](troubleshooting.md). Common issues include:

- **Card not found**: Clear your browser cache (Ctrl+Shift+R) and check for [conflicting card installations](troubleshooting.md#conflicting-card-installations)
- **No sensors showing**: Check that sensors exist in Developer Tools > States and that [your integration version is compatible](integrations.md)
- **Version mismatch**: Verify the [actually running version](troubleshooting.md#how-to-check-the-running-version) matches what the Marketplace (or HACS) installed
