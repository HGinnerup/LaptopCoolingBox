# LaptopCoolingBox

Firmware for an Arduino Nano that runs a laptop stand at a desk: the fans under the laptop, an RGB LED strip, and the up and down movement of a sit-stand desk, all from six buttons on the stand.

A laptop under load gets hot and loud, and its own fans can only do so much.
This box adds fans underneath that you set by hand, shows how fast they spin on the LED strip, and puts the desk's height control next to the keyboard.
It is a personal build, and its code is a compact example of non-blocking, interrupt-driven embedded C++ for anyone building something similar.

## What it does

- **Fans:** sets fan power with PWM in eight steps, and measures the real fan speed (RPM) from the fan's tachometer signal.
- **LED strip:** drives 23 WS2812B LEDs with three modes: colour by fan speed (from about 200 to 1900 RPM across the hue wheel), solid white, and a rainbow fade.
- **Feedback:** when you change fan power, the strip briefly shows a bar whose length is the new power level, then returns to its mode.
- **Brightness:** steps up and down on a squared curve, so the steps are finer at the dim end, where the eye notices them most.
- **Desk height:** raises or lowers the desk for as long as you hold the buttons, and stops when you let go.

### Buttons

| Button | Pin | Press | With fan-mode held |
|---|---|---|---|
| Fan mode | D4 | (no action yet) | |
| Fan up | D9 | Fan power +1 step | Raise desk while held |
| Fan down | D11 | Fan power −1 step | Lower desk while held |
| LED mode | D7 | Next light mode | |
| LED up | D6 | Brighter | |
| LED down | D8 | Dimmer | |

## How it is built

The sketch is [BoxController/BoxController.ino](BoxController/BoxController.ino); each part of the hardware has its own small class in [BoxController/headers](BoxController/headers).

- **Nothing blocks.** There is no `delay()`: `loop()` calls a `tick()` on every button, the desk controller and the LED strip, and each one checks `millis()` to decide whether it has work to do.
  Buttons, animations at 60 frames per second and the desk all run side by side on one 16 MHz core.
- **Fan speed by interrupt.** The tachometer pin raises an interrupt on each falling edge; the handler times the gap between pulses in microseconds and turns it into RPM (two pulses per revolution).
  The reading is smoothed with an integer moving average (`avg += (rpm >> 4) - (avg >> 4)`), cheap enough to run inside the interrupt, before it colours the LED strip.
- **Pins as template parameters.** `FanController` takes its pins and its RPM callback as template parameters, so the interrupt handler can be a static member function, which is what `attachInterrupt` accepts, while the pins and callback stay part of the fan's type.
  `LedStripController` is templated on its pin and length, so the LED buffer is sized at compile time with no heap use.
- **Debounced buttons with push and release events.** Each button is polled with a 5 ms software debounce and calls a push and an optional release callback; the release event is what stops the desk.
- **Animations behind one interface.** Light modes derive from `BaseAnimation`, which owns the frame timing; a new mode only has to say which colours to set.

The whole firmware uses about 9.4 KB of the Nano's 30 KB flash and 731 of its 2048 bytes of RAM (FastLED 3.10, Arduino AVR core 1.8).

## Hardware

- Arduino Nano (ATmega328P).
- PC fans with a PWM input and a tachometer output; PWM on D3, tachometer on D2 (the interrupt pin, with the internal pull-up).
- A WS2812B LED strip of 23 LEDs, data on D5.
- Six push buttons from the pins above to ground (internal pull-ups, active low).
- Desk raise and lower outputs on D12 and D13, high while moving; they must go through a circuit that suits your desk's controller, such as optocouplers across its up and down buttons.

The wiring diagram and the enclosure are not part of this repository.
Pins, LED count and step sizes are set at the top of `BoxController.ino`.

## Build and upload

You need the [Arduino IDE](https://www.arduino.cc/en/software) or [arduino-cli](https://arduino.github.io/arduino-cli/), the Arduino AVR core and the [FastLED](https://github.com/FastLED/FastLED) library.

With arduino-cli:

```sh
arduino-cli core install arduino:avr
arduino-cli lib install FastLED
arduino-cli compile -b arduino:avr:nano BoxController
arduino-cli upload  -b arduino:avr:nano -p /dev/ttyUSB0 BoxController
```

Older Nano clones need the old bootloader: use `-b arduino:avr:nano:cpu=atmega328old`.
In the Arduino IDE, open `BoxController/BoxController.ino`, pick *Arduino Nano* and upload.

Debug output is on by default: button presses and desk movement are printed on the serial port at 1,000,000 baud.
Turn it off by removing `#define DEBUG` at the top of the sketch, or turn on the RPM print with `DEBUG_PRINT_RPM`.

## Limits

- The build stops on Linux, where file names are case sensitive: `headers/BoxController.h` includes `arduino.h` instead of `Arduino.h`.
  It builds as it is where file names are not case sensitive (the default on Windows and macOS); on Linux, change that line first.
- Fan PWM uses the Arduino's default PWM frequency on D3 (about 490 Hz), not the 25 kHz of the 4-pin PC fan specification; check that your fans accept it.
- The fan-mode button only works as a modifier for the desk; on its own it does nothing yet.
- The desk moves only while the buttons are held; there are no stored heights.

## Licence

[MIT](LICENSE).
