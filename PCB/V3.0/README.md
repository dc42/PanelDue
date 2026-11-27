This is the schematic for the version 3.0 standalone PanelDue controller board. The PaneDue 5i with integrated display uses the same circuitry for the part that interfaces to the Duet, with the following changes:

1. A different 3.3V regulator chip is used
2. Connector X4 has a different pinout.

Connector X4 on the standalone controller can be used to connect a standard rotary switch with quadrature outputs, or other devices. The standard PanelDueFirmware source code has an option to support a rotary encoder with push button, although this option is not enabled in the binary release files. The pin connections are:

* Pin 1 ground (e.g. rotary switch common and one side of rotary switch push button)
* Pin 2 microcontroller PA3 (e.g. encoder B pin)
* Pin 3 microcontroller PA2 (e.g. encoder A pin)
* Pin 4 microcontroller PB6 (e.g. rotary switch push button)

Connector X4 on the PanelDue 5i and 7i has an extra pin providing +3.3V. One the 7i, pin 1 is at the top, close to the X4 legend. On the 5i pin 1 is on the right and the X4 legend is close to pin 5. The connections are:

* Pin 1 Ground
* Pin 2 +3.3V
* Pin 3 Microcontroller PA3
* Pin 4 Microcontroller PA2
* Pin 5 Microcontroller PB6
