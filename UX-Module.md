# Overall design choices and resources

This page captures design choices, design resources and links to concrete designs.
Components and technologies are chosen to provide a low cost UX module that can be manufactured in high volume using automated assembly techniques.

All module designs shall contain a display and an input device, typically based on switches.

## Common design choices

- A single PCB that can be easily integrated into a microcontroller based product.
- The module can be connected to the host board using a 4/5 pin, 0.1" pitch pin header which allows direct soldering or plug-in via a pin header socket.
- The module can be fastened/stabilized via 4 mounting holes in the PCB – one in each corner.
- I2C interface will be used for communication between micro controller and display/input devices.
- H/W Interface (0.1" pitch pin header)
  1. GND
  2. VDD (Voltage supply, typically 3-3.3V)
  3. SCL (I2C clock)
  4. SDA (I2C data)
  5. INT (Interrupt for keypress capture - optional)
  6. VDIS? (Display voltage supply, typically 6.5 - 9V)
     Can be omitted if the display module or UX module contains a boost converter)

## Output (Displays)

Displays can be either a display with a display controller and a flex-PCB cable that can be soldered onto the UX Module, or be a display module with a PCB holding the display, interface circuitry (voltage regulater etc) and a 0.1" pin header for host connection.

- OLED
  - 0.96", white, 128x64, CH1115 [Shenzhen Allvision Tech N096-6428TSWMG01-H13](https://www.lcsc.com/product-detail/span-style-background-color-ff0-OLED-span-Displays-Modules_Shenzhen-Allvision-Tech-N096-6428TSWMG01-H13_C2890611.html) ([pdf](https://datasheet.lcsc.com/lcsc/2109031030_Shenzhen-Allvision-Tech-N096-6428TSWMG01-H13_C2890611.pdf))
  - 0.91", white, 128x32 [Shenzhen Allvision Tech N091-2832TSWFG04-H15](https://www.lcsc.com/product-detail/span-style-background-color-ff0-OLED-span-Displays-Modules_Shenzhen-Allvision-Tech-N091-2832TSWFG04-H15_C2909625.html) ([pdf](https://datasheet.lcsc.com/lcsc/2111011130_Shenzhen-Allvision-Tech-N091-2832TSWFG04-H15_C2909625.pdf))
- LCD (Character)
  - Module, backlit monochrome, 16x2, 5V [HS HS0802](https://www.lcsc.com/product-detail/span-style-background-color-ff0-LCD-span-Displays-Modules_HS-HS0802_C2939933.html) ([pdf](https://datasheet.lcsc.com/lcsc/2201211430_HS-HS0802_C2939933.pdf))
- LCD (Graphical)
  - TODO
- eInk (Monochrome, Bicolor, Tricolor)
  - TODO

## Input (Switches)

- Discrete tactile switches in Up, Down, Left, Right, OK, Cancel pattern
- Joystick Digital X, Y, Push
- Rotary Encoder Left/Right/Push via A, B, Switch pins
  - APIs
    - RawEncoder
      - Features
        Configurable debounce period
      - Properties
        - interfaceMode: (POLLING, INTERRUPT)
        - port/pin
        - debounceTimeMillis: uint32_t
        - debounceDurationMillis: uint_8 (20ms)
        - callbackFunction: std::function<RawState()> or nullptr
        - rawState: RawState
          Maintained and returned when calling getRawState or when generating callback
          - rotationPosition: int16_t (-n/0/+n, reset to 0 when calling getRawState or when generating Callback)
          - isPressed: bool
          - pressedStateDurationMillis: uint16_t
          - precedingInverseStateDurationMillis: uint16_t
      - Methods
        - poll(): bool (returns true if RawState has changed since the last callback or call to `getRawState()`)
          Must be called at short intervals if not using Interrupt HardwareInterfaceMode).
          Returns true if state has changed since last callback or call to getRawState()
        - getRawState(): RawState 
        - setCallback(std::function<RawState()>)
    - EventEncoder<T>
      - Features
        - Progressive acceleration support for rotation with adjustable agressivity
        - If using an eventFilter including all Events, the following series of events will be generated when...
          - Double clicking: ButtonDown, SingleClick, ButtonUp, ButtonDown, DoubleClick, ButtonUp
          - Clicking and holding down the button for 4 seconds: ButtonDown, LongClick, ClickAndHold, ButtonUp 
      - Properties
        - rawEncoder: RawEncoder 
        - doubleClickMaximumPause (500ms)
        - longClickMinimumPressDuration (1s)
        - clickAndHoldMinimumPressDuration (3s)
        - eventState: EventState
          Maintained and returned from calls to getEventState() and callbacks
          - event: Events enum
          - counterValue
          - counterMinimum
          - counterMaximum
          - eventFilter: uint8 (EventName | EventName ...)
      - Methods
        - poll(): bool
          Returns true if EventState has changed since the last callback or call to `getEventState()`)
          Must be called at short intervals if not using Interrupt HardwareInterfaceMode.
        - getEventState(): RawState 
        - setCallback(std::function<EventState()>)

      - Events (enum)
        - ButtonDown =   0x00000001
        - ButtonUp =     0x00000010
        - SingleClick =  0x00000100
        - DoubleClick =  0x00001000
        - TripleClick =  0x00010000
        - LongClick =    0x00100000
        - ClickAndHold = 0x01000000
        - Rotation =     0x10000000

## Other Components

SMD components will be used, where possible, for automated manufacturing/assembly.

Components should be chosen for high worldwide availability and must have comprehensive design resources (datasheets, 3D design models, [SPICE model](https://en.wikipedia.org/wiki/SPICE)) and must not be end-of-life.

I2C port expander for reading swiches
- [NXP Semicon PCA9557PW](https://www.lcsc.com/product-detail/I-O-span-style-background-color-ff0-Expanders-span_NXP-Semicon-PCA9557PW-118_C141380.html) ([Datasheet](https://datasheet.lcsc.com/lcsc/1810010521_NXP-Semicon-PCA9557PW-118_C141380.pdf))

## PCB

Schematic diagrams and PCB will be designed using [KiCAD 6 (transitioning to 7)](https://www.kicad.org/)

## Drivers, API

C++ firmware drivers for display and inputs will be available as part of the module.

MCU and architecture variants is supported via an interface header file.

An interface header file for Arduino API will also be available (requires `arduino.h`and its dependencies to be available on the include path)