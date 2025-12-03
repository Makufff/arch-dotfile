# Keybindings Reference

Complete keybindings for Harukadots configuration.

---

## 🚀 Application Launchers

| Keybinding | Action |
|------------|--------|
| `SUPER + RETURN` | Launch Ghostty terminal |
| `SUPER + D` | Launch Rofi application launcher |
| `SUPER + G` | Launch Google Chrome |
| `SUPER + V` | Launch Vesktop (Discord) |
| `SUPER + C` | Launch VS Code |
| `SUPER + E` | Launch Nemo file manager |

---

## 🪟 Window Management

### Basic Controls

| Keybinding | Action |
|------------|--------|
| `SUPER + Q` | Kill active window |
| `SUPER + SHIFT + Q` | Exit Hyprland session |
| `SUPER + T` | Toggle floating mode |
| `SUPER + F` | Fullscreen (keep gaps) |
| `SUPER + SHIFT + F` | Fullscreen (no gaps) |

### Focus Movement (Vim-style)

| Keybinding | Action |ใ
|------------|--------|
| `SUPER + h` | Move focus left |
| `SUPER + j` | Move focus down |
| `SUPER + k` | Move focus up |
| `SUPER + l` | Move focus right |

### Window Resizing

| Keybinding | Action |
|------------|--------|
| `SUPER + ←` | Resize left (-40px) |
| `SUPER + →` | Resize right (+40px) |
| `SUPER + ↑` | Resize up (-40px) |
| `SUPER + ↓` | Resize down (+40px) |

### Window Movement

| Keybinding | Action |
|------------|--------|
| `SUPER + SHIFT + h` | Move window left |
| `SUPER + SHIFT + j` | Move window down |
| `SUPER + SHIFT + k` | Move window up |
| `SUPER + SHIFT + l` | Move window right |

### Mouse Bindings

| Keybinding | Action |
|------------|--------|
| `SUPER + Left Click` | Move window |
| `SUPER + Right Click` | Resize window |

---

## 💼 Workspace Management

| Keybinding | Action |
|------------|--------|
| `SUPER + 1` | Switch to workspace 1 |
| `SUPER + 2` | Switch to workspace 2 |
| `SUPER + 3` | Switch to workspace 3 |
| `SUPER + 4` | Switch to workspace 4 |
| `SUPER + 5` | Switch to workspace 5 |
| `SUPER + 6` | Switch to workspace 6 |
| `SUPER + 7` | Switch to workspace 7 |
| `SUPER + 8` | Switch to workspace 8 |
| `SUPER + 9` | Switch to workspace 9 |
| `SUPER + 0` | Switch to workspace 10 |

### Move Window to Workspace

| Keybinding | Action |
|------------|--------|
| `SUPER + SHIFT + 1-9, 0` | Move window to workspace 1-10 (silent) |

---

## 🛠️ Utilities

| Keybinding | Action |
|------------|--------|
| `SUPER + B` | Lock screen (swaylock-fancy) |
| `SUPER + SHIFT + S` | Screenshot (select area) |
| `SUPER + SHIFT + C` | Color picker (hyprPicker) |
| `SUPER + SHIFT + E` | Emoji selector / Wlogout |

---

## 🎵 Media Controls

| Keybinding | Action |
|------------|--------|
| `XF86AudioMute` | Toggle mute |
| `XF86AudioLowerVolume` | Decrease volume |
| `XF86AudioRaiseVolume` | Increase volume |
| `XF86AudioMicMute` | Toggle microphone mute |
| `XF86MonBrightnessUp` | Increase brightness |
| `XF86MonBrightnessDown` | Decrease brightness |

---

## ⌨️ Keyboard Layout

| Keybinding | Action |
|------------|--------|
| `Caps Lock` | Switch keyboard layout (US ↔ Thai) |

---

## 👻 Ghostty Terminal

| Keybinding | Action |
|------------|--------|
| `Ctrl + Shift + t` | New tab |
| `Ctrl + Shift + w` | Close tab/window |
| `Ctrl + Shift + n` | New window |
| `Ctrl + Shift + c` | Copy to clipboard |
| `Ctrl + Shift + v` | Paste from clipboard |

---

## 📝 Notes

- **SUPER** key is typically the Windows/Command key
- Window resizing uses arrow keys with SUPER modifier
- Focus and movement use Vim-style hjkl keys
- Workspace switching supports gestures (swipe enabled)

---

## Configuration Files

- Main Hyprland config: `.config/hypr/hyprland.conf`
- Keybindings: `.config/hypr/keybindings.conf`
- Ghostty config: `.config/ghostty/config`
