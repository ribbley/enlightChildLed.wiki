# Schematic design
The schematic design explains itself mostly through reading the datasheets of the used components.
### Microcontroller
The datasheet suggests several passive components for performance improvement. The specific components:
* 100nF and 4.7µF capacitor towards GND from VDD
* 10nF and 1µF capacitor towards GND from VDDA
* Oscillator between pins PF0 & PF1
* Capacitance on NRST pin (here 100n)
* Resistor towards GND from BOOT0

The capacitances between the supply line and GND  limit spikes in the supply voltage, induced by the microcontroller's clock and peripheral current consumption needs. The oscillator improves stability and prevents clock drift, it is included here, but is not really necessary. We will need a fast switching signal to correctly address our LEDs, but their timing error margins are so huge, we will not get any problems from that. A dedicated oscillator is recommended, if we want to keep accurate track of time or have very high requirements on timing.

The capacitance on the NRST pin gets charged by the microcontroller when powered up. If pulled low, the microcontroller shuts down and will not start again, until the pin is pulled high again. The capacitance can counteract a high impedance path to GND (for example a human body) and prevent the pin from being pulled low, resulting in a microcontroller reset. As the user of this product will have direct contact to the PCB, this could prove very useful (and should be tested as a feature).

The BOOT0 pin has a special function. The STM microcontroller has a fixed bootloader (I believe in a dedicated, unaccessible section of the flash, but that should be written somewhere in the correspondending docs), which can be accessed if at powerup the BOOT0 pin is connected to VDD. The µC can then be flashed through for example the UART peripheral. To prevent the µC from being stuck in this bootloader, we pull the pin low with a high impedance. We will flash our controller mainly through SWD, which is implemented with the SWD header compatible to the ST-Link flash programmers. 

![SWD_header](https://raw.githubusercontent.com/ribbley/enlightChildLed/master/pcb/datasheets/swd_header.png)

### Other
* Voltage supply

The input voltage will vary between 3.6V - 5.0V. It should be possible to power the circuit with 3x AA 1.5V batteries, or via USB. We don't want to be super efficient, so a buck converter is not really necessary. It increases BOM costs and induces more noise into the circuit, then a low-dropout regulator. We aim for 3.3V as the µC supply voltage. The user can cut the voltage input through a dedicated switch, so we can pull the enable pin directly to the input line. The resistor is not necessary, but opens up the possibility to cut this connection. Some input capacitance is added, to buffer the voltage.

* Potentiometers

We add three potentiometers, which we can read through the µC ADC channels. This will allow to adjust the amount of red, green and blue light in the separate pixels.
* Buttons

Three simple normally open switches are used as buttons, for user input. Possible functions of these will be to select a specific pixel, to switch between selection modes or to save a pixel array. We add a capacitor to each button input, mechanical switches tend to trigger a sequence of pulses before completely changing state. The capacitor is therefore used for debouncing.
* VCC Sense

We try to sense the input voltage of the low-dropout regulator. We need to break it down, to be readable by the 3.3V tolerant ADC.

* Input Supply Switch

A switch is added, to cut the connection between batteries and the circuit. Additionally, if connected, the circuit can be powered through USB. USB specs recommend using a 10µF capacitor at the USB input, to buffer the voltage line which can drop a bit through long wires/high currents.
* WS2812B LEDs

These LEDs are fantastic, with just one input pin from a µC, they all can be controlled, with 8 bit precision per color. They need a lot of µC resources, but those are cheap and do not increase material cost. The datasheet suggests adding a 100nF capacitor to each LED, to buffer the voltage drawn by each pixel.


# PCB design