# zmk-keyboard-nibell

ZMK module with my keyboards. Each shield is in `boards/shields/<shield>/`.

| Shield | Board | Hardware |
| ------ | ----- | -------- |
| `custom_q1_super_mini_nrf52840` | `nice_nano//zmk` | [custom-q1-super-mini-nRF52840](https://github.com/Nibell/Keyboards/tree/main/custom-q1-super-mini-nRF52840) |

## custom_q1_super_mini_nrf52840

A wireless, through-hole drop-in PCB for the Keychron Q1 V2 (knob),
ISO (Nordic) layout, with a SuperMini nRF52840 (nice!nano v2 pinout) and two 74HC595 column shift registers.

PCB, BOM, case mods and build guide: [Nibell/Keyboards/custom-q1-super-mini-nRF52840](https://github.com/Nibell/Keyboards/tree/main/custom-q1-super-mini-nRF52840).

> Not yet tested on hardware. Not affiliated with Keychron.

### Usage

Needs ZMK `main` (board `nice_nano//zmk`).

With [ZMK CLI](https://github.com/zmkfirmware/zmk-cli), in your zmk-config:

```sh
zmk module add https://github.com/Nibell/zmk-keyboard-nibell main
zmk keyboard add -k custom_q1_super_mini_nrf52840 -c nice_nano@2.0.0//zmk
```

Then add `snippet: studio-rpc-usb-uart` and a `settings_reset` entry to `build.yaml`, like below. A new `zmk init` config
uses ZMK `v0.3`: change it to `main` in `config/west.yml` and in `.github/workflows/build.yml` (`build-user-config.yml@main`).

Or by hand, in `config/west.yml`:

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: nibell
      url-base: https://github.com/Nibell
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: main
      import: app/west.yml
    - name: zmk-keyboard-nibell
      remote: nibell
      revision: main
  self:
    path: config
```

and in `build.yaml`:

```yaml
include:
  - board: nice_nano//zmk
    shield: custom_q1_super_mini_nrf52840
    snippet: studio-rpc-usb-uart
  - board: nice_nano//zmk
    shield: settings_reset
```

Push, then download the `.uf2` files from the GitHub Actions run. Double-tap RESET on the SuperMini (or Fn+Esc) and
copy the `.uf2` to the USB drive. If bonds or settings are stuck, flash `settings_reset` first.

### Keymap

- ISO (Nordic) 83 keys + knob. Set the OS layout to Swedish/Nordic.
- Win layer by default. Fn+M = Mac, Fn+W = Win.
- Fn+1..5 = Bluetooth profile, Fn+0 = clear profile, Fn+U = USB, Fn+B = Bluetooth.
- Hold Fn+Del for 2 s = off. Any key turns it back on. Deep sleep after 30 min idle.
- Knob: volume, brightness with Fn. Caps Lock lights the status LED.
- ZMK Studio: Fn+Backspace unlocks, then https://zmk.studio over USB.
- USB ID `4C4E:5132`, Bluetooth name "Q1 ZMK".

Copy `custom_q1_super_mini_nrf52840.keymap` / `.conf` into your zmk-config's `config/` folder to change them.

### Hardware notes

Columns come from two daisy-chained 74HC595 on SPI (MOSI P0.17, SCK P0.20, latch P0.22). Rows P0.31, P0.29, P0.02,
P1.15, P1.13, P1.11. Encoder P0.24/P1.00. Status LED P0.06. VCC (P0.13) stays on so a key press can wake the board.

## License

MIT
