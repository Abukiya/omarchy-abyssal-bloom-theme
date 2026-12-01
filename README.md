# Abyssal Bloom

A low-glare dark theme for [Omarchy](https://omarchy.org/) inspired by the deep oceanic abyss, illuminated with bioluminescent teal and living coral accents.

![Abyssal Bloom Preview](preview.png)

## Installation

Install directly from GitHub using the Omarchy CLI:

```bash
omarchy theme install https://github.com/Abukiya/omarchy-abyssal-bloom-theme
```

Update later with:

```bash
omarchy theme update
```

> **Note:** Replace `Abukiya` above if you fork or host this repository under a different GitHub account.

## Palette

Defined in [`colors.toml`](colors.toml) so Omarchy automatically themes Hyprland, Omarchy Shell, Alacritty, Kitty, Ghostty, Foot, Neovim (`aether.nvim`), Helix, Btop, Chromium, Obsidian, and VS Code.

| Role | Hex | Notes |
| --- | --- | --- |
| Background | `#0b1622` | Deep pelagic navy |
| Dark Background | `#08101a` | Abyssal basin |
| Darker Background | `#050a10` | Trench shadow |
| Lighter Background | `#122436` | Elevated panels & cards |
| Selection | `#1b364d` | Deep ocean slate highlight |
| Muted | `#2f4e66` | Subtle dividers |
| Foreground | `#d2ebf0` | Soft seafoam mist |
| Dark Foreground | `#5e8099` | Comments & secondary text |
| Accent / Cyan | `#2ce6d0` | Bioluminescent teal |
| Red (Coral) | `#ff6f69` | Living coral alerts & highlights |
| Green | `#4ee2a6` | Bioluminescent seafoam |
| Yellow | `#f2cf7e` | Lanternfish gold |
| Blue | `#58a6ff` | Pelagic sapphire |
| Magenta | `#c792ea` | Deep-sea violet |

- **Hyprland active border:** 45° gradient from `#2ce6d0` to `#ff7e6d`
- **Icons:** `Yaru-prussiangreen-dark` ([`icons.theme`](icons.theme))
- **Keyboard RGB:** `#2ce6d0` ([`keyboard.rgb`](keyboard.rgb))

## Wallpapers

Three 16:9 dark oceanic wallpapers are included in [`backgrounds/`](backgrounds/):

1. `backgrounds/1-jellyfish.jpg` — Bioluminescent deep-sea jellyfish *(default)*
2. `backgrounds/2-currents.jpg` — Abyssal teal & coral fluid light ribbons
3. `backgrounds/3-coral-trench.jpg` — Midnight volcanic trench with glowing sea fans and coral polyps

Cycle through wallpapers anytime with:

```bash
omarchy theme bg next
```

## License

- Theme configuration and documentation: [MIT](LICENSE) © 2026 Yared Gidey
- Wallpapers: Custom-generated artwork included for use with this theme.
