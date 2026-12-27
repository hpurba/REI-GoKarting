# Rei’s Go-Kart 🏁

Rei’s in the little blue kart. The camera is on the one trying to keep up.

<p align="center">
  <a href="https://raw.githubusercontent.com/hpurba/REI-GoKarting/main/docs/media/rei-go-kart.mp4"><img src="docs/media/side-by-side.gif" width="800" alt="Rei in a white helmet pulls alongside the camera kart in his blue go-kart, then noses ahead"></a>
</p>

<p align="center">
  <strong>Full 25-second run with engine sound</strong><br>
  <a href="https://raw.githubusercontent.com/hpurba/REI-GoKarting/main/docs/media/rei-go-kart.mp4">1080p MP4 · 44 MiB</a> &nbsp; · &nbsp;
  <a href="https://github.com/hpurba/REI-GoKarting/releases/download/kart-run/rei-go-kart-4k.mp4">Original-quality 4K MP4 · 246 MiB</a>
</p>

## One switch on the wheel

Rei can cut engine power right from the steering wheel. A Raspberry Pi reads the switch and drives an LED. That gives the kart a little start-up ritual.

**At startup**, the [Python script](bootupscript.py) flashes the LED twice, two seconds on and two seconds off each time. After eight seconds, the switch takes over.

![Released means GPIO 25 reads high and the LED on GPIO 18 is off. Pressed means GPIO 25 reads low and the LED is on.](docs/images/indicator.svg)

**In the pits**, press <kbd>Ctrl</kbd> + <kbd>C</kbd> in the terminal. The LED flashes ten times in one second before the script releases the GPIO pins.

The engine cut-off is separate from the Python code. The LED shows the switch position and cannot confirm that the engine has stopped.

## Garage notes

- [Set up the Pi](docs/setup.md) and run the indicator on boot.
- [Check the LED](misc_scripts/led_on.py) with a steady light.
- [Time a battery run](misc_scripts/batterylifetest.py) by logging elapsed time once a minute.
