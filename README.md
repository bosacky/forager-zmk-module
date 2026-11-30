# Forager ZMK Module

PandaKB firmware and ZMK module for the [Forager split keyboard](https://github.com/carrefinho/forager).

Use `main` for XIAO-compatible controllers with S140 7.3.0. For a NoLogo Super nRF52840 with XIAO pinout, a `NICENANO` boot drive and S140 6.1.1, use the [super-nrf52840 branch](https://github.com/PandaKBLab/forager-zmk-module/tree/super-nrf52840).

[ZMK Studio](https://zmk.dev/docs/features/studio) is supported and enabled by default.

Featuring the awesome [zmk-rgbled-widget by caksoylar](https://github.com/caksoylar/zmk-rgbled-widget).

## Default keymap

The stock keymap (`boards/shields/forager/forager.keymap`) is a Miryoku-style Colemak-DH layout:

- Mirrored home-row mods with urob's "timeless" configuration (`balanced`, 280 ms tapping term, 150 ms prior-idle, positional hold-taps with `hold-trigger-on-release`).
- Thumbs: Space/Nav, Tab/Mouse, Ret/Sym, Bspc/Num. Chording the two thumbs on a half adds Media/Esc, Fun/Del, and the tertiary number/symbol/mouse keys.
- Layers: Base, Nav, Mouse, Media, Num, Sym, Fun. Num has digits on a numpad; Sym has the shifted symbols in the same positions.
- Mouse emulation is enabled in the left and right `.conf` files; its HID descriptor needs a one-time refresh after flashing.

## Keymap images

[PNG](keymap-drawer/forager.png) · [SVG](keymap-drawer/forager.svg)

Images are generated from the stock keymap with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) and refreshed automatically by the [draw workflow](.github/workflows/draw-keymaps.yml) whenever the keymap, physical layout or drawing config changes. To regenerate locally:

```sh
pip install keymap-drawer resvg-py
keymap -c keymap_drawer.config.yaml parse -c 10 -z boards/shields/forager/forager.keymap -o keymap-drawer/forager.yaml
keymap -c keymap_drawer.config.yaml draw -d boards/shields/forager/forager.dtsi -o keymap-drawer/forager.svg keymap-drawer/forager.yaml
python3 -c "import resvg_py; open('keymap-drawer/forager.png','wb').write(resvg_py.svg_to_bytes(svg_path='keymap-drawer/forager.svg', background='#ffffff', zoom=2))"
```

# Usage

Add these lines to `config/west.yml` in your `zmk-config` repository:

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: pandakb
      url-base: https://github.com/PandaKBLab
    - name: caksoylar
      url-base: https://github.com/caksoylar
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: main
      import: app/west.yml
    - name: forager-zmk-module
      remote: pandakb
      revision: main
    - name: zmk-rgbled-widget
      remote: caksoylar
      revision: main
  self:
    path: config
```

Then add `forager_left` and `forager_right` shields to your `build.yaml`:

```yaml
---
include:
  - board: xiao_ble//zmk
    shield: forager_left rgbled_adapter
    snippet: studio-rpc-usb-uart
  - board: xiao_ble//zmk
    shield: forager_right rgbled_adapter
```

For more information on ZMK Modules and building locally, see [the ZMK docs page on modules.](https://zmk.dev/docs/features/modules)

To customize behavior of the RGB LED, see [rgbled-widget documentation.](https://github.com/caksoylar/zmk-rgbled-widget)
