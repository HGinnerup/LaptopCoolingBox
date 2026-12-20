# LaptopCoolingBox

Firmware for an Arduino Nano that runs a laptop stand at a desk: the fans under the laptop, an RGB LED strip, and the up and down movement of a sit-stand desk, all from six buttons on the stand.

A laptop under load gets hot and loud, and its own fans can only do so much.
This box adds fans underneath that you set by hand, shows how fast they spin on the LED strip, and puts the desk's height control next to the keyboard.
It is a personal build, and its code is a compact example of non-blocking, interrupt-driven embedded C++ for anyone building something similar.

![The stand at the desk: three fans under the laptop, the LED strip glowing through the front cut-outs, and the six buttons in the right-hand cut-out](docs/images/stand.jpg)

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

### How it runs

`loop()` never waits; it asks each part in turn whether it has work to do.
The fan's tachometer is the only thing that interrupts it.

```mermaid
flowchart TB
    subgraph main["loop(), never waits"]
        direction LR
        B["6 × ButtonController.Tick()<br/>5 ms debounce"] --> T["TableHeightController.tick()<br/>stops the desk when due"] --> L["LedStripController.tick()"]
    end
    B -- "push / release callbacks" --> C["fan power ± one step, with a 1 s power bar on the strip<br/>desk raise, lower, stop<br/>light mode, brightness"]
    L --> R["current animation<br/>redraws only when its frame is due"]
    subgraph isr["interrupt, each tachometer pulse"]
        direction LR
        P["time since last pulse → RPM"] --> M["moving average"] --> H["LedStripRpmHue.setRpm()"]
    end
    H -. "colour by RPM" .-> R
```

### How the code is organised

Each piece of hardware has one class in its own header; the sketch only sets the pins and connects buttons to actions.

```mermaid
classDiagram
    direction LR
    class BoxController_ino {
        pin numbers
        button callbacks
        setup()
        loop()
    }
    class ButtonController {
        Tick()
        isPressed()
    }
    class FanController {
        template: read pin, write pin, RPM callback
        setPower()
        static interrupt handler
    }
    class LedStripController {
        template: data pin, LED count
        setAnimation()
        displayIndicator()
        tick()
    }
    class TableHeightController {
        beginRaise()
        beginLower()
        stopMovement()
        tick()
    }
    class BaseAnimation {
        frame timing
        setLedColors()*
        tick()
    }
    BoxController_ino --> ButtonController : 6 ×
    BoxController_ino --> FanController
    BoxController_ino --> LedStripController
    BoxController_ino --> TableHeightController
    LedStripController --> LedStrip
    LedStripController --> BaseAnimation
    BaseAnimation <|-- LedStripRpmHue
    BaseAnimation <|-- LedStripSolidColor
    BaseAnimation <|-- LedStripHueFade
```

## Built to be maintained, and to fit

The Nano has 2 KB of RAM and one core, and the box has to react to a button while it animates the strip and counts fan pulses.
These are the choices in the code that keep it small, quick and easy to change.

**Maintainable**

- **One class per device**, each in its own header under [BoxController/headers](BoxController/headers); the sketch itself is pin numbers, six short callbacks, `setup()` and `loop()`.
- **All pins in one block** at the top of the sketch, behind a `pin` type, so rewiring the box is a one-line change.
- **One button class for all six buttons.** What a button does is a callback passed in, so the same debounce code serves the fan, the lights and the desk.
- **A new light mode is one small class**: derive from `BaseAnimation`, set the colours in `setLedColors()`, and add it to the list in the sketch; the frame timing comes for free.
- **Debug output by compile-time switches** (`DEBUG_PRINT_BUTTON`, `DEBUG_PRINT_RPM`, `DEBUG_PRINT_TABLEHEIGHT`): turned off, the print code is not compiled in at all.
- **Small steps in the history**: 29 commits, each one change with a plain message, such as *Moved fanWrite to a PWM pin* or *Made button not use interupts*.

**Efficient**

- **No heap.** Every object is created once at start-up, and the LED buffer's size is a template parameter, so memory use is known at compile time: 731 of 2048 bytes of RAM.
- **Pins and callbacks resolved at compile time.** `FanController` and `LedStripController` are templates, so there is no lookup at run time and the interrupt handler is a plain static function.
- **Redraw only when needed.** Animations redraw at most 60 times a second, and the solid colour, with a frame rate of 0, draws only when it is chosen.
- **No busy waiting.** The debounce and the desk's movement are timed with `millis()`, so a held button never stops the strip or the fan reading.
- **Integer maths.** The RPM average is two shifts and an add, and the brightness curve is an integer multiply and divide.
- **Small result:** 9,360 bytes of the Nano's 30,720 bytes of flash (30%), with FastLED 3.10 and Arduino AVR core 1.8.

**Where it could go further**

- The interrupt handler does more than it needs to: it converts to RPM with a floating-point division and calls the LED callback from inside the interrupt.
  Counting pulses in the interrupt and doing the rest in `loop()` would keep it shorter.
- The RPM value is shared between the interrupt and `loop()` without `volatile` or a guarded read; on an 8-bit chip a 16-bit read can, rarely, see half an update.
  In this box the worst case is one wrong LED colour for a frame.

## Hardware

- Arduino Nano (ATmega328P).
- PC fans with a PWM input and a tachometer output; the code drives them from one PWM pin, D3, and reads one tachometer on D2 (an interrupt pin, with the internal pull-up).
- A WS2812B LED strip of 23 LEDs, data on D5.
- Six push buttons from the pins above to ground (internal pull-ups, active low).
- Desk raise and lower outputs on D12 and D13, high while moving; they must go through a circuit that suits your desk's controller, such as optocouplers across its up and down buttons.
  D13 is also the Nano's built-in LED, so it lights while the desk goes down.

The signal wiring, as set in the sketch:

```mermaid
flowchart LR
    subgraph nano["Arduino Nano"]
        D2["D2 (interrupt)"]
        D3["D3 (PWM)"]
        D5["D5"]
        BTN["D4, D9, D11<br/>D7, D6, D8"]
        D12["D12"]
        D13["D13"]
    end
    FAN["PC fans"] -- "tachometer" --> D2
    D3 -- "PWM speed" --> FAN
    D5 -- "data" --> LED["WS2812B strip, 23 LEDs"]
    SW["6 push buttons to GND<br/>fan: mode, up, down<br/>LED: mode, up, down"] --> BTN
    D12 -- "raise" --> ISO["isolating circuit,<br/>e.g. optocouplers"]
    D13 -- "lower" --> ISO
    ISO --> DESK["sit-stand desk controller"]
```

Power wiring is not shown; fans and a strip of this size usually need a supply of their own, with its ground shared with the Nano.
Pins, LED count and step sizes are set at the top of `BoxController.ino`.

![Inside the box: three Arctic fans, the WS2812B strip along the front edge, and an Arduino-compatible board (a Freeduino in this photo) with a small add-on board](docs/images/inside.jpg)

![From below: the Arduino Nano on a breadboard, a power converter board with heatsinks, and the button board behind the front cut-out](docs/images/underside.jpg)

The enclosure is laser-cut plywood; its drawings are not part of this repository.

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
