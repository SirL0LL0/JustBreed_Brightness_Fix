# Just Breed - Brightness Fix

A one-byte IPS patch for **Just Breed** (Enix, 1992, NES/Famicom) that removes the colour emphasis the game uses to
darken the whole picture.

**Download:** [`JustBreed_Brightness_Fix.ips`](JustBreed_Brightness_Fix.ips) (14 bytes), or from the
[Releases](../../releases) page.

![Title screen of the original Japanese ROM: original (left) and with the Brightness Fix (right)](screenshots/comparison.png)

## What it fixes

At start-up Just Breed writes `$E8` to PPUMASK (`$2001`): background enabled plus all three PPU colour emphasis bits.
Every later write to PPUMASK only changes the low bits (showing or hiding background and sprites), so the emphasis
stays on for the entire game. On real hardware and in accurate emulators this makes the picture noticeably darker.

The NESdev wiki lists Just Breed among the games that set all three emphasis bits at once to dim the screen
([Colour-emphasis games](https://www.nesdev.org/wiki/Colour-emphasis_games)); the original box even warned about
incompatibility with the Sharp C-1 TV.

The patch changes a single byte so that the emphasis bits stay off. Nothing else in the game is changed: colours
simply come out at normal brightness, like in other NES games.

| | |
|---|---|
| File offset | `$07E0BF` (16-byte header included) |
| Code | fixed bank, `$E0AE`: `LDA #$E8` → `LDA #$08` (then `STA $01` / `STA $2001`) |

## Compatible ROMs

- The original Japanese ROM: No-Intro "Just Breed (Japan)", any iNES / NES 2.0 header
  (headerless CRC32 `9CBADC25`; with the classic iNES header the file CRC32 is `4B69C694`).
- The English translation by [Stealth Translations](http://stealth.romhack.net/).
- The Italian translation by SirL0LL0.

When using a translation, apply the translation patch **first**, then this one.

## How to apply

Use any IPS patcher, such as [Floating IPS (Flips)](https://github.com/Alcaro/Flips), Lunar IPS or
[Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The game uses the MMC5 mapper, so play it in an
emulator that supports MMC5 (for example Mesen, Nestopia or FCEUX).

## Credits

Just Breed © 1992 Enix. Patch by SirL0LL0. This is an unofficial fan patch, not affiliated with Square Enix. No ROM is
included.
