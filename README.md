# icPA - Drawing Toolbar for NinjaTrader 8

[![NinjaTrader 8](https://img.shields.io/badge/Platform-NinjaTrader%208-black.svg)](https://ninjatrader.com)
[![License: Personal Use](https://img.shields.io/badge/License-Personal%20Use-6E6E6E.svg)](#license)
[![Support: Buy Me a Coffee](https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/icpriceaction)
[![YouTube Guide](https://img.shields.io/badge/YouTube-Watch%20Walkthrough-red.svg)](https://youtube.com/@icPriceAction)
[![Website](https://img.shields.io/badge/Website-icpriceaction.com-111213.svg)](https://icpriceaction.com)

A specialized Indicator engineered for trading. It puts your chosen drawing tools one click away, in a toolbar that floats on the chart or docks in the chart window's own toolbar, with optional buttons to hide/show or delete all your hand-made drawings.

---

## 📺 Video Walkthrough & Setup

Watch the complete breakdown of parameters, price action context, and chart examples on YouTube:

[![Watch the Video](assets/preview.png)](https://youtu.be/N_WuasN0TNM)

> **[▶ Click here to watch the full YouTube walkthrough](https://youtu.be/N_WuasN0TNM)**

---

## 🆕 What's New in v1.2.0

- **Toolbar Position (1–5):** choose where the docked toolbar sits among your icPA tools in the chart toolbar (1 is leftmost). Tools with the same number keep a fixed order, and non-icPA toolbar items are never moved.
- **Shared icPA look:** the docked grip and spacing now match the other icPA toolbar tools, and the divider before the hide/show and delete buttons is replaced by a small gap.

---

## ☕ Support the Project

All tools by **icPriceAction** are **100% free and open-source for personal trading use**. There are no paywalls, subscriptions, or locked features and there never will be!

Developing, optimizing for zero latency on multiple charts/instruments, and maintaining documentation and releases takes a **considerable amount of personal time and ongoing effort**. 

If this tool saves you screen time, improves your execution, or cleans up your charts, buying a coffee is the best way to support continued development:

<p align="left">
  <a href="https://buymeacoffee.com/icpriceaction" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" width="190">
  </a>
</p>

> **[☕ Support Development on Buy Me a Coffee](https://buymeacoffee.com/icpriceaction)**

---

## ⚡ Key Features

- **Your tools, your order:** Right-click the grip and choose **Configure tools...** to pick any drawing tool from the chart's drawing tools menu (including third-party ones) and set the order they appear in. Click a button to start drawing.
- **Saved setups:** Save your tool list under a name and load it on any chart, or save it as your Default so every toolbar you add starts with it. Setups are stored outside the workspace, and the last list you applied is always kept as "Last used".
- **Docked or floating:** Dock the toolbar in the chart window's toolbar (shown only while its own chart tab is selected), or float it on the chart panel, drag it anywhere inside the panel, and drag it past the edge to move it to another panel.
- **Hide/show and delete all drawings:** Optional buttons hide, then restore, all hand-made drawings on the chart, or delete them after a confirmation. Global drawings and drawings created by indicators or strategies are never touched, delete keeps locked drawings, and hide/show only restores the drawings it hid. The hidden state is saved with the workspace.
- **PATS & Context Aligned:** Designed for Price Action principles (Mack / Thomas Wade) and disciplined futures execution: mark trend lines, channels and key levels without hunting through menus.
- **Zero Chart Lag:** Native C# with no per-bar or per-frame work, so it adds no load to high-frequency 2000-tick ES/MES charts.
- **Clean Visuals:** Uses NinjaTrader's own theme colors and icons, so it blends into your chart and toolbar without clutter.
- **Fully Customizable:** Configure docking, offset, layout and the optional buttons via the native NT8 settings panel.

---

## ⚠️ Prerequisites & Data Requirements

- Works on any chart, instrument and bar type. No Tick Replay, Level 2 data or special Calculate mode needed.
- NinjaTrader 8.1 or later.
- The hide/show and delete button icons use the Segoe Fluent Icons (Windows 11) or Segoe MDL2 Assets (Windows 10) font, both included with Windows.

---

## 📥 Installation Guide

1. Head to the **[Releases](https://github.com/icPriceAction/drawing-toolbar/releases)** tab of this repository.
2. Download the latest release `.zip` file.
   - *Note: Do NOT extract or unzip the file.*
3. Open **NinjaTrader 8**.
4. In the Control Center, navigate to:
   `Tools` ➔ `Import` ➔ `NinjaScript Add-On...`
5. Select the downloaded `.zip` file and click **Open**.
6. A success dialog will appear confirming the tool has been imported.
7. Open any chart, press `Ctrl + I`, find **icPA - Drawing Toolbar** in the **icPA** folder, and add it.

### Using the toolbar

- **Click** a tool button to start drawing with that tool.
- **Right-click** the grip (the three dots) and choose **Configure tools...** to pick the tools and their order.
- **Double-click** the grip to open the indicator properties.
- **Floating mode:** drag the grip to move the toolbar; drag it off the panel to move it to another panel.

### Saved setups

In the **Configure tools...** window, the **Saved setups** box lets you:

- **Save:** type a name and press **Save** to keep the list on the right.
- **Load:** pick a setup and press **Load**, then **OK** to apply it to this toolbar. **Built-in** restores the original tool list.
- **Save as default:** toolbars you add to a chart from now on start with this list. Toolbars already on your charts keep their own list.
- **Delete:** removes a saved setup.
- **Last used:** saved automatically every time you press **OK**, so you can always get your latest list back.

Setups are stored in `Documents\NinjaTrader 8\templates\icPA\DrawingToolbar`, outside your workspaces. A toolbar's current list is still saved with the workspace, so save your workspace after changing it.

---

## ⚙️ Parameters & Configuration

| Parameter | Group | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| Dock in chart toolbar | 1. General | Boolean | True | Show the toolbar in the chart window's toolbar instead of floating on the chart. |
| Toolbar offset (px) | 1. General | Integer (0–3000) | 20 | Space to the left of the docked toolbar, to push it further right in the chart window's toolbar. Added to the standard 8 px gap; doesn't affect ordering. Shown only when docked. |
| Toolbar Position | 1. General | Dropdown (1–5) | 1 | Where this tool sits in the chart toolbar among the icPA tools: 1 is first (leftmost), 5 is last. Tools with the same number keep a fixed order. Shown only when docked. |
| Buttons per column | 1. General | Integer (1–50) | 5 | Number of tool buttons stacked in each column of the floating toolbar. Shown only when floating. |
| Visible only when chart is focused | 1. General | Boolean | False | Hide the floating toolbar while the chart window is not the active window. Shown only when floating. |
| Show hide/show drawings button | 1. General | Boolean | True | Adds a button that hides, then restores, all hand-made drawings on this chart. Global drawings are not affected. |
| Show delete all drawings button | 1. General | Boolean | True | Adds a button that deletes all hand-made drawings on this chart after confirmation. Global and locked drawings are kept. |

**Tools on the toolbar** are set in the **Configure tools...** window (right-click the grip), not in the properties panel. New toolbars start with your saved Default setup if you have one; otherwise with the built-in tools: Line, Ray, Extended Line, Horizontal Line, Vertical Line, Fibonacci Retracements, Fibonacci Extensions, Rectangle, Ellipse, Text.

---

## 📝 Changelog

- **v1.2.0** (2026-12-22) - New Toolbar Position setting (1–5) to order the docked toolbar among icPA tools; docked grip and spacing aligned with the other icPA toolbar tools; divider replaced by a 12 px gap.
- **v1.1.0** - Initial public release. Cleaned and optimized by icPriceAction. Adds saved tool setups (save, load, save as default, delete, automatic "Last used").
- **v1.0.1** - Tool lists in "Configure tools..." scroll when long; the window sizes itself to its content.
- **v1.0.0** - Drawings hidden by the toolbar are shown again when it is removed or the hide/show button is turned off; Segoe Fluent Icons with Segoe MDL2 fallback for action buttons; code cleanup.
- **v0.3.1** - Delete confirmation states that deleting cannot be undone.
- **v0.3.0** - Optional hide/show and delete-all drawing buttons; hidden state saved with the workspace.
- **v0.2.1** - Fixed a compile error in the theme resource helper.
- **v0.2.0** - Rewrite; "Configure tools..." window to choose and order tools; safer tool loading and cleanup.
- **v0.1.0** - Initial version: floating toolbar with optional docking in the chart window's toolbar.

---

## 🐛 Bug Reports & Feature Requests

Found an issue or have an enhancement idea?
Please submit an issue on the [Issues tab](https://github.com/icPriceAction/drawing-toolbar/issues).

---

## License

Free for personal trading use. Commercial resale, redistribution, or repackaging is strictly prohibited. See [LICENSE](LICENSE).

---

## ⚖️ Disclaimer

Futures trading involves substantial risk of loss and is not suitable for every investor. All indicators, drawing tools, strategies, and documentation provided by **icPriceAction** are for educational and analytical purposes only. Nothing herein constitutes financial or investment advice. Automated strategies can lose money and may behave differently in live markets than in simulation or backtests.

NinjaTrader® is a registered trademark of NinjaTrader, LLC. icPriceAction is an independent developer with no official affiliation to NinjaTrader, LLC.