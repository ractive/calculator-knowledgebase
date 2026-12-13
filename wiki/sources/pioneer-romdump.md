---
title: "Bolusmjak, pioneer-romdump: a Pioneer ROM filmed off the display"
type: source
authors: ["Mark Bolusmjak"]
year: 2026
raw: "https://github.com/z5h/pioneer-romdump"
status: skimmed
tags: [pioneer, rom, lewis, lcd]
models: [17bii]
---

# Bolusmjak, pioneer-romdump: a Pioneer ROM filmed off the display

A public repository (MIT, 2026) with a way to read the ROM out of a
high-end Pioneer that needs no HP 48 and no infrared receiver: the
calculator draws its ROM on its own display and a phone camera films it.
Only the README was read, on 2026-12-13; nothing is kept in `raw/`.

The README credits Emu42's source code for the display layout, the memory
map and the checksum algorithm it uses, and its test harness builds
against Emu42 source files. This wiki therefore takes no hardware fact
from it: only what the method is and what its author reports. Its
technical notes, scripts and harness were not opened.

- The method: a machine-code program of 92 nibbles, typed in with the
  built-in memory scanner at #52000 and started with `.`
  ([[sources/emu42-pioneer-dump]] PIONEER 2 has the scanner's keys),
  draws the ROM on the display, 512 nibbles per screen with the screen's
  address beside them. Python scripts find each screen in the video,
  read its dots and put the image together.
- The program calls no ROM routine, so it does not depend on the ROM
  revision, unlike the infrared program, whose byte routine moves
  between revisions ([[sources/emu42-pioneer-dump]] PIONEER 5).
- It shows 384 screens, #00000 to #2FFFF, which covers the 96 KB of an
  international 17B or 17BII, then starts again. Only a reset or
  removing a battery stops it, so the calculator's memory is likely to
  be lost.
- The result is checked against the ROM's own checksums
  ([[hardware/lewis]] "CRC") and written as a packed image, the even
  address in the low nibble: address order
  ([[hardware/saturn-models]] "ROM image forms").
- Tested by its author on one calculator, an English 17BII with 64 KB of
  ROM: a verified image from one 13-minute 1080p video, each screen
  shown for about 1.5 s (a pass in about 9.4 minutes). The README gives
  its SHA-1, `cabaf2c5625402b5deb6bae7381a16c272c40d53`.
- Not tested: the international 17BII, the 17B, 27S and 42S, which the
  author expects to work unchanged. The 28S would need another program
  (two Lewis chips); the 19BII has no memory scanner
  ([[sources/hpmuseum-forum]] F3).

Used on [[hardware/saturn-models]] (ROM availability) and
[[hardware/hp17bii]] (ROM sizes).
