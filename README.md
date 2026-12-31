# Strata

An adaptive 4-edge slide rail, visual settings studio, and keyboard launcher for Ryoku Hyperion, written in Quickshell.

## What it does

- **4-Edge Adaptive Slide Rail**: Docks cleanly on the **Left, Right, Top, or Bottom** screen edge. Adapts workspace switching (`01`, `1`, Kanji, Roman, or Dots), frameless clock typography, compact battery capsule, inline media progress with hover peek, concave docked fillets, and optional edge-reveal auto-hide to any orientation.
- **Unfolding Tray**: Slides out directly from whichever edge the rail sits on for **Overview** (clickable session Daybar timeline, 25-minute Focus Sprint, and 6-slot Specimen Disc quick controls) and **Media** (full-bleed cover art, 36-bar waveform scrubber, multi-player MPRIS switcher, and Audio Console).
- **Settings Studio & Launcher**: Lazy-loaded settings window with `Ctrl+F` search, live desktop preview, **Ryoku Live** wallpaper sync, six built-in palettes, distro or custom SVG/PNG logos, an optional 4-corner Stage Clock, `qs ipc call strata ...` hooks, and the Strata Shutter launcher.

## How you use it

Enable **Strata** in **Ryoku Settings -> Desktop -> Subshells**. Open **Strata Settings** from the gear icon to flip the rail to any edge, scroll workspaces or volume directly on the bar, or bind `qs ipc call strata setEdge ...` to compositor shortcuts.

## Why install it

Strata keeps heavy panes lazily loaded (`0%` idle telemetry polling), runs on Hyprland, Niri, and Umbriel, and adapts to light mode, dark mode, all four edges, and all four Ryoku styles.
