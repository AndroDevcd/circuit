# circuit

Hardware from [Sharp](https://github.com/AndroDevcd/Sharp) on the Linux kernel's own interfaces: GPIO, I2C, SPI, PWM and
serial, the devices built on them (LEDs, buttons, motors, servos, sensors), events as closures, and a `circuit` that
checks a whole set-up before a pin is touched. Pure Sharp: no C++, no library to install on the board.

The pin layer is a port of [python-periphery](https://github.com/vsergeev/python-periphery) (MIT), the devices and the
mock pins of [gpiozero](https://github.com/gpiozero/gpiozero) (BSD-3).

Why the kernel interfaces: the GPIO character device, i2c-dev, spidev, termios and sysfs PWM are part of the kernel's
user-space promise and are never broken. Libraries that poke the chip's registers (WiringPi) break with new boards; these
calls work on every Raspberry Pi and on any Linux board with a GPIO chip (Orange Pi, BeagleBone, Jetson ...).

## Install

```
hone install github.com/androdevcd/circuit
hone add github.com/androdevcd/circuit
```

```
import ( circuit )
```

Needs Sharp 0.7.6 or newer. On the Pi, install Sharp first (the `linux-arm64` build for a 64-bit Pi OS).

## Use

```
import ( circuit )

def main() {
    light := new led(17);
    press := new button(2);
    press.when_pressed { light.toggle(); };
    light.blink(0.5, 0.5, 3);              // seconds on, seconds off, times
    wait_forever();
}
```

Devices are ordinary objects: make them anywhere, keep them in fields, pass them around. A plain number of seconds works
everywhere a time is asked for (`sleep(0.5)`); std.time's `duration` works too.

| outputs | inputs | groups |
|---|---|---|
| `led`, `pwm_led`, `rgb_led`, `buzzer`, `tonal_buzzer`, `relay`, `motor`, `phase_enable_motor`, `servo`, `angular_servo` | `button`, `line_sensor`, `motion_sensor`, `light_sensor`, `distance_sensor`, `rotary_encoder` | `led_board`, `led_bar`, `traffic_lights` |

The words are gpiozero's: `on`, `off`, `toggle`, `blink`, `pulse`, `value`, `is_active`, `when_pressed`, `when_released`,
`when_held`, `wait_for_press`, `hold_time`, `bounce_time`, `source`. `wait_forever()` is gpiozero's `pause()`.

### A circuit checks first

```
rig := circuit {
    lamp := led(17);
    button(2).when_pressed { lamp.toggle(); };
};
...
rig.close();
```

or step by step: `rig := new circuit(); lamp := rig.led(17); sensor := rig.i2c(0x76); rig.check();`.

`check()` reports every problem at once, before any pin is touched: a pin used twice, a GPIO on a pin an enabled bus
owns, a pin that is not on this board's header, an I2C address nobody answers, a serial port that is not there, a
machine without a GPIO chip. PWM asked of a pin without hardware PWM is a note (it runs as software PWM). A device made
on its own runs the same checks for itself and throws before touching its pin.

### The expert door

The pin layer is public: `gpio_chip` and `gpio_line` (one line, with edge events carrying the kernel's nanosecond
timestamp), `lines` (up to 64 lines read or written in ONE ioctl), `i2c_bus` and `i2c_transaction`, `spi_device`,
`serial_port` (also on Windows and macOS: talk to an Arduino from a PC with the same code), `pwm_channel`, `kernel_led`.

```
chip := gpio_chip.for_board()!!;
bus := new lines(chip, new _int64[] { 17, 27, 22, 23 }, output);
for(i : _int64 = 0; i < 1000000; i++) { bus.write(i & 15); }     // one ioctl a write, nothing allocated
bus.close();
```

The fast paths allocate nothing per call and check nothing: `lines.write` / `read`, a reused `i2c_transaction`, SPI with
the caller's buffers. Edge events are read from the line's file descriptor on a fiber, so `when_pressed` costs no thread.

## Testing without a Pi

In a test, `test_pins()` makes every pin a mock that the test drives and reads (it refuses to work outside a test):

```
tests "greenhouse" {
    test "a button toggles the LED" {
        pins := test_pins();
        light := new led(17);
        press := new button(2);
        press.when_pressed { light.toggle(); };
        pins.mock(2).drive_low();
        sleep(0.1);
        expect(pins.mock(17).state()).should_be(1);
    }
}
```

## On the Pi: the first run

First run on a Raspberry Pi Zero 2 W (64-bit Pi OS): the board, its chip and its header map found, LEDs driven, the
benchmark below. On a new board, do this, in order:

1. `sharp` and `sharpc -V` work (the `linux-arm64` release).
2. `println(circuit.diagnose());` prints the board's model, the GPIO chips with their labels and line counts, the
   I2C buses, the SPI devices, the serial ports and the PWM chips. Check that it names your Pi.
3. The blink program above with an LED (and a resistor) on GPIO17.
4. `println(circuit.benchmark(17));` measures toggles a second; with a wire from GPIO17 to GPIO27,
   `circuit.benchmark(17, 27)` also measures edge-to-handler latency as a histogram and the collector's pauses.
   Put the numbers here.

| on the Pi | `lines.write()` | `led.on()/off()` | gpiozero, same loop | edge to handler (median / p99) | longest collector pause |
|---|---|---|---|---|---|
| Zero 2 W, `sharpc -O` | 183,618 toggles/s | 158,170 toggles/s | 27,000 toggles/s | (not measured yet) | 0.44 ms |

`lines.write()` is one ioctl a toggle, so it is about what the kernel interface allows on that board; the device layer
keeps 86% of it, about six times gpiozero's speed with the same loop.

Your user needs to be in the `gpio`, `i2c` and `spi` groups (Pi OS does this for the first user); I2C and SPI are
switched on with `raspi-config`.

Not yet run on hardware: edge events from a real line, I2C, SPI, sysfs PWM, serial ports (Linux, Windows, macOS). Everything above
the pin layer runs in the tests on the mock pins.

## Tests

```
sharpc -P . -tests -run
```

90 tests: the struct layouts, the board maps, the pins, the outputs, the inputs and the circuit checks, all on the mock
pins; `diagnose()` and `benchmark()` on the mock.

## What is not here

- Bit-banged timing-critical protocols (WS2812 NeoPixels, DHT11/22). No user-space program on Linux can time those
  reliably; use SPI or a microcontroller.
- gpiozero's remote pins (pigpio over the network), its `SPI`-based analogue devices (MCP3008 ...), `CPUTemperature`,
  `PingServer` and the other internal devices, `LEDCharDisplay`, `Robot`, `SnowPi` and the other boards.
- Sensor and display drivers (BME280, SSD1306, PCA9685 ...): each will be a small package of its own on this one.
- Pin maps for boards other than the Raspberry Pi: any board works by chip and line number; a named map can be added.
- Real-time guarantees: Linux schedules with tens to hundreds of microseconds of jitter. Fine for buttons, sensors,
  servos and relays; not for a flight controller.

## License

Apache 2.0, see LICENSE. Ported from python-periphery (Copyright (c) 2015-2026 vsergeev / Ivan (Vanya) A. Sergeev, MIT)
and gpiozero (Copyright (c) 2015-2026 Ben Nuttall, Dave Jones and contributors, BSD-3); their licenses are in NOTICE.
