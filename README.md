# Rei’s Go-Kart 🏁

Rei can cut engine power right from the steering wheel. A Raspberry Pi reads the switch and turns on an indicator while he holds it.

## What the light says

[The Python controller](bootupscript.py) starts with two slow flashes. Eight seconds later, the switch takes over.

| Moment | Indicator |
| --- | --- |
| Power up | Two slow flashes. Two seconds on, two seconds off, twice. |
| Press the switch | The light stays on while the switch is held. |
| Release it | The light goes out. |
| Press <kbd>Ctrl</kbd> + <kbd>C</kbd> in the terminal | Ten quick flashes in one second, then the Pi releases the GPIO pins. |

The Pi reads an active-low signal on **GPIO 25** and drives the LED on **GPIO 18**. The LED reports switch position. It cannot confirm that the engine has stopped.

## In the garage

- [Run the indicator](docs/setup.md) on a Raspberry Pi or start it automatically at boot.
- [Test the LED](misc_scripts/led_on.py) with a steady light before trying the switch.
- [Time a battery run](misc_scripts/batterylifetest.py) with a log of elapsed time every minute.
