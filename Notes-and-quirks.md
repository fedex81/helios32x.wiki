## Ecco demo

MASTER bios compares the security program stored in the bios vs. the one stored in ROM; in this case they don't match.
The comparison starts @ 360h bios binary vs 400h cart binary, first diff at position 3a2h bios (436h cart)
Homebrew bioses that skip the security program check work.

Possible sync issue: due to timing with COMM ports the SH2 reset needs to actually stop the SH2s for a while.

## Blackthorne
Requires proper masking of MD_INT_CTRL register at 0xA15102 as it sets the even byte by mistake (bit#2 = 1); it then reads back the registers expecting it to be zero (interrupt cleared)

## Fifa 96
MASTER unexpected reg write, addr: 412c, 0 LONG //can be ignored

## WWF Raw
Controller detection code relies on hardware delays (ie. lines/bits toggling not instantly - check (?))

## X-Men prototype
Uses SCI

## Nba Jam TE
Uses EEPROM 