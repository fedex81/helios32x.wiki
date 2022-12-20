# Notes and quirks

v. [f8e4945](https://github.com/fedex81/helios32x/commit/f8e49450bb39629953d5dd5e1f99ad1856cf3b97)

## Ecco demo

MASTER bios compares the security program stored in the bios vs. the one stored in ROM; in this case they don't match.
The comparison starts @ 360h bios binary vs 400h cart binary, first diff at position 3a2h bios (436h cart)
Homebrew bioses that skip the security program check work.

Possible sync issue: due to timing with COMM ports the SH2 reset needs to actually stop the SH2s for a while.

## Fifa 96
MASTER unexpected reg write, addr: 412c, 0 LONG //can be ignored

Controls are not working (?)

## WWF Raw
Controller detection code relies on hardware delays (ie. lines/bits toggling not instantly - check (?))

Use with prefetch0, drc1
`-Dhelios.md.pad.wwf32x.hack=true`

Enabling prefetch with drc0 breaks it with the message: Controller 1 not found or defective

## X-Men prototype
Uses SCI

Freezes after selecting a level and pressing start, not sure why

## Soulstar X prototype
Md sprite layer is missing

## Zaxxon Motherbase
Ingame 3d objects missing

## Nba Jam TE
Crash before showing the title screen