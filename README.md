# Motion and tilt sensors | Interrupt-driven inputs

Embedded C++ · Microcontroller programming

[Source](sensors/interrupts.cpp) · [Circuit diagram](sensors/circuit_diagram.PNG)

This prototype associates two physical inputs with separate interrupt callbacks. A passive infrared sensor detects motion, while a tilt sensor responds to orientation changes. LEDs make the corresponding input states visible.

## Verify the inputs

To compare event-driven input with polling, trace the interrupt registrations in setup and identify which output each callback changes. Test each input independently before activating both.
