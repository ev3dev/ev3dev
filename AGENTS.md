# Working on ev3dev

This is for coding agents. It is about ev3dev-trixie on the LEGO MINDSTORMS EV3.

## The hardware

- ARM926 (ARMv5TE, `armel`, no FPU) at 375 MHz, 64 MB of RAM, a 178x128 screen with 4 shades of gray, an SD card.
- Everything takes much longer than on a computer: startup about a minute, `import asyncio` in Python about 7 seconds. Use long timeouts, and do not assume that something hangs.
- The EV3 has no clock battery. The time can jump when it gets the time from the network, so use a monotonic clock for timeouts.
- Trixie is the last Debian release with `armel`. Do not add code for later releases.

## Where things are

All of these are in https://github.com/ev3dev. The branch is `ev3dev-trixie`, unless the table says something else.

| Repository | What it is |
|---|---|
| `brickman` | The program on the screen: File Browser, networks, Bluetooth |
| `ev3devKit`, `grx` | The user interface and graphics libraries that brickman uses |
| `brickrun` | Starts programs, stops them with the button, resets the motors |
| `brickd` | Watches the battery and turns the EV3 off when it is empty |
| `lego-linux-drivers` | Drivers for motors, sensors, ports, sound and battery |
| `ev3-kernel`, `ev3dev-kpkg` | The kernel and its packaging. The drivers are a submodule in `drivers/lego`. |
| `ev3-systemd`, `ev3-config`, `ev3dev-rules` | Startup services, settings and udev rules |
| `ev3dev-lang-python` (`ev3dev-stretch`) | The Python library `ev3dev2` |
| `systemd` | Debian's systemd with patches to start faster |
| `docker-library` (`master`) | Recipe for the SD card image, in `ev3dev-trixie/` |

## Trying something on the EV3

- Log in with `ssh robot@ev3dev.local`. The password is `maker`, also for `sudo`.
- Start programs that use the screen, motors, sensors, lights and so on with `brickrun`. It lets only one program run at a time, the stop button works, and it stops the motors at the end:

  ```
  brickrun -r -- ./program.py </dev/null
  ```

  Without `-r`, the output goes to the screen of the EV3 and not to you. Without `</dev/null`, it eats the rest of a script that you send over SSH.
- Take a screenshot instead of asking somebody what is on the screen: `fbcat > screen.ppm`.
- Messages of a service: `sudo journalctl -b -u brickman`. Errors of programs that were started in the File Browser are in `NAME.err.log` next to the program.
- Install a package that you built with `sudo apt install ./NAME.deb`.
- Never restart the EV3 while `apt` or `dpkg` is running.
- Do not use up the memory. The EV3 can be unusable for minutes before the kernel stops the program.
- Ask before you let a motor run or play a sound. The motor may be part of a robot, and people may be in the room.
- When you are done, put back everything that you changed.

## Building

- C and C++ programs: use the Docker image [`ev3dev/debian-trixie-cross`](https://hub.docker.com/r/ev3dev/debian-trixie-cross). It runs on a normal computer:

  ```
  docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" -v "$PWD:/src" -w /src \
      ev3dev/debian-trixie-cross arm-linux-gnueabi-gcc -o hello hello.c
  ```

- Packages: GitHub Actions builds them for each pull request. See `.github/workflows` in the repository.

## Measuring

Measure on an actual EV3. Performance in an emulator is not always the same as on the hardware. For example, reading less ahead from the SD card (32 KB instead of 128 KB) made startup 13 % faster in an emulator, but not on the EV3. An emulator is fine for finding ideas and for testing if something works.

- Measure before and after the change, at least twice each, in the same way. Say which SD card you used.
- Startup: `systemctl show brickman -p ActiveEnterTimestampMonotonic` is the time in microseconds since the kernel started. Do not log in during startup, because that slows it down.
- CPU time of a service: `systemctl show NAME -p CPUUsageNSec`. `systemd-analyze blame` shows waiting time, too.
- Starting a program: the first start after switching on is slower, because the files have to be read from the SD card.
- Memory: `free -m`, and `/proc/PID/smaps_rollup` for one program.

## Decisions

These are deliberate. Please do not change them without asking first.

- All images have the same SSH host keys.
- Files in the image come from Debian packages, so that they can be upgraded. No plain files in the image recipe if a package can have them.
- Services do not get `Restart=`. A program that crashes will crash again. The exception is `brickd`, because it turns the EV3 off when the battery is low.
- Do not use `/sys/class/board-info` in new code, because we want to remove it. Use `/proc/device-tree/model` and `/proc/device-tree/serial-number`.
- Kernel security options may be off if that makes the EV3 faster, because it is a toy robot. This does not apply to passwords, SSH or package signing.
- Package names: `ev3-` is for the EV3 only, `ev3dev-` is for all boards.

## Pull requests

- Discuss anything about the design with the maintainers before you open a pull request. A prototype is a good way to share an idea.
- Look for an existing issue or pull request first.
- Say why we should accept the change, what you tested on which hardware, and what you did not test. Do not claim more than you checked.
- If the change is about performance, back it up with measurements.
- One change per commit. The message says why the change is needed, in plain language.
- Follow the style of the file, and do not change lines that have nothing to do with your change.
- In new code, put the unit in the name: `delay_s`, `timeout_ms`. In new C code, write the field names in struct initializers (`.max_size = 5`).

## Package versions

- Our versions get the suffix `+ev3dev1`, `+ev3dev2` and so on in two cases:
  - Our own packages, if only the packaging changed: `1.2.2+ev3dev1`.
  - Our forks of official Debian packages: `257.13-1~deb13u1+ev3dev1`.
- If you publish your own fork of an ev3dev package, use your name instead: `1.2.2+yourname1`.
