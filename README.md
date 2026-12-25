# Soạn Nôm

Type Chữ Nôm (𡨸喃) from Telex in any app, on macOS, Windows and Linux. Made by [Nôm Na Việt](https://nomnaviet.com).

Type a word in Telex (`vieejt`), and pick its Nôm character from the list: Space takes the first, 1–9 pick by number, the arrows move and turn pages, Esc puts the list away. After a word, it suggests the characters that often come next, picked the same way. Syllables, toneless typing and compounds all work, on the Nôm Na Việt dictionary.

It learns: two picks put a character first, and a phrase you picked part by part is offered whole the next time. Your picks stay on your computer.

## Keys

| Key | What it does |
|---|---|
| Space | Take the highlighted candidate; a whole phrase typed at once (`tooiddi`) is offered whole |
| 1–9, arrows | Pick by number; move and turn pages |
| Enter | Keep what you typed as quốc ngữ |
| Esc | Put the list away |
| `[` or `]` | Take only the first or the last character of a compound |
| Tap left Shift | Latin, and again to go back to Nôm |
| Tap right Shift | Quốc ngữ in Telex, and again to go back to Nôm |
| Ctrl + `.` | Full-width punctuation 。，「」 on or off |
| Ctrl + Delete (macOS: Shift + Delete) | Forget the highlighted pick |

This repository holds the downloads only. The same input method is also in the [Nôm Na Việt app](https://nomnaviet.com) for iPhone and Android, and in the [Soạn Nôm IME](https://chromewebstore.google.com/detail/kmlmnpafcnomgnbpobldglokdhepembe) Chrome extension.

## Soạn Nôm or rime-nom-viet?

Both type Nôm from Telex. Pick by whether you already use RIME:

- **Soạn Nôm** (this repo) is a complete input method: one installer per system, nothing else to set up, the same keys and next-word suggestions as the Nôm Na Việt app and the Chrome extension. For most people.
- **[rime-nom-viet](https://github.com/nomnaviet/rime-nom-viet)** is a schema for the [RIME](https://rime.im) input method engine (Squirrel on macOS, Weasel on Windows, ibus-rime or fcitx5-rime on Linux, Trime on Android). Use it if you already type with RIME, want to change its settings or dictionary yourself, or want it next to other RIME schemas. It is MIT-licensed and open source.

## Download

From the [latest release](https://github.com/nomnaviet/soan-nom/releases/latest):

| System | File |
|---|---|
| macOS 12 or later | `SoanNom-<version>.dmg` |
| Windows 10 or 11 (64-bit) | `SoanNom-Setup-<version>.exe` |
| Ubuntu, Debian (22.04 / 12 or later) | `ibus-nom_<version>_amd64.deb` (ARM: `_arm64.deb`) |
| Fedora and other RPM systems | `ibus-nom-<version>.x86_64.rpm` (ARM: `.aarch64.rpm`) |

`SHA256SUMS` in each release lists every file's checksum.

## Install

### macOS

1. Open the `.dmg` and double-click **Nôm**. If macOS asks whether to open an app downloaded from the internet, choose Open.
2. Choose **Install**. Nôm goes into your own Input Methods folder (no password needed) and joins the input menu.
3. Switch to it from the input menu or with Control-Space. You can eject the disk image.

If Nôm isn't in the input menu yet, add it in System Settings → Keyboard → Text Input → Edit → + → Vietnamese → Nôm. Installing a newer version the same way replaces the old one.

### Windows

1. Run `SoanNom-Setup-<version>.exe`. Windows may warn about an unknown publisher (the installer is not code-signed yet): choose More info → Run anyway.
2. Switch to Nôm with Windows+Space. It is listed under Vietnamese, which the installer adds if you did not have it.

Apps that were already open pick Nôm up once you reopen them. Both 64-bit and 32-bit apps are supported. Uninstall from Settings → Apps.

### Linux (IBus)

```sh
sudo apt install ./ibus-nom_<version>_amd64.deb      # Ubuntu, Debian
sudo dnf install ./ibus-nom-<version>.x86_64.rpm     # Fedora
ibus restart
```

Then add it: GNOME Settings → Keyboard → Input Sources → + → Vietnamese → Nôm (other desktops: `ibus-setup` → Input Method → Add). Switch with Super+Space.

### Fonts

Soạn Nôm installs the NomNaTong fonts (Nom Na Tong, NomNaTong Fill, NomNaTong Fill2) along with the input method, so apps can draw the characters you type, including rare ones. A font you installed yourself is kept.

On Windows, private-use (PUA) characters draw only where the app's font is set to **Nom Na Tong** (in Word, Notepad's font settings, and so on): Windows apps, browsers included, never look for another font for them. macOS and Linux draw them in any app.

## Problems and ideas

Write to support@nomnaviet.com, or open an issue here.
