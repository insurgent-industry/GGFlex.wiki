## Hardware Requirements

Defense Distributed's DDCut software is designed to function with controllers built upon an Atmega328P. As the underlying GRBL mechanical and G-code definitions are a universal standard, any hardware that contains GRBL compatibility will have the same pin definitions and control parameters to where it can be controlled by DDCut.

The one catch is that DDCut appears to use USB clock functions and a specific, non-standard serial bandwidth that only boards with an Atmega16U2 functioning as a USB-to-Serial bridge can read. For those that are unfamiliar, official releases of Arduino Unos and similar boards use a small, secondary microcontroller (an Atmega16U2) that has been programmed to act as a the board's USB-to-Serial translator. Many unofficial clones and third-party board designs instead use an actual (usually cheaper and more specialized) USB chipset that DDCut is normally unable to communicate with. The most common of these chips is the CH340G, which is found on over 90% of all Chinese-manufactured boards as well as most domestic, low-cost solutions.

_Boards without an Atmega16U2 USB-to-Serial bridge will not show up in DDCut's attached hardware and consequently cannot be controlled by DDCut._

It is possible to bypass this problem by using an external Atmega16U2 programming/communications breakout chip attached to 4-pin JP2 and ICSP headers, however these are not always present on all controllers and may have different pin definitions on boards with other USB communication chips. Because firmwares often re-assign these pins and certain hardware shares the programming headers with other inputs and outputs, this method is also somewhat unstable as it may conflict with other hardware duties.

**In general we recommend that users intending to run DDCut for a host PC for their machine stick to controllers with Atmega16U2's present as onboard USB-to-Serial chips.**

Otherwise given the standardized nature of GRBL, all hardware is plug-and-play. Inductive/powered endstops are supported at a hardware level, and spindle speed controls are via the standard PWM pins (D11/12/13), though DDCut will not care if no spindle is hardwired to the controller (as is the case with the router cartridges we commonly use).



## Software

The FLEX's limited number of software devs are actively working to produce two separate solutions to allow any GRBL-compatible board to function with DDCut. Without getting into too much detail, these three solutions are:
1. A library that allows Atmega2560 chipset boards (the vast majority of 3DP and advanced control boards) to communicate by adding the clock and commands as received and forwarded by unsupported USB chips
2. A spoof that mimicks the Atmega16U2 serial clock to allow Atmega328P chips to receive serial commands from the underlying GRBLController install within DDCut



## Limitations

As above, current work-arounds are relatively unstable.

As discussed in many other places, Atmega328P boards will not be the focus of our future firmware and software projects as they are somewhat outdated. DDCut will not be supported for very long into that future development as it is closed source. Both lack support for the 4th axis fork release (estimated early December 2020) and closed loop spindle control (estimated late December 2020).