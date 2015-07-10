Example Use Case:
<p>During manufacturing of an end-product; developer would like to supply PCB house / Assembler with a single .hex file which contains both the bootloader and the user program. This allows devices to ship fully functional while allowing the developer to do in-field upgrades. It also reduces costs by allowing the firmware to be programmed once in a single socket.

<p>This information was provided in <a href="https://github.com/micronucleus/micronucleus/issues/65">ticket #65</a> via Bluebie:
<br>1. setup micronucleus on your destination chip, but do not disable ISP reset pin.
<br>2. use USB to upload default userspace program via micronucleus as usual.
<br>3. use ISP programmer to dump firmware .hex.
<br>4. flash resulting combined hex to end user devices, disabling reset pin if you need to.
