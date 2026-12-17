![VerseForge UI Banner](/assets/banner.png)

<p align="center">
  <img src="/assets/logo.png" alt="VerseForge UI Logo" width="120" />
</p>

<h1 align="center">VerseForge UI</h1>

<p align="center">
  A modular, production-ready library of UI widgets and gameplay systems written in <strong>Verse</strong> for <strong>Unreal Editor for Fortnite (UEFN)</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-UEFN%20%2F%20Verse-blueviolet" alt="UEFN / Verse" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
  <img src="https://img.shields.io/badge/Architecture-Modular%20Devices-blue" alt="Modular Architecture" />
</p>

---

## Overview

**VerseForge UI** provides clean, decoupled, designer-friendly Verse `creative_device` modules that eliminate repetitive boilerplate in UEFN projects. Every module separates core state and validation logic from presentation, exposes `@editable` properties for fast tuning in the UEFN Details panel, and provides public APIs and `event` signals so you can connect either Creative devices or custom Verse UI.

---

## Modules Included

| Module | Category | Description |
| :--- | :--- | :--- |
| [`verse_forge_toast_ui`](src/UI/verse_forge_toast_ui.verse) | **UI** | Per-player, overlap-safe toast & alert banner with title, subtitle, duration, and 4 style presets (`Info`, `Success`, `Warning`, `Alert`). |
| [`verse_forge_vote_system`](src/Gameplay/verse_forge_vote_system.verse) | **Gameplay** | Multi-option voting & round-decision manager with vote switching rules, tie-breaker strategies, Creative button/trigger hooks, and live tally events. |
| [`verse_forge_shop_controller`](src/Gameplay/verse_forge_shop_controller.verse) | **Gameplay** | Virtual item & currency shop controller with configurable catalog entries, balance tracking, purchase limits, cooldowns, and `item_granter_device` support. |
| [`verse_forge_module_template`](templates/verse_forge_module_template.verse) | **Template** | Standardized boilerplate for creating new VerseForge UI modules with lifecycle cleanup and public events. |

---

## Folder Structure

```text
VerseForge-UI/
├── assets/
│   ├── banner.png                            # Repository header banner (placeholder)
│   └── logo.png                              # Project logo (placeholder)
├── docs/
│   └── QUICK_START.md                        # Step-by-step UEFN import & setup guide
├── src/
│   ├── Gameplay/
│   │   ├── verse_forge_shop_controller.verse # Virtual currency & shop logic controller
│   │   └── verse_forge_vote_system.verse     # Multi-option voting & tie-breaker manager
│   └── UI/
│       └── verse_forge_toast_ui.verse        # Styled per-player toast notification UI
├── templates/
│   └── verse_forge_module_template.verse     # Boilerplate for new Verse modules
├── .gitignore                                # UEFN / Verse temporary & build exclusions
├── LICENSE                                   # MIT License
└── README.md                                 # Project documentation
```

---

## Quick Setup in UEFN

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-owner>/VerseForge-UI.git
   ```
2. Copy the desired `.verse` files from `src/UI/` and `src/Gameplay/` into your UEFN project's Verse source directory.
3. Build Verse in UEFN (**Verse -> Build Verse Code** or `Ctrl + Shift + B`).
4. Drag the compiled `creative_device` assets into your level and configure their `@editable` fields.

For detailed walkthroughs and device wiring instructions, see **[docs/QUICK_START.md](docs/QUICK_START.md)**.

---

## Usage Examples

### Toast Notification UI (`verse_forge_toast_ui`)

```verse
# Default duration & style
ToastUI.ShowToastDefault(TargetPlayer, "Checkpoint Reached!")

# Custom duration and Success theme
ToastUI.ShowToast(TargetPlayer, "Round Won", 4.0, ?Style := toast_style.Success)

# Title + subtitle with Warning theme
ToastUI.ShowToastWithSubtitle(TargetPlayer, "Storm Closing", "Move to the safe zone.", 5.0, ?Style := toast_style.Warning)

# Manual dismissal or full reset
ToastUI.HideToast(TargetPlayer)
ToastUI.ClearAllToasts()
```

### Multi-Option Vote System (`verse_forge_vote_system`)

```verse
# Start a vote session and listen for completion
VoteSystem.StartVote()
Result := VoteSystem.VoteCompletedEvent.Await()
if (WinningIdx := Result.WinnerIndex?):
    # Handle winning option Result.WinnerLabel
```

### Virtual Shop Controller (`verse_forge_shop_controller`)

```verse
# Attempt a purchase by item ID and notify the player via ToastUI
Purchase := ShopController.TryPurchaseById(BuyerAgent, "speed_boost")
if (TargetPlayer := player[BuyerAgent]):
    case (Purchase.Status):
        purchase_status.Success =>
            ToastUI.ShowToastDefault(TargetPlayer, "Purchased {Purchase.DisplayName}!", ?Style := toast_style.Success)
        purchase_status.InsufficientFunds =>
            ToastUI.ShowToastDefault(TargetPlayer, "Not enough currency!", ?Style := toast_style.Alert)
        purchase_status.OnCooldown =>
            ToastUI.ShowToastDefault(TargetPlayer, "Item is on cooldown.", ?Style := toast_style.Warning)
        purchase_status.PurchaseLimitReached =>
            ToastUI.ShowToastDefault(TargetPlayer, "Purchase limit reached.", ?Style := toast_style.Warning)
        purchase_status.InvalidItem =>
            ToastUI.ShowToastDefault(TargetPlayer, "Invalid shop item.", ?Style := toast_style.Alert)
```

---

## Roadmap

- [x] Styled per-player Toast Notification UI (`verse_forge_toast_ui`)
- [x] Multi-option Voting & Tie-Breaker System (`verse_forge_vote_system`)
- [x] Virtual Currency & Item Shop Controller (`verse_forge_shop_controller`)
- [ ] Interactive Shop Catalog UI Widget (`verse_forge_shop_ui`)
- [ ] Live Voting Poll HUD Overlay (`verse_forge_vote_ui`)
- [ ] Round Timer & Scoreboard HUD Widgets

---

## Contributing

Contributions are welcome! To add a widget, gameplay system, or improvement:

1. Start from [`templates/verse_forge_module_template.verse`](templates/verse_forge_module_template.verse) to keep naming, documentation comments, and cleanup patterns consistent.
2. Ensure all `@editable` properties and `<public>` functions have clear comments.
3. Verify your Verse code compiles cleanly in UEFN without errors.
4. Keep all code, comments, and documentation free of personal or machine-specific information.
5. Open a Pull Request describing the module and how creators can wire it up.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for full details.

