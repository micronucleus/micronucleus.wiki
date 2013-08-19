This document aims to specify with precision the process a program upload tool must use to be compatible not just with current versions of micronucleus, but planned future updates, ensuring it is as future proof and safe as possible. This document applies to bootloader version 1.02, as identified by it's usb version number when enumerated. Programmers must refuse to program devices with a major version number of 2.0 or above, as there maybe breaking changes in the upload process. Compatible updates will only increment the minor version number. Due to a lack of hardware bootloader features in the AVR tiny85 chips, a misbehaving upload tool does risk bricking the chip (requiring an ISP or HVSP programmer to recover, depending if reset pin has been disabled). Micronucleus has been designed to minimise these risks to the greatest extent possible.

## The Process ##

1. Start watching the computer's USB bus for device connections, looking for micronucleus's exclusive vid/pid pair.
2. Ask user to plug micronucleus-bootloaded device in to computer.
3. As soon as device is detected (you may need to add a short delay here of about 0.2 seconds)...
4. Send *info* request, and parse data in to useful structure. Store this data for later - it shouldn't be queried again.
5. Send *erase* request, and wait `info.erase_sleep` milliseconds.
6. Send *write page* request, and wait `info.write_sleep` milliseconds.
7. Repeat step six until every page has been written. If user's program is not long enough to fill every page, pad out the final pages with 0xFF's, but always write every page. All write requests must contain precisely one page's worth of data - no more, no less.
8. Optionally send an *execute* request to exit bootloader and launch the user's program. User's program may launch automatically after a timeout regardless. If you don't want the device to time out, send it info requests at a rate of one per second to keep hold of it.


## Info Request ##

control transfer in 4 bytes and unpack in to this structure:

 - two bytes, big endian: `info.flash_size` - the total number of bytes programmable in flash
 - one byte: `info.page_size` - on an attiny85 this is `64`, or on an attiny45 it is `32` - but a programmer must not make assumptions about these values.
 - one byte: `info.write_sleep` - number of milliseconds to sleep after each write request

For convenience you should also calculate and include these values:

 - `info.pages` = `info.flash_size / info.page_size`, rounded up to the nearest whole integer.
 - `info.erase_sleep` = `info.write_sleep * info.pages`


## Erase Request ##

USB control transfer, request number 2, schedules device to be erased. No data in or out, wIndex and wValue both set to 0. Device must complete erase within `info.erase_sleep` milliseconds, and programmer must not make any further requests of device until `info.erase_sleep` has elapsed.


# Write Page Request ##

USB control transfer, request number 1:

 * `wIndex`: address (in bytes) of start of this page. Must be a multiple of `info.page_size`, and must not exceed `info.page_size * (info.pages - 1)`.
 * `wValue`: length of data included in request. Must be identical to info.page_size.
 * data out: `info.page_size` bytes to be written to memory at wIndex address

Programmer must send this request, then wait `info.write_sleep` milliseconds before sending any further usb traffic to device. Write Page requests must be sent in order, writing address 0, then address 64, then 128, 192, and so on (supposing page_size is 64). All pages must be written. Under no circumstances write any other pages before writing page at address 0.


## Execute Request ##

usb control transfer, wIndex and wValue both set to 0, no data in or out. This request causes bootloader to immediately disconnect from USB interface and run user program. No more requests can be sent to device after this one, but if firmware uploaded via bootloader includes usb functionality, you can expect it to connect to host computer quite soon. In this way you can create apps which use devices like digisparks and littlewires, automatically installing a firmware when you plug them in, then using the firmware to do some useful work. `commandline/library/micronucleus_lib.c` will help you on this quest if you're writing in C based languages.

Execute request can be sent either after all programming has finished, or after no programming has taken place to immediately leave bootloader without doing anything. Bootloader on some devices may stay connected until execute is called, while others may time out after a period of inactivity and automatically execute.

## Bugs and Special Cases ##

micronucleus versions 1.02 and below do not like having their last page fully programmed. In this instance the uploading program should on the final page, not provide the last 6 bytes, making that page 58 bytes long. If the full 64 bytes are programmed the bootloader will erase the final page, writing 0xFF to every byte. In 1.03 bootloader and later this bug is resolved.