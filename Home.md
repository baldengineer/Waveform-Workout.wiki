Waveform Workout is a two-output signal source for checking an oscilloscope and practicing its controls. The Rev 1 firmware provides repeating waveforms, DC levels, XY patterns, and trigger exercises. You can run every exercise from the front panel. USB adds a serial console for reading and editing settings.

- [Quick start](#quick-start)
- [Board connections and test points](#board-connections-and-test-points)
- [Front-panel controls](#front-panel-controls)
- [Oscilloscope exercises](#oscilloscope-exercises)
- [USB serial console](#usb-serial-console)
- [Optional OLED](#optional-oled)
- [How the firmware works](#how-the-firmware-works)

## Quick start

1. Fit JP1 and set SW1 to the connected power source (USB or battery). If you need to program a board, follow the [firmware build and flash instructions](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#build-and-flash).
2. Connect scope CH1 to output **A (J2)**. For two-channel exercises, connect CH2 to **B (TP3)**. Use board ground **TP4** for the probe ground clips.
3. Set the scope inputs to **1 MΩ** and **DC coupling**. If using probes, match the scope's probe setting to the probe attenuation. Start at about **500 mV/div** and **200 µs/div**, with a rising-edge trigger on CH1 near **+0.75 V**.
4. With no valid saved settings, both outputs show a nominal **1 kHz sine at 1 Vpp**, centered at **+0.75 V**. The trace should span about **+0.25 V to +1.25 V**, with a **1 ms** period. A previously used board starts with its last saved settings. Use the [USB serial console](#usb-serial-console) to enter the defaults if you want to reproduce this check.

## Board connections and test points

The maps show the Rev 1 PCB. The top view has the BNC on the left. Flip the board left to right for the bottom view.

[![Top view of the Rev 1 PCB with the controls, connectors and all 17 test points labeled](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-top.svg)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-top.svg)

[![Bottom view of the Rev 1 PCB with the BNC, battery and jumper pads and the output B test point labeled](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-bottom.svg)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-bottom.svg)

For a scope check, use **J2 (A OUT)**, **TP3 (B OUT)** and **TP4 (GND)**. TP3 is accessible from either side. The other test points and the ground loops are on the top.

## Front-panel controls

- When the panel is dark, press **MODE** or **VALUE** once to show the current row and value. The wake press leaves the signal and saved settings as they were.
- While the panel is lit, **MODE** advances through **SHAPE → AMP → FREQ → DC → XY → TRIG → SHAPE**. **VALUE** cycles through the choices in the active row.
- After about two seconds without a new press, the indicator pixels and optional OLED go dark. The outputs keep running. Holding a button leaves the timeout in effect.
- Each edit saves the active row and the value of each row in EEPROM. Switching away from a row preserves its value for the next visit. RESET reloads the saved selection.

## Oscilloscope exercises

![MODE and VALUE matrix showing button order and choices for all six exercise rows](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/mode-value-matrix.svg)

| Panel row | VALUE choices in cycle order | What comes out |
| --- | --- | --- |
| **SHAPE** | Sine, square, triangle | Matching waveforms on A and B, centered at +0.75 V. |
| **AMP** | 200 mVpp, 500 mVpp, 1 Vpp | Adjusts the peak-to-peak amplitude of the shared waveform. |
| **FREQ** | 100 Hz, 1 kHz, 10 kHz | Adjusts the frequency of the shared waveform. The periods are 10 ms, 1 ms, and 100 µs. |
| **DC** | +250 mV, +500 mV, +1 V | The selected steady voltage appears on both outputs. |
| **XY** | 0°, 90°, 180° | Two 1 kHz sines at the saved AMP setting. The selected phase is B relative to A. |
| **TRIG** | Rare pulse, pulse width, missing pulse | A carries the logic-level exercise. B marks an event in the sequence. |

**Shape, amplitude, and frequency.** These three rows edit one waveform. For example, select square in SHAPE, 500 mVpp in AMP, and 10 kHz in FREQ. The resulting square wave has all three settings. Compare the scope's automatic measurements with the values you selected. For DC, use DC coupling and check where the trace sits relative to ground.

**XY.** Connect both channels, give them equal vertical scales, center both traces, and select the scope's XY display. With A on X and B on Y, expect a rising diagonal at 0°, a circle at 90°, and a falling diagonal at 180°. At 90°, normal time display shows B leading A by 250 µs. Firmware builds that include the upcoming **drift** preset add a fourth choice after 180°. A runs at 1,000 Hz and B at 1,001 Hz, so the figure cycles through lines, ellipses, and circles as the relative phase makes one full turn per second. The center value LED lights blue for drift.

### Trigger exercises

Use normal time display. View A on CH1 and B on CH2. Start with a rising-edge trigger on B at about the midpoint of its logic swing. This places the event at a repeatable point on screen. Then try triggering from A with the scope's pulse-width or timeout trigger, if available.

| TRIG choice | Output A | Output B | What to try on A |
| --- | --- | --- | --- |
| **Rare pulse** | A 50 µs high pulse every 100 µs, with one 2 µs pulse in each 100 ms sequence. | A 10 µs marker at the short pulse. | Trigger on a positive pulse shorter than 10 µs. |
| **Pulse width** | High pulses of 10 µs, 40 µs, and 80 µs, starting 100 µs apart. The sequence repeats every 300 µs. | A 10 µs marker at the start of the 10 µs pulse. | Trigger on a positive pulse wider than 60 µs to isolate the 80 µs pulse. |
| **Missing pulse** | A 50 µs high pulse every 100 µs, with one pulse omitted in each 100 ms sequence. | A 10 µs marker where the omitted pulse would start. | Trigger on a low pulse wider than 100 µs, or use the scope's dropout trigger. |

## USB serial console

With the board powered, connect a USB **data** cable and open the new serial port. Use **115200 baud, 8 data bits, no parity, one stop bit, and hardware flow control off**. Press Enter for the `trainer:~$` prompt. Tab completes commands. The arrow keys recall command history.

```text
trainer settings show
trainer settings set shape sine
trainer settings set amp 1Vpp
trainer settings set freq 1kHz
trainer settings set mode shape
```

This reads the saved settings, then restores the quick-start waveform. `trainer settings set <field> <value>` applies and saves one change. An edit to another row keeps the active mode selected. Select that row with `trainer settings set mode <row>` when you want its output. Enter names and waveform values with the capitalization shown below.

| Field | Accepted values | Default |
| --- | --- | --- |
| `mode` | `shape`, `amp`, `freq`, `dc`, `xy`, `trig` | `shape` |
| `shape` | `sine`, `square`, `triangle` | `sine` |
| `amp` | `200mVpp`, `500mVpp`, `1Vpp` | `1Vpp` |
| `freq` | `100Hz`, `1kHz`, `10kHz` | `1kHz` |
| `dc` | `250mV`, `500mV`, `1V` | `250mV` |
| `xy` | `0deg`, `90deg`, `180deg`, plus `drift` on builds that include it | `0deg` |
| `trig` | `rare-pulse`, `pulse-width`, `missing` | `rare-pulse` |
| `oled_addr` | `0x3C`, `0x3D` (takes effect after reset) | `0x3D` |

For example, to select the 90° XY exercise from any mode, run the following commands.

```text
trainer settings set xy 90deg
trainer settings set mode xy
```

If the port disappears, check the USB cable and board power, then reopen the terminal after the device reconnects. With USB cable power present, the firmware attaches the console at a measured board supply of 3.1 V or higher and detaches below 3.0 V. With the board independently powered, the buttons and outputs work with USB disconnected.

## Optional OLED

Connect an I²C SSD1306 to **J6** before power-up. The default build expects a **128×64** display at 7-bit address **0x3D**. The display shows the active row and value when the panel wakes. The trainer also runs with J6 empty.

For a blank display, run `i2c_scan` in the USB console to find the address. If it reports `0x3C`, run `trainer settings set oled_addr 0x3C`, press RESET, and then press either panel button. Use the [128×32 build overlay](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#optional-ssd1306-oled) for that display size.

## How the firmware works

- **Startup and settings.** The Zephyr application on the STM32L072 loads the newest valid EEPROM record and starts the selected output. The buttons and shell feed the same settings handler. Two checksummed records let the firmware recover the previous saved settings if a write is interrupted. [Application and settings code](https://github.com/baldengineer/Waveform-Workout/tree/main/firmware/app/src)
- **Analog playback.** For a repeating waveform, the application prepares 48 paired A/B samples per cycle. TIM6 clocks circular DMA into the two DACs, so both outputs update together. The sample clock changes with the selected frequency. DC mode loads a fixed DAC value on each output. [Analog and digital output code](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/app/src/outputs.c)
- **Trigger playback.** The board switches to its digital output path. Synchronized timers TIM21 and TIM2 drive A and B, and DMA updates the pulse widths for each 100 µs slot. [Exercise definitions](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/app/src/lesson.c)
- **Panel and idle.** The CPU sleeps between application events while the timers and DMA keep playing. The button window controls the indicator pixels and optional OLED power. D12 flashes briefly every five seconds during normal operation and stays lit after a setup or update error. [Firmware structure and tests](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#firmware-structure-and-host-check)
