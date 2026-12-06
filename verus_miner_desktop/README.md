# VerusMiner Desktop — remote assets

Same level as `verus_miner/` (Android). **Fully independent** of mobile assets.

| Path | Purpose |
|------|---------|
| `assets.json` | App version, changelog, announcements, guides, future desktop build catalog |
| `i18n/` | Optional (desktop can use builtin English until packs are added) |
| `themes/` | Optional (desktop can use builtin themes until packs are added) |

## Version check

Desktop app reads:

```
https://raw.githubusercontent.com/pangz-lab/app-assets/main/verus_miner_desktop/assets.json
```

Field: `app.latestVersion` (not mobile `verus_miner/assets.json`).

## Build catalog (`builds`)

Placeholder for future CPU/ISA-specific Linux/Windows binaries and in-app path recommendations. Independent of Android `v8a-*` tags.
