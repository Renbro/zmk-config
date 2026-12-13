# ZMK config for the wireless Oso

ZMK firmware for the wireless [Oso](https://github.com/Renbro/oso-keyboard): a
nice!nano v2 and a nice!view on each half. The matrix and keymaps are the same
as the QMK/Vial build in vial-qmk (`keyboards/oso`).

## Getting the firmware

GitHub Actions builds the firmware on every push. You can also start a build
by hand: go to Actions, pick "Build ZMK firmware", then "Run workflow". When the
run is done, download the `firmware` zip at the bottom of its page. It holds:

| File | Flash it to |
| --- | --- |
| `oso_left-default.uf2` | the left half, with the default keymap |
| `oso_left-renbro.uf2` | the left half, with the Renbro keymap |
| `oso_right.uf2` | the right half (same file for both keymaps) |
| `settings_reset.uf2` | either half, to wipe pairings and saved settings |

The left half is the central: it holds the keymap and talks to the computer.
Use only one of the two left files.

## Flashing

1. Connect the half by USB.
2. Double-tap the reset button. A drive named `NICENANO` appears.
3. Copy the `.uf2` onto it. The half restarts with the new firmware, and the
   drive goes away. Your OS may complain that the drive was removed without
   ejecting; that is expected.

Do both halves. They find each other on their own.

If the halves don't connect, flash `settings_reset.uf2` to both halves, then
the normal files again. This also forgets the Bluetooth pairings with your
computers, and anything saved with ZMK Studio.

## Bluetooth

The keyboard shows up as "Oso". There are 5 profiles, one per computer. Hold
Sym (the right thumb's Enter), then also hold Esc, for the System layer:

| Key | Action |
| --- | --- |
| 1 to 5 | Bluetooth profile 1 to 5 |
| 6 | Forget the current profile's pairing |
| 7 | Switch between USB and Bluetooth |
| 8 | Unlock ZMK Studio |
| 9 | Restart the right half |
| 0 | Forget all pairings |
| Del | Right half into bootloader (the `NICENANO` drive) |
| Tab / W | Left half into bootloader / restart |

To pair a computer again, for example after removing the keyboard from it,
the keyboard has to forget it too. Until both sides have, pairing fails
quietly. On the System layer, select that computer's profile (1 to 5) and
press 6. Then remove the keyboard on the computer if it's still listed, and
pair it again.

When USB is plugged in, the keyboard types over USB. Key 7 switches to
Bluetooth while it stays plugged in, for example to charge, and the keyboard
remembers that choice until you press it again.

## ZMK Studio

Studio changes the keymap live, without new firmware. Open
<https://zmk.studio> in Chrome or Edge and connect to the left half, by USB or
(on Linux) Bluetooth. There is also a desktop app at
<https://zmk.studio/download>.

Studio asks you to unlock the keyboard first: press the Unlock key on the
System layer (8). The keymaps have 4 empty layers for Studio to fill in.

Once you save a change in Studio, the keyboard keeps Studio's keymap, also
when you flash new firmware. Changes to the `.keymap` files, or switching
between the default and Renbro left firmware, only show after "Restore Stock
Settings" in Studio.

On Linux, if the browser can't open the keyboard's serial port, add yourself to
the `dialout` group (`sudo usermod -aG dialout $USER`) and log in again.

## Files

- [build.yaml](build.yaml): what GitHub Actions builds.
- [config/oso.keymap](config/oso.keymap) and
  [config/oso_renbro.keymap](config/oso_renbro.keymap): the keymaps. ZMK picks
  the keymap by the shield's name, so `oso_left` uses `oso.keymap` and
  `oso_renbro_left` uses `oso_renbro.keymap`.
- [config/oso.conf](config/oso.conf): settings for both halves (display, sleep).
- [boards/shields/oso](boards/shields/oso): the pins, matrix and key positions.
