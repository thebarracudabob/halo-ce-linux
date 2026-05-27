# Halo: Combat Evolved PC on Linux — Wine + Chimera Guide

A comprehensive guide to installing and playing **Halo: Combat Evolved for PC** on Linux using **Wine** with the **Chimera** mod for modern fixes (widescreen, high FPS, controller support, bug fixes).

## Contents

- [Prerequisites](#prerequisites)
- [Overview](#overview)
- [Installation](#installation)
  - [1. Set up Wine prefix](#1-set-up-wine-prefix)
  - [2. Extract the ISO](#2-extract-the-iso)
  - [3. Install MFC42 (fixes InstallShield)](#3-install-mfc42-fixes-installshield)
  - [4. Run the Halo installer](#4-run-the-halo-installer)
  - [5. Update to version 1.10](#5-update-to-version-110)
  - [6. Register your CD key](#6-register-your-cd-key)
  - [7. Install Chimera mod](#7-install-chimera-mod)
- [Launching the Game](#launching-the-game)
  - [Terminal](#terminal)
  - [Desktop shortcut (KDE/GNOME)](#desktop-shortcut-kdegnome)
- [Chimera Configuration](#chimera-configuration)
- [Troubleshooting](#troubleshooting)
- [Removal](#removal)

## Prerequisites

- **Wine 4.0+** (recommended: Wine 9.0+)
- **winetricks** (for MFC42 dependency)
- **7z** (p7zip package for ISO extraction)
- **Halo: Combat Evolved PC ISO** (the original CD or a disc image)
- **Halo PC 1.10 patch** ([Internet Archive mirror](https://archive.org/details/halopc-patch-1.0.10))
- **Chimera** ([latest release](https://github.com/SnowyMouse/chimera/releases))

### Install system dependencies

**Debian/Ubuntu:**
```bash
sudo apt install wine winetricks p7zip-full
```

**Arch Linux:**
```bash
sudo pacman -S wine winetricks p7zip
```

**Fedora:**
```bash
sudo dnf install wine winetricks p7zip
```

**Gentoo:**
```bash
sudo emerge --ask virtual/wine app-emulation/winetricks app-arch/p7zip
```

## Overview

The installation process:

1. Create a dedicated **32-bit Wine prefix** for Halo
2. Extract the Halo ISO
3. Install Halo via Wine
4. Patch Halo to **version 1.10** (required by Chimera)
5. Register your **CD key**
6. Install **Chimera** — a `strings.dll` replacement that fixes resolutions, FOV, controllers, audio, and hundreds of bugs

The game and all tools live in the Wine prefix — nothing touches your system outside of it.

## Installation

### 1. Set up Wine prefix

Create a dedicated 32-bit Wine prefix for Halo:

```bash
export WINEPREFIX="$HOME/.wine-halo"
WINEARCH=win32 wineboot --init
```

> This creates `~/.wine-halo/` with a 32-bit Windows environment.

### 2. Extract the ISO

Extract the Halo ISO contents (don't mount — just extract):

```bash
mkdir -p /tmp/halo-install
7z x /path/to/HALO.iso -o/tmp/halo-install
```

### 3. Install MFC42 (fixes InstallShield)

The installer's CD-key validation (`PidGen.dll`) requires Microsoft MFC42:

```bash
winetricks -q mfc42
```

### 4. Run the Halo installer

```bash
cd /tmp/halo-install
wine Setup.exe
```

Follow the installer — install to the default location (`C:\Program Files\Microsoft Games\Halo`).

> The installer may show minor Wine fixme warnings — these are harmless.

### 5. Update to version 1.10

Download the [official 1.10 patch](https://archive.org/download/halopc-patch-1.0.10/halopc-patch-1.0.10.exe), then run:

```bash
wine /path/to/halopc-patch-1.0.10.exe
```

This is **required** for Chimera compatibility.

### 6. Register your CD key

Add your CD key to the Windows registry:

```bash
wine reg add "HKLM\\Software\\Microsoft\\Microsoft Games\\Halo" \
  /v "CD Key" /t REG_SZ /d "XXXXX-XXXXX-XXXXX-XXXXX-XXXXX" /f
```

Replace the `XXXXX` string with your actual CD key.

### 7. Install Chimera mod

[Chimera](https://github.com/SnowyMouse/chimera) is the definitive Halo PC enhancement — it fixes widescreen, high-FPS physics, controller support, shader bugs, mouse acceleration, and much more. All features are documented in the [project README](https://github.com/SnowyMouse/chimera).

**Download the latest release** from the [releases page](https://github.com/SnowyMouse/chimera/releases) and extract:

```bash
7z x chimera-*.7z -o/tmp/chimera
```

**Install into the Halo directory:**

```bash
HALO_DIR="$WINEPREFIX/drive_c/Program Files/Microsoft Games/Halo"

# Backup original strings.dll (if present)
[ -f "$HALO_DIR/strings.dll" ] && mv "$HALO_DIR/strings.dll" "$HALO_DIR/strings-old.dll"

# Copy Chimera files
cp /tmp/chimera/strings.dll "$HALO_DIR/"
cp /tmp/chimera/chimera.ini "$HALO_DIR/"
cp -r /tmp/chimera/fonts "$HALO_DIR/"
```

Chimera replaces `strings.dll` — Halo loads it at startup automatically.

## Launching the Game

### Terminal

Create a launch script:

```bash
#!/bin/bash
export WINEPREFIX="$HOME/.wine-halo"
cd "$WINEPREFIX/drive_c/Program Files/Microsoft Games/Halo"
exec /usr/bin/wine ./halo.exe "$@"
```

Save it as `~/halo.sh`, make executable:

```bash
chmod +x ~/halo.sh
```

Launch:

```bash
~/halo.sh
```

### Desktop shortcut (KDE/GNOME)

Create `~/.local/share/applications/halo-combat-evolved.desktop`:

```ini
[Desktop Entry]
Name=Halo: Combat Evolved
Comment=Halo: Combat Evolved PC - Running via Wine + Chimera
Exec=env WINEPREFIX=/home/youruser/.wine-halo /usr/bin/wine ./halo.exe
Path=/home/youruser/.wine-halo/drive_c/Program Files/Microsoft Games/Halo
Icon=halo-combat-evolved
Terminal=false
Type=Application
Categories=Game;ActionGame;
```

**Note:** Replace `youruser` with your actual username.

For the icon, extract it from the Halo Setup files:

```bash
icotool -x -o /tmp/halo-icon.png /path/to/iso/Setup/halo1.ico
mkdir -p ~/.local/share/icons/hicolor/48x48/apps
cp /tmp/halo-icon.png ~/.local/share/icons/hicolor/48x48/apps/halo-combat-evolved.png
```

Then refresh the desktop menu:

```bash
kbuildsycoca6   # KDE
# or
update-desktop-database ~/.local/share/applications/  # GNOME
```

## Chimera Configuration

Chimera is configured via `chimera.ini` in the Halo directory. Key settings:

```ini
[Video]
width=1920
height=1080
windowed=0
vsync=1

[Controller]
enabled=1

[Misc]
console=1
fov=90
```

In-game commands (open console with `~`):

| Command | Effect |
|---------|--------|
| `chimera_show_fps 1` | Show FPS counter |
| `chimera_fov 90` | Set field of view |
| `chimera_widescreen_fix 1` | Fix HUD scaling for widescreen |
| `chimera_block_mouse_acceleration 1` | Disable built-in mouse accel |
| `chimera_throttle_fps 60` | Cap framerate |
| `chimera_uncap_cinematic 1` | Unlock cutscene framerate |

See the full `chimera.ini` for all options.

## Troubleshooting

### "Failed to load PidGen.dll" during install

Install MFC42 and retry:

```bash
winetricks -q mfc42
```

### Game launches but no window appears

Ensure you `cd` to the game directory before running `halo.exe` — the game has relative path dependencies:

```bash
cd "$WINEPREFIX/drive_c/Program Files/Microsoft Games/Halo"
wine ./halo.exe
```

### Black screen or graphical glitches

Try setting the game to windowed mode in `chimera.ini`:

```ini
[Video]
windowed=1
```

Or change the renderer with:

```bash
winetricks dxvk     # Install DXVK for DirectX 9→Vulkan
```

### MIDI audio warning

The `No software synthesizer midi port found` warning is harmless. Halo's MIDI music requires a synth — install one if you want music:

```bash
# Install FluidSynth + soundfont
# Debian/Ubuntu: sudo apt install fluidsynth fluid-soundfont-gm
# Then configure wine to use it
```

### Chimera error on launch

If Chimera reports errors, ensure Halo is patched to **1.10** and `strings.dll` is the Chimera one (not the original). Check the version:

```bash
strings "$HALO_DIR/halo.exe" | grep "1\.0\."
# Should show 1.0.10.0621 or similar
```

## Removal

### Option A: Full removal (delete Wine prefix)

```bash
rm -rf "$HOME/.wine-halo"
rm -f "$HOME/halo.sh"
rm -f "$HOME/.local/share/applications/halo-combat-evolved.desktop"
```

Completely removes Halo, Wine prefix, and desktop entry.

### Option B: Remove just Chimera (keep vanilla Halo)

```bash
HALO_DIR="$HOME/.wine-halo/drive_c/Program Files/Microsoft Games/Halo"
rm -f "$HALO_DIR/strings.dll"       # Chimera
rm -f "$HALO_DIR/chimera.ini"
rm -rf "$HALO_DIR/fonts"
# Restore original
[ -f "$HALO_DIR/strings-old.dll" ] && mv "$HALO_DIR/strings-old.dll" "$HALO_DIR/strings.dll"
```

### Option C: Uninstall Halo only (keep Wine prefix)

```bash
rm -rf "$HOME/.wine-halo/drive_c/Program Files/Microsoft Games/Halo"
wine reg delete "HKLM\\Software\\Microsoft\\Microsoft Games\\Halo" /f
rm -f "$HOME/halo.sh"
rm -f "$HOME/.local/share/applications/halo-combat-evolved.desktop"
```

## Credits

- **[Chimera](https://github.com/SnowyMouse/chimera)** — SnowyMouse and contributors (GPL-3.0)
- **Halo: Combat Evolved** — Bungie / Gearbox Software / Microsoft
- **Wine** — WineHQ contributors
