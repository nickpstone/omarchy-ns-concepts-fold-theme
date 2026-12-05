# NS Concepts — Omalauncher Theme (Pixel 11 Pro Fold)

Dark Omarchy / Omalauncher theme built from the NS Concepts brand kit (night ground `#0a0f2e`, indigo surfaces `#161d47`, lime accent `#d2ff52`, teal `#2db6c9`), re-engineered specifically for the **Google Pixel 11 Pro Fold** dual displays.

## Foldable Dual-Safe Wallpaper Geometry

All four wallpapers are rendered at **`2260 × 2342`**:

- **Inner screen (`2076 × 2152`):** matches the `0.965:1` unfolded aspect ratio 1:1 — the entire canvas is visible edge-to-edge.
- **Cover screen (`1080 × 2342`):** Omalauncher's `wallpaperCrop` takes the centered `1080 × 2342` column at native vertical resolution. Every focal mark, headline, and brand lockup sits inside the cover-safe center column (above Omalauncher's bottom prompt bar and below the status bar), while halftone networks and circuit traces extend seamlessly across both wings when unfolded.

| Wallpaper | Description |
|---|---|
| `1-network.png` | Centered halftone redraw of the NS Concepts mark on indigo, expanding into subtle wing satellite nodes when unfolded. |
| `2-connect-automate-own-it.png` | Editorial `CONNECT / AUTOMATE / OWN IT.` poster framed by a full-bleed halftone constellation. |
| `3-private-ai-night.png` | Deep OLED night ground (`#0a0f2e`) with centered lime vault node, orthogonal teal circuits, and *"Your data stays inside your walls."* |
| `4-logo.png` | Centered NS Concepts logo inside a dual-ring circular halftone halo (inner ring on cover, outer orbital ring when unfolded). |

## Installing on Omalauncher (Pixel 11 Pro Fold)

### Option 1 — Direct copy into Omalauncher's Linux environment
Copy this folder (or extract `ns-concepts-omalauncher-fold.tar.gz`) into `~/.config/omarchy/themes/ns-concepts-fold/` inside Omalauncher's Linux environment, then pick **Ns Concepts Fold** in Omalauncher **Settings → Theme**.

### Option 2 — One-tap GitHub install in Omalauncher
Push this directory to a public GitHub repo (e.g., `github.com/nickpstone/omarchy-ns-concepts-fold-theme`) and paste that URL in Omalauncher's **Themes → Install from GitHub**.

## Rebuilding from source

The generator lives alongside the desktop theme in `~/Projects/nsconcepts-omarchy-theme/`:

```bash
cd ~/Projects/nsconcepts-omarchy-theme
./build-fold.sh
```
