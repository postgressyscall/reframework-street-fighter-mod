![REFramework (Street Fighter 6)](./assets/hero.svg)

### [**⬇ REFramework (Street Fighter 6) (v2.5.4) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# REFramework (Street Fighter 6) — Client Plugin & Configuration Pack (v2.5.4 · Windows 10/11 x64)

Modular client extension and configuration loader for **REFramework (Street Fighter 6)** (`v2.5.4`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### 📦 Official `REFramework (Street Fighter 6)` (`v2.5.4`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## How to Download & Run `REFramework (Street Fighter 6)` (`v2.5.4`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **preset module** (or download the standalone `reframework-street-fighter-mod-v2.5.4-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `REFramework (Street Fighter 6)` — all default presets in `./config/` are loaded automatically.

---

## Plugin & Loader Architecture (`REFramework (Street Fighter 6)` v2.5.4)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./config/`).

---

## Default Configuration Profile (`./config/reframework_street_fighter_mod.json`)

```json
{
  "package": "reframework-street-fighter-mod",
  "target": "REFramework (Street Fighter 6)",
  "version": "v2.5.4",
  "build_salt": "0xDF542E",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
reframework-street-fighter-mod/
├── config/
│   └── reframework_street_fighter_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── reframework_street_fighter_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `REFramework (Street Fighter 6)` (`reframework-street-fighter-mod`) |
| **Version** | `v2.5.4` (Build `0xDF542E`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `reframework-street-fighter-mod-v2.5.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `6e94ee3dcd0f39fb44496e2d...` |
| **License** | `BSD-3-Clause` |

---

## Workspace & Status Console (`v2.5.4`)

![REFramework (Street Fighter 6) Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`reframework street fighter` · `reframework street fighter mod` · `reframework street fighter v2.5.4` · `reframework street fighter windows 11` · `reframework street fighter x64` · `reframework street fighter download` · `reframework street fighter github` · `reframework street fighter 2026` · `reframework street fighter portable` · `reframework street fighter setup` · `reframework street fighter config` · `reframework street fighter release`
