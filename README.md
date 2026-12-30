# BloodTerm

A native GPU terminal emulator written in [Blood](https://blood-lang.org) on Blood's `ui.terminal`, `vt`, and `pty` stack, designed to read your existing Kitty configuration and live desktop theme directly.

## Features

- **Kitty Config & Live Theme Hot-Reload:** Reads `~/.config/kitty/kitty.conf` and `include`d theme files (such as `current-theme.conf`) for font family/size, scrollback depth, window padding, 16-color ANSI palette, foreground/background, cursor, selection, URL, and tab bar colors. Watches config mtimes every second and updates open tabs live without restarting.
- **Zero-Chrome Canvas & Tab Bar:** Renders edge-to-edge terminal cells when a single tab is open and reveals a compact Kitty-styled bottom tab bar automatically when 2 or more tabs are open (preserving per-tab CWD via OSC 7 and titles via OSC 0/2).
- **Event-Driven POSIX PTYs:** Registers each live PTY file descriptor directly on the event loop (`sh.fd`) for zero-polling idle wakeups, with `TERM=xterm-256color`, `COLORTERM=truecolor`, and automatic password-prompt line-mode detection (`tcgetattr` ECHO off).
- **Modern Terminal Protocol Support:**
  - Kitty Graphics Protocol (inline images and animations uploaded to GPU textures via `feed_local_deferred` and `sync_gpu_media`)
  - Interactive Find bar (`Ctrl+Shift+F`), scrollback search, and clear scrollback
  - Safe paste guard for multi-line / bracketed paste, OSC 52 clipboard sync, and OSC 8 clickable links
  - Pointer-anchored right-click context menu (Copy, Paste, Find, Clear Scrollback, Tabs, Zoom, Reload Config)

## CLI Usage

```bash
bloodterm [--directory <dir> | -d <dir>] [--title <title> | -T <title>] [-e <cmd> [args...] | -- <cmd> [args...]]
```

- `-d`, `--directory`, `--working-directory`, `--directory=<dir>`: Initial working directory
- `-T`, `--title`: Override window title
- `-e`, `--`: Execute a command directly instead of the default login shell (`$SHELL`)

## Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+T` | New tab (inherits active tab CWD) |
| `Ctrl+Shift+W` | Close active tab |
| `Ctrl+Tab` / `Ctrl+Shift+Right` | Next tab |
| `Ctrl+Shift+Tab` / `Ctrl+Shift+Left` | Previous tab |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy selection / Paste clipboard |
| `Ctrl+Shift+F` | Open Find bar |
| `Ctrl+Shift++` / `Ctrl+Shift+-` | Increase / decrease font size |
| `Ctrl+Shift+0` / `Ctrl+Shift+Backspace` | Reset font size |
| `Ctrl+Shift+F5` | Reload `kitty.conf` and theme |
| `Shift+PageUp` / `Shift+PageDown` | Scrollback page up / down |

## Build & Test (Arch Linux `x86_64` & `aarch64`)

Requires Blood (`0.0.27+`, `linux-x86_64` with x86-64-v3/AVX2 or `linux-arm64`), Clang 16+, `lld`, `wgpu-native` v29, and Linux desktop libraries.

```bash
# 1. Install Arch Linux dependencies (+ your Vulkan/OpenGL driver, e.g. mesa)
sudo pacman -S clang lld libxcb libxkbcommon wayland freetype2 harfbuzz fontconfig xdg-utils

# 2. Install Blood toolchain
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# 3. Install wgpu-native v29 (linux-x86_64-release or linux-aarch64-release)
#    Place lib/libwgpu_native.so in /usr/local/lib/ and include/webgpu/* in /usr/local/include/webgpu/,
#    then run: sudo ldconfig

# 4. Check, lint, test, and build
blood check
blood lint
blood test
blood build -o ./bloodterm
./bloodterm
```
