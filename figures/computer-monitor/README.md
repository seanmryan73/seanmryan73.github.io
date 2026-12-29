# BS-ComputerMonitor figures

| File | What it is |
|---|---|
| `icon.svg` | The app's icon, drawn from `src/icon_art.rs`, on its card |
| `data-path.svg` | Figure 1 on the landing page: where the app's numbers come from |
| `data-path-phone.svg` | Vertical version shown at 560 px wide or less |
| `data-path.png` | `data-path.svg` rendered at 1200 x 588 for the `og:image` social preview; re-render it if the figure changes |

## Accuracy

The sources come from [BS-ComputerMonitor](https://github.com/seanmryan73/BS-ComputerMonitor):
`src/collector.rs` (sysinfo; PDH `GPU Engine` counters for GPU load, VRAM and CPU clock; WMI
`MSAcpi_ThermalZoneTemperature`; process names from `src/procinfo.rs` with no process handles),
`src/fps_collector.rs` (ETW: DXGI `Present_Stop` and DxgKrnl flips) and `src/ping_collector.rs`
(`IcmpSendEcho`, 1.1.1.1 by default, every 5 s). The eight cards are in the order `src/ui/cards.rs`
draws them. The bars and lines inside the cards are illustrative, not readings, and the figure says so.
Check it against those files if a source changes.

Colours are the vault's DarkRoom palette (`Theme-Palettes-and-Templates.md`), like the site.
