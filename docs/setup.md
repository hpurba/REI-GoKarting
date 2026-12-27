# Indicator setup

[Back to Rei’s Go-Kart](../README.md)

These instructions cover the Raspberry Pi indicator and bench tests. The engine cut-off is separate. Test with the engine off and the drive system disabled. Keep engine power and ignition wiring isolated from the Pi. Never rely on a light or a running Python process to verify that the engine is off.

## Before you start

Use a Raspberry Pi with Python 3, a compatible `RPi.GPIO` installation, and a user with GPIO access. Check the import on the Pi with `python3 -c 'import RPi.GPIO'`.

The script uses **BCM numbering**. Use the pin map for your board to find the corresponding physical header positions.

| GPIO | Role | Expected signal |
| --- | --- | --- |
| 25 | Switch input | HIGH when released, LOW when pressed. The script does not enable an internal pull-up, so the input needs a defined idle level. |
| 18 | Indicator output | HIGH turns the LED on. LOW turns it off. |

Use a 3.3 V-compatible switch signal and a current-limited LED circuit. See the [Raspberry Pi GPIO reference](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio) for electrical limits and pin numbering.

## Run it once

With [SSH enabled on the Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh), run these commands from the repository root on your computer. Replace the example account and host with your own. You can check the Pi’s address locally with `hostname -I`.

```sh
PI='your-user@your-pi.local'
ssh "$PI" 'mkdir -p ~/rei-kart'
scp bootupscript.py misc_scripts/led_on.py misc_scripts/batterylifetest.py "$PI:rei-kart/"
ssh "$PI"
```

On the Pi, stop any running copy of the indicator before starting a test. Run only one GPIO script at a time.

```sh
cd ~/rei-kart
python3 bootupscript.py
```

Wait eight seconds for both startup flashes to finish. Press and release the switch to check the light. Press **Ctrl+C** to finish. The script flashes the LED rapidly for one second before cleaning up.

## Bench tests

From `~/rei-kart` on the Pi, use **Ctrl+C** to end either test.

| Command | What to check |
| --- | --- |
| `python3 led_on.py` | The LED stays on continuously. |
| `python3 batterylifetest.py` | The process appends elapsed time to `runtime_log.txt` immediately and every 60 seconds. Use `tail runtime_log.txt` to see the last recorded time. |

The runtime log measures how long the program ran. It cannot tell you battery voltage or remaining charge.

## Optional startup service

On a Pi with systemd, save this unit as `/etc/systemd/system/rei-kart.service`. Replace `your-user` and the home directory with the account and path you used above. If an older startup service already controls the light, use just one service.

```ini
[Unit]
Description=Rei's go-kart indicator

[Service]
Type=simple
User=your-user
WorkingDirectory=/home/your-user/rei-kart
ExecStart=/usr/bin/python3 /home/your-user/rei-kart/bootupscript.py
KillSignal=SIGINT
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Start it now and enable it at boot.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now rei-kart.service
systemctl status rei-kart.service
```

To stop the service for a bench test, run `sudo systemctl stop rei-kart.service`. To stop it and prevent startup on future boots, run `sudo systemctl disable --now rei-kart.service`. The unit uses SIGINT so a normal stop triggers the same exit sequence as **Ctrl+C**.

When you’re finished, shut down the Pi with `sudo shutdown -h now` before disconnecting power.
