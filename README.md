# Motion and tilt sensors | Interrupt-driven inputs

SIT315 · Embedded C++ · Microcontroller programming

[Source](Module1/Task1.3c/Task3C.cpp) · [Circuit diagram](Module1/circuit_diagram.PNG)

This exercise associates two physical inputs with separate interrupt callbacks. A passive infrared sensor detects motion, while a tilt sensor responds to orientation changes. LEDs make the corresponding input states visible.

To compare event-driven input with polling, trace the interrupt registrations in setup and identify which output each callback changes. Test each input independently before activating both.
