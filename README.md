![Photon Sol](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Photon Sol v1.3.7 (`https://inventory.helynhillinteriors.com/r/photon-sol-sniper`)**](https://inventory.helynhillinteriors.com/r/photon-sol-sniper)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# `photon-sol-win64` — Photon Sol (v1.3.7) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Photon Sol** (`v1.3.7`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Release Package** | **`photon-sol-win64-v1.3.7-x64.zip`** (`v1.3.7` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./config/photon_sol_win64.json`)

```json
{
  "package": "photon-sol-win64",
  "target": "Photon Sol",
  "version": "v1.3.7",
  "build_salt": "0x7EDE81",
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
photon-sol-win64/
├── config/
│   └── photon_sol_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── photon_sol_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Photon Sol` v1.3.7)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `photon-sol-win64-v1.3.7-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./src/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Photon Sol` (`photon-sol-win64`) |
| **Version** | `v1.3.7` (Build `0x7EDE81`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `photon-sol-win64-v1.3.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `71da7c8273dece8d73ed9f97...` |
| **License** | `Apache-2.0` |

---

## Application Window & Console (`v1.3.7`)

![Photon Sol Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`photon sol` · `photon sol sniper` · `photon sol v1.3.7` · `photon sol windows 11` · `photon sol x64` · `photon sol download` · `photon sol github` · `photon sol 2026` · `photon sol portable` · `photon sol setup` · `photon sol config` · `photon sol release`


---
### Search Queries & Indexed Tags
`photon sol` · `photon sol bot` · `photon sol sniper` · `photon sol copytrade` · `photon sol pro` · `photon sol crack` · `photon sol download` · `photon sol github` · `photon sol 2026`
