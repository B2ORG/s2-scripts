# Call of Duty: WWII scripts

Decompiled GSC scripts from Call of Duty: WWII: multiplayer, zombies and the campaign, 2115 files
under the game's own paths.

Most names were never recovered from the game. Those are readable guesses, as are the paths of
471 scripts whose file names are unknown. Treat any name as a hint, not as the original.

Every script is decompiled from the game files. A handful still carry decompiler mistakes and do
not recompile with gsc-tool as they are.

## Mapping back to IDs

WW2 uses canonical strings, therefore we're dealing with ids, not hashes. The `dev` directory contains complete maps that can be used to convert this dataset back to ids.

## Credits

- [GrayWolf](https://github.com/Kenshin9977/GrayWolf) offline fastfile extraction.
- [gsc-tool](https://github.com/xensik/gsc-tool) and it's forks [1](https://github.com/Brentdevent/gsc-tool) [2](https://github.com/Joelrau/gsc-tool) decomp and the base S2 symbol tables.
- Older dumps [1](https://github.com/InfinityLoader/IL-GSC) [2](https://github.com/SyndiShanX/COD-GSC-Source) crossmatching new names.
