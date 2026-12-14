# ZMK config for the wireless Oso

ZMK firmware for the wireless [Oso](https://github.com/Renbro/oso-keyboard): a
nice!nano v2 and a nice!view on each half. The matrix and keymaps are the same
as the QMK/Vial build in vial-qmk (`keyboards/oso`).

## Getting the firmware

GitHub Actions builds the firmware on every push. A build also starts by
hand, under Actions, "Build ZMK firmware", "Run workflow". When the run is
done, the `firmware` zip is at the bottom of its page. It holds:

| File | Goes on |
| --- | --- |
| `oso_left-default.uf2` | the left half, with the default keymap |
| `oso_left-renbro.uf2` | the left half, with the Renbro keymap |
| `oso_right.uf2` | the right half (same file for both keymaps) |
| `settings_reset.uf2` | either half, to wipe pairings and saved settings |

The left half is the central: it holds the keymap and talks to the computer.
Only one of the two left files goes on it.

## Flashing

1. The half connects by USB.
2. A double-tap on the reset button makes a drive named `NICENANO` appear.
3. The `.uf2` goes onto that drive. The half restarts with the new firmware,
   and the drive goes away. The OS may complain that the drive was removed
   without ejecting; that is expected.

Both halves get flashed. They find each other on their own.

If the halves don't connect, `settings_reset.uf2` goes on both halves, then
the normal files again. This also forgets the Bluetooth pairings with the
computers, and anything saved with ZMK Studio.

## Bluetooth

The keyboard shows up as "Oso". There are 5 profiles, one per computer.
Holding Sym (the right thumb's Enter), then also Esc, gives the System layer:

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
quietly. On the System layer, picking that computer's profile (1 to 5) and
then pressing 6 clears it. After that, the keyboard comes off the computer's
list, if it's still there, and pairs again.

When USB is plugged in, the keyboard types over USB. Key 7 switches to
Bluetooth while it stays plugged in, for example to charge, and the keyboard
remembers that choice until key 7 is pressed again.

## ZMK Studio

Studio changes the keymap live, without new firmware. It runs at
<https://zmk.studio> in Chrome or Edge and connects to the left half, by USB
or (on Linux) Bluetooth. There is also a desktop app at
<https://zmk.studio/download>.

Studio first needs the keyboard unlocked, with the Unlock key on the System
layer (8). The keymaps have 4 empty layers for Studio to fill in.

Once a change is saved in Studio, the keyboard keeps Studio's keymap, also
after flashing new firmware. Changes to the `.keymap` files, or switching
between the default and Renbro left firmware, only show after "Restore Stock
Settings" in Studio.

On Linux, if the browser can't open the keyboard's serial port, the user
needs to be in the `dialout` group (`sudo usermod -aG dialout $USER`), and to
log in again.

## Files

- [build.yaml](build.yaml): what GitHub Actions builds.
- [config/oso.keymap](config/oso.keymap) and
  [config/oso_renbro.keymap](config/oso_renbro.keymap): the keymaps. ZMK picks
  the keymap by the shield's name, so `oso_left` uses `oso.keymap` and
  `oso_renbro_left` uses `oso_renbro.keymap`.
- [config/oso.conf](config/oso.conf): settings for both halves (display, sleep).
- [boards/shields/oso](boards/shields/oso): the pins, matrix and key positions.
