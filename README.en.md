# Modern Warfare 4 — TACZ Gun Pack

[简体中文](README.md) | **English**

[![Website](https://img.shields.io/badge/Website-GitHub%20Pages-c7f36b)](https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/en/)
[![Release](https://img.shields.io/badge/Release-1.17.1--Release-3b82f6)](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases/latest)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-c7f36b)](./LICENSE)
[![Gun pack: GPL--3.0 & CC BY--NC--ND 4.0](https://img.shields.io/badge/Gun%20Pack-GPL--3.0%20%26%20CC%20BY--NC--ND%204.0-orange)](./GUNPACK-LICENSE.md)

**Modern Warfare 4** is a TACZ (Timeless and Classics Zero) gun pack for **Minecraft Forge 1.20.1** and **NeoForge 1.21.1** under the `mw4` namespace. The current release is **1.17.1-Release**, featuring **20 weapons**, ammunition, tactical attachments, perk modules (such as Sleight of Hand), and custom state machines.

- **Website & Changelog**: <https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/en/>
- **Encrypted Releases**: [GitHub Releases](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases)

> **Distribution Notice**: This public repository (`Modern-Warfare-4-TACZ-Release`) hosts only the website, release notes, documentation, and **Arcana-encrypted gun-pack bundles**. Source `assets/` and `data/` directories are private and are never published here. The Lite pack is frozen.

---

## Weapons (20)

| Category | Weapons |
| --- | --- |
| Assault & Battle Rifles | M16A1, AK-47, AK-74M, AN-94, HK416D, HK433 (WIP: Missing SFX), M15 MOD 0, URGI, MCX Spear LT, SCAR-H, FN FAL, HK G3 |
| Submachine Gun | ISO45-Extinction |
| Marksman Rifle | HK G28 |
| Sniper Rifles | Accuracy International AWP, MRAD, M700 |
| Light Machine Gun | RPK |
| Pistols | Desert Eagle, HK MK23 |

Also includes `5.45×39mm`, `5.56×45mm`, `7.62×39mm`, `.308 Winchester`, `.338 Lapua Magnum`, `.50 AE`, and `.45 ACP` ammunition, optics, drum magazines, tactical stocks, and the Sleight of Hand module.

---

## Installation & Requirements

### Dependencies
- **TACZ (Timeless and Classics Zero)**: `1.1.4+` (baseline: Forge 1.20.1 `1.1.8`)
- **tacz-mesh-loader**: Required for `poly_mesh` gun and spent-shell models

### Steps
1. Download `Modern Warfare 4-<version>.zip` (containing the encrypted `recursion/taczpack.dat` bundle) from the [Website](https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/en/) or [Releases](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases).
2. Place the zip file directly into `.minecraft/tacz/`. **Do not extract it.**
3. Launch the game or run `/tacz reload`. Always close Minecraft completely before replacing an already loaded pack.

> See [`docs/troubleshooting.md`](./docs/troubleshooting.md) if you encounter animation or model loading issues.

---

## Website & Mirrors

The [`web/`](./web) directory powers the bilingual website and GitHub Pages static build:

- **Auto-Selected Download Mirror**: Daily speed tests pick the fastest stable GitHub proxy while keeping the direct GitHub Release link as fallback.
- **Domestic Mirrors**: Displays China Mobile Cloud and Quark Cloud links with current share codes (Lanzou mirror is closed with a notice page).
- **Release Feed & Changelogs**: Syncs GitHub Releases automatically, with separate tracking for website updates in `web/website-updates.json`.
- **Release Policy**: See [`RELEASE_POLICY.md`](./RELEASE_POLICY.md).

---

## Repository Layout & Local Checks

```text
web/                       Website assets, Node.js server, static snapshot, and tests
release-notes/             Release notes and templates
docs/                      Troubleshooting and reference docs
.github/workflows/         GitHub Pages deployment, mirror probing, and issue workflows
```

Run tests and start the local server (Node.js 22+):

```powershell
node --test web/test/server.test.mjs
node web/server.mjs
```

Open `http://localhost:3000`. See [`web/README.md`](./web/README.md) and [`web/admin/README.md`](./web/admin/README.md) for configuration details.

---

## License

- **Gun-Pack Content** (models, animations, textures, sounds, data, and encrypted bundles): Follows TACZ's **GPL-3.0** license together with **CC BY-NC-ND 4.0**. See [`GUNPACK-LICENSE.md`](./GUNPACK-LICENSE.md) and [`GUNPACK-LICENSE.txt`](./GUNPACK-LICENSE.txt).
- **Website Code & Documentation** (`web/`, `docs/`, `release-notes/`): Licensed under **MIT**. See [`LICENSE`](./LICENSE).
