Some ideas for ways to make the bootloader smaller:

- trim the interrupt vector table down to just the first three words - none of the interrupts after the first three are used by the bootloader anyway.
- there are some delay loops which don't seem strictly necessary
- there maybe a more compact way to support the low power mode, if we could read the factory OSCCAL value directly instead of having to pop a byte on the stack and copy it out from a register at the start. Worth looking in to.