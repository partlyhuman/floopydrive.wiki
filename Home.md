Unlike many flash carts, the Floopy Drive doesn't have an SD card or a menu that runs on the Loopy itself. You'll use your computer to flash games to it. This will show you how!

# Getting Started

You'll need:

* Floopy Drive
* A computer with a USB port
* A USB-C cable (C-to-C or A-to-C, whatever works with your computer)
* Chrome, Chromium, Edge, Opera or another browser that [supports WebUSB](https://caniuse.com/webusb)

Plug the Floopy Drive into a free port on your computer. If Chrome or Edge is running, you should get a notification that says "Floopy Drive detected." 

<img src="https://raw.githubusercontent.com/partlyhuman/loopycart/main/docs/notification.png" width="400"><br>
<img src="https://raw.githubusercontent.com/partlyhuman/loopycart/main/docs/notification-edge.png" width="400">

Tapping this will navigate you to the web interface at [f.loopy.land](https://f.loopy.land). 

Tap the "Connect" button on the page. You'll get a browser dialog letting you choose which device to pair to:

<img src="https://github.com/partlyhuman/loopycart/blob/9e9628893dd13fb86f71c07a373341a271921f77/docs/wants-to-connect.png" width="300">

Select the "Floopy Drive" and tap "Connect." Your Floopy Drive is now paired and ready to go!

| 💁‍♂️ TIPS |
|:---|
| The browser will remember your pairing, so next time, all you have to do is plug in the Floopy Drive and tap the "Floopy Drive detected" notification! |
| When the flasher tells you it's done and safe to remove your Floopy Drive, it's perfectly safe to yank out the USB cable. You don't have to press disconnect or close the window, but you certainly can. |

## Troubleshooting

If there are issues connecting, the site will give you suggested next steps. Some are repeated here:

* You must flash the Floopy Drive while it is not inserted in a Loopy. When it's inserted, it goes into serial (developer) mode.
* A browser with WebUSB support is needed. However, you're not limited to Chrome: there are good alternatives based on WebKit that don't include anything from Google, for example [Ungoogled Chromium](https://github.com/ungoogled-software/ungoogled-chromium), and there are portable versions that won't pollute your system like [chrlauncher](https://github.com/henrypp/chrlauncher) and [others](https://portableapps.com/apps/internet).
* Ensure permissions are granted: in Site Settings (usually an icon to the left of the URL that combines security and permissions) make sure "USB Devices" is set to "Ask".

### Linux access control

On Linux, if you get an "access denied" message, you may need to setup a [`udev` rule](https://www.reactivated.net/writing_udev_rules.html) to allow user-level access to the USB device.

1. Ensure you're a member of the `plugdev` group: it should appear in the output of `groups`.
2. Create a rule in `/etc/udev/rules.d/` named `99-floopy.rules`, or you can modify this number to change its priority. You will likely need superuser/root permissions to add this rule.
```
SUBSYSTEM=="usb", ATTR{idVendor}=="239a", ATTR{idProduct}=="f100", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="239a", ATTR{idProduct}=="f10d", GROUP="plugdev"
```
3. Ensure the rules are reloaded with `udevadm control --reload`
4. Relaunch your browser, and re-plug the Floopy drive

If you're not a member of `plugdev` you can substitute another group you're a member of, presuming your user account is used to launch the browser.

# Using the Floopy Drive

On the Floopy Drive page, just drag a Loopy ROM into the indicated area and it'll flash the game.

Saves are automatically backed up whenever you plug in the drive. When you switch back to a game you were playing before, your old save will be there waiting for you.

| 💁‍♂️ TIP |
|:---|
| You can also tap and select a file if you prefer that to drag-n-drop! |

## ROMS

The Floopy Drive is built around, thoroughly tested on, and verified to work with the ROM set "CASIO LOOPY ROMS COMPLETE SET [verified 2023]" uploaded to archive.org.

| ⚠️ NOTE |
|:---|
| ROMs in big-endian are expected by the Floopy Drive, however, if you use a little-endian ROM, we will try to detect this and swap the bytes for you transparently. That said, ROM sets other than the verified one above may be incomplete or have bad dumps (we've seen this with Little Romance). |

## Saves

You can use the Advanced section of f.loopy.land to import and export saves to your Floopy Drive. Saves are tested to be compatible with [Loopy My Seal Emulator](https://github.com/PSI-Rockin/LoopyMSE) and MAME since 0.260. 

## Replacing the Battery

The Floopy Drive uses battery backup for your saves. Eventually (hopefully after several years) the battery will require replacing. To replace the save battery, you'll need a common CR2032 coin cell. Open the Floopy Drive by removing the four screws. Locate the battery bracket on the back. Carefully push out the spent battery. Don't use a sharp implement, and slide the battery out towards the top of the bracket without subjecting the bracket to any perpendicular, prying force.

Slide the new battery in, + side facing out as indicated on the battery bracket, using the same precautions above.

Now connect to the Floopy Drive, and use the Advanced menu to "SRAM > Restore". This will restore the most recent backup of your save on the Floopy Drive's onboard storage, if one exists.

# Updating Firmware

f.loopy.land will alert you if a newer version of firmware is available. To upgrade:

* Grab the latest firmware by tapping the link ([pico.ino.uf2](https://github.com/partlyhuman/loopycart/raw/main/flash-programmer/pico/build/rp2040.rp2040.waveshare_rp2040_zero/pico.ino.uf2))

* With the Floopy Drive unplugged, insert a pin/paperclip into the hole in the rear of the cart. You should feel a tactile button depress with a click.
* Plug the Floopy Drive in while continuing to hold this button down.
* If done properly, a USB drive called "RPI-RP2" will appear.
* Copy the downloaded `pico.ino.uf2` file to the drive.
* That's all! The Floopy Drive will automatically reboot and reconnect.

## Troubleshooting

* If you can't find the button: try a longer pin, or open the Floopy Drive and use the BOOT button manually.
* You need to be holding down the button at the moment of plugging in the Floopy Drive. Then you can release it.
* This requires some manual dexterity and two hands. For an alternative that requires no tool (other than screwdriver) and one hand: open the Floopy Drive, plug it in normally, hold down the BOOT button while pressing the neighbouring RESET button.
* If you don't see the "RPI-RP2" drive appear, unplug your drive and try again.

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

# Help

If you have any questions or need help, I suggest using the [Help Forum](https://github.com/partlyhuman/loopycart/discussions/categories/help) here, or find me @partlyhuman.