
# Advanced Mode

An advanced mode is available on the Floopy Land flasher. Click "Advanced" to reveal this interface.

## Background

An understanding of the Floopy Drive's internals will help understand your options. The Floopy Drive has:

* Flash - this stores the game / ROM. There are 4MB available.
  * It *must* be erased between writes.
  * You can erase the first 2MB, or all 4 MB. So if you're flashing a 2MB game, you don't really need to erase all 4MB.
* SRAM - this stores save games. There are 128KB available.
  * It can be overwritten without erasing.
  * However, it's a good idea to erase the SRAM when flashing a new game. Some games get confused if the contents of SRAM are not what it expect.
* RP2040 Flash - the Flash storage onboard the RP2040 dev board is partitioned so that 1MB is reserved for the firmware, and 1MB is reserved for save backups.
  * This is used like a file system, each save has its own file backed up here.
  * Its contents, and free space, are logged when using the Inspect tool.

## Advanced Functions

### ROM
* Program - choose a Loopy ROM here. Flashing will begin as soon as you choose a file. (Remember Flash MUST be erased before programming).
* Inspect - dumps a bunch of very useful information to the log, excerpts the RAM and ROM, analyzes the header of the game, looks it up in a database of known games, shows contents and stats of the filesystem.
* Erase 2MB - erases the first 2MB of the flash storage. Use this before flashing a 2MB game.
* Full Erase - erases the first 2MB, then the second 2MB of the flash storage. Use this before flashing a 3MB game.
* Dump - dumps the entire ROM for verification purposes.

### SRAM
* Program - choose a Loopy save file here. Writing will begin as soon as you choose a file. Use to transfer saves between Floopy and emulators, cart dumpers, save trainers, etc.
* Download - dumps the contents of SRAM, or in other words, downloads your save.  Use to transfer saves between Floopy and emulators, cart dumpers, save trainers, etc.
* Erase - clears every byte of the SRAM. Do this if this is the first time you're playing a game. Not necessary if you're going to be restoring or uploading a save.
* Backup - backs up the save currently in SRAM to the RP2040 flash. This is stored on your Floopy Drive, not your computer. It looks at the game currently in Flash to decide which file to save it as, so backup your save while it still corresponds to the game on your cart (e.g. before flashing a new game).
* Restore - if it can find a backed up save for the current game, loads it from RP2040 flash. Otherwise, initializes the SRAM for use with the current game (only clearing the size used by the game, otherwise use Erase to ensure every byte is initialized).

### Other
* Personalize this device - add your name to personalize your Floopy Drive just like PC Collection! You'll see the vanity device name the next time you plug it in.

## Manual Operation

Say you want to change the game on your Floopy Drive from OldGame to NewGame. The typical steps would be:

1. SRAM / Backup — backup the current OldGame save from SRAM to the Pico filesystem
1. Erase 2MB (assuming NewGame is 2MB) or Full Erase (if NewGame is 3MB) — flash *must* be erased before writing
1. ROM / Choose File and select NewGame.bin — this begins the flashing process
1. SRAM / Restore — restores the NewGame save you had previously, or, if you've never played NewGame, initializes SRAM

This is similar to the steps done by the simple flashing mode.
