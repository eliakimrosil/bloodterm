# BloodTerm

A native GPU terminal emulator written in [Blood](https://blood-lang.org) on Blood's `ui.terminal`, `vt`, and `pty` stack, running natively on **Xorg (X11)** and **Wayland** while reading your existing Kitty configuration and live desktop theme directly.

## Features

- **Kitty Config & Live Theme Hot-Reload:** Reads `~/.config/kitty/kitty.conf` and `include`d theme files (`current-theme.conf`) for `font_family`, `bold_font`, `italic_font`, `bold_italic_font`, `font_size`, `scrollback_lines`, `window_padding_width`, `cursor_shape`, `cursor_blink_interval`, `copy_on_select`, `background_opacity`, `inactive_text_alpha`, `tab_bar_edge`, `confirm_os_window_close`, `shell`, 16-color ANSI palette, foreground/background, cursor, selection, URL, and tab bar colors. Watches config mtimes and hot-reloads live without restarting.
- **4-Face Typography & Dynamic DPI:** Resolves genuine Regular, Bold, Italic, and Bold-Italic font faces (via explicit config keys or `fc-match`) and refreshes cell metrics automatically when moved across monitors with different DPI scales.
- **Split Panes & Tabs:** Zero-chrome edge-to-edge canvas for a single pane; Kitty-style vertical (`Columns`) and horizontal (`Rows`) splits per tab with active border indicator and inactive pane dimming; optional top or bottom tab bar when 2+ tabs are open (preserving per-pane CWD via OSC 7 and titles via OSC 0/2).
- **Event-Driven POSIX PTYs & Zero-Idle Wakeups:** Registers every live PTY fd directly on the event loop (`sh.fd`), detects password-input line modes (`tcgetattr` ECHO off), and pauses cursor-blink ticks when the window is unfocused.
- **Modern Terminal Protocol Support:**
  - Kitty Graphics Protocol (inline images & animations uploaded to GPU textures)
  - Interactive Find bar (`Ctrl+Shift+F`), safe paste guard, OSC 52 clipboard sync, OSC 8 clickable links
  - Pointer-anchored right-click context menu & optional close confirmation (`confirm_os_window_close`)

## CLI Usage

```bash
bloodterm [--directory <dir> | -d <dir>] [--title <title> | -T <title>] [-e <cmd> [args...] | -- <cmd> [args...]]
```

## Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+Enter` / `Ctrl+Shift+D` | Split pane side-by-side |
| `Ctrl+Shift+E` | Split pane top/bottom |
| `Ctrl+Shift+]` / `Ctrl+Shift+[` | Next / previous split pane |
| `Ctrl+Shift+L` | Toggle split layout (Columns / Rows) |
| `Ctrl+Shift+T` | New tab (inherits active pane CWD) |
| `Ctrl+Shift+W` | Close active pane (closes tab if last pane) |
| `Ctrl+Tab` / `Ctrl+Shift+Right` | Next tab |
| `Ctrl+Shift+Tab` / `Ctrl+Shift+Left` | Previous tab |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy selection / Paste clipboard |
| `Ctrl+Shift+F` | Open Find bar |
| `Ctrl+Shift++` / `Ctrl+Shift+-` | Increase / decrease font size |
| `Ctrl+Shift+0` / `Ctrl+Shift+Backspace` | Reset font size |
| `Ctrl+Shift+F5` | Reload `kitty.conf` and theme |
| `Shift+PageUp` / `Shift+PageDown` | Scrollback page up / down |

## Install on Arch Linux (`x86_64` & `aarch64`)

A self-contained `PKGBUILD` (downloading verified Blood `0.0.27` and `wgpu-native` v29.0.1.1 archives) is included:

```bash
git clone https://github.com/eliakimrosil/bloodterm && cd bloodterm
makepkg -si
```

> **Note:** Blood's Linux GPU renderer uses Vulkan (`vulkan-icd-loader` + a Vulkan driver such as `vulkan-intel`, `vulkan-radeon`, `nvidia-utils`, or `vulkan-swrast`). On `x86_64`, Blood requires an `x86-64-v3`/AVX2 CPU.

## Manual Build & Test

```bash
# Install Arch dependencies (+ your Vulkan driver)
sudo pacman -S clang lld libxcb libxkbcommon wayland freetype2 harfbuzz fontconfig vulkan-icd-loader xdg-utils

# Install Blood toolchain
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# Install wgpu-native v29 into /usr/local/{include/webgpu,lib} and run sudo ldconfig, then:
blood check
blood lint
blood test
blood build -o ./bloodterm
./bloodterm
```
