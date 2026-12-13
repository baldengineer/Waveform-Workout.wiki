Waveform Workout is a two-output signal source for checking an oscilloscope and practicing its controls. The Rev 1 firmware provides repeating waveforms, DC levels, XY patterns, and trigger exercises. You can run every exercise from the front panel or use the trainer shell over USB or J-Link RTT.

- [Quick start](#quick-start)
- [Board connections and test points](#board-connections-and-test-points)
- [Front-panel controls](#front-panel-controls)
- [Oscilloscope exercises](#oscilloscope-exercises) and [scope screenshots](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots)
- [USB serial console](#usb-serial-console) or [J-Link RTT](#j-link-rtt)
- [Trainer commands](#trainer-commands)
  - [Saved settings](#saved-settings)
  - [Temporary frequency and XY drift](#temporary-frequency-and-xy-drift)
  - [Board ID and LEDs](#board-id-and-leds)
- [Optional OLED](#optional-oled)
- [How the firmware works](#how-the-firmware-works)

## Quick start

1. Fit JP1 and set SW1 to the connected power source (USB or battery). If you need to program a board, follow the [firmware build and flash instructions](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#build-and-flash).
2. Connect scope CH1 to output **A (J2)**. For two-channel exercises, connect CH2 to **B (TP3)**. Use board ground **TP4** for the probe ground clips.
3. Set the scope inputs to **1 MΩ** and **DC coupling**. If using probes, match the scope's probe setting to the probe attenuation. Start at about **500 mV/div** and **200 µs/div**, with a rising-edge trigger on CH1 near **+0.75 V**.
4. With no valid saved settings, both outputs show a nominal **1 kHz sine at 1 Vpp**, centered at **+0.75 V**. The trace should span about **+0.25 V to +1.25 V**, with a **1 ms** period. A previously used board starts with its last saved settings. Use the [trainer commands](#trainer-commands) to restore this waveform.

## Board connections and test points

The maps show the Rev 1 PCB. The top view has the BNC on the left. Flip the board left to right for the bottom view.

[![Top view of the Rev 1 PCB with the controls, connectors and all 17 test points labeled](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-top.svg)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-top.svg)

[![Bottom view of the Rev 1 PCB with the BNC, battery and jumper pads and the output B test point labeled](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-bottom.svg)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/board-bottom.svg)

For a scope check, use **J2 (A OUT)**, **TP3 (B OUT)** and **TP4 (GND)**. TP3 is accessible from either side. The other test points and the ground loops are on the top.

## Front-panel controls

- When the indicators are dark, tap **MODE** or **VALUE** once to see the current row and value. This first tap leaves the signal and settings unchanged.
- While the indicators are lit, tap **MODE** to advance on release through **SHAPE → AMP → FREQ → DC → XY → TRIG → SHAPE**. Press **VALUE** to cycle through the choices in the active row.
- Hold **MODE** for three seconds to start or stop the [rainbow animation](#board-id-and-leds), even when the panel is dark. A hold leaves the selected row and waveform unchanged.
- By default the LEDs and optional OLED go dark two seconds after the last button press. The outputs keep running. The `led_timeout` command changes the LED timer independently of the OLED.
- Each button edit saves the active row and the value of each row in EEPROM. Switching away from a row preserves its value for the next visit. RESET reloads the saved selection.

## Oscilloscope exercises

![MODE and VALUE matrix showing button order and choices for all six exercise rows](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/mode-value-matrix.svg)

Select a mode name to see its [oscilloscope screenshots](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots).

| Panel row | VALUE choices in cycle order | What comes out |
| --- | --- | --- |
| [**SHAPE**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#shape) | Sine, square, triangle | Matching waveforms on A and B, centered at +0.75 V. |
| [**AMP**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#amp) | 200 mVpp, 500 mVpp, 1 Vpp | Adjusts the peak-to-peak amplitude of the shared waveform. |
| [**FREQ**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#freq) | 100 Hz, 1 kHz, 10 kHz | Adjusts the frequency of the shared waveform. The periods are 10 ms, 1 ms, and 100 µs. |
| [**DC**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#dc) | +250 mV, +500 mV, +1 V | The selected steady voltage appears on both outputs. |
| [**XY**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#xy) | 0°, 90°, 180°, then drift presets labeled 0.1, 0.3 or 0.5 Hz | Two sines at the saved AMP setting. B has a fixed phase relative to A or runs slightly faster in drift. |
| [**TRIG**](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#trig) | Rare pulse, pulse width, missing pulse | A carries the logic-level exercise. B marks an event in the sequence. |

**Shape, amplitude, and frequency.** These three rows edit one waveform. For example, select square in SHAPE, 500 mVpp in AMP, and 10 kHz in FREQ. The resulting square wave has all three settings. Compare the scope's automatic measurements with the values you selected. For DC, use DC coupling and check where the trace sits relative to ground.

**XY.** Select the scope’s XY display and put A on X and B on Y. Center both traces and adjust the axes so one volt spans the same distance in both directions. Expect a rising diagonal at 0°, a circle at 90°, and a falling diagonal at 180°. On a wide plot, equal volts per division can stretch the circle into an ellipse. In time view at 90°, B leads A by 250 µs.

**XY drift.** The three green VALUE positions indicate the fixed phases. After 180°, press VALUE to cycle through the three blue drift settings, then back to green 0°. Output B runs slightly faster than A, so the figure moves through lines, ellipses and circles. The OLED shows the requested rate. The timer rounds it to one of the rates below.

| Blue LED | Shell preset | Nominal difference between B and A | Time per turn |
| --- | --- | ---: | ---: |
| VALUE 1 | `xy drift0.1` | 0.084 Hz | 11.95 s |
| VALUE 2 | `xy drift0.3` | 0.251 Hz | 3.98 s |
| VALUE 3 | `xy drift0.5` | 0.502 Hz | 1.99 s |

Enter `amp 1Vpp`, `xy drift0.1` and then `mode xy` to reproduce the [drift screenshots](https://github.com/baldengineer/Waveform-Workout/wiki/Oscilloscope-Screenshots#xy-drift). The older `xy drift` command selects the first blue setting. You can also [change the speed temporarily](#temporary-frequency-and-xy-drift).

### Trigger exercises

Use normal time display. View A on CH1 and B on CH2. Start with a rising-edge trigger on B at about the midpoint of its logic swing. This places the event at a repeatable point on screen. Then try triggering from A with the scope's pulse-width or timeout trigger, if available.

| TRIG choice | Output A | Output B | What to try on A |
| --- | --- | --- | --- |
| **Rare pulse** | A 50 µs high pulse every 100 µs, with one 2 µs pulse in each 100 ms sequence. | A 10 µs marker at the short pulse. | Trigger on a positive pulse shorter than 10 µs. |
| **Pulse width** | High pulses of 10 µs, 40 µs, and 80 µs, starting 100 µs apart. The sequence repeats every 300 µs. | A 10 µs marker at the start of the 10 µs pulse. | Trigger on a positive pulse wider than 60 µs to isolate the 80 µs pulse. |
| **Missing pulse** | A 50 µs high pulse every 100 µs, with one pulse omitted in each 100 ms sequence. | A 10 µs marker where the omitted pulse would start. | Trigger on a low pulse wider than 100 µs, or use the scope's dropout trigger. |

## USB serial console

The default firmware uses USB. With the board powered, connect a USB **data** cable and open the new serial port. Use **115200 baud, 8 data bits, no parity, one stop bit, and hardware flow control off**. Press Enter for the `trainer:~$` prompt. Tab completes commands. The arrow keys recall command history.

If the port disappears, check the USB cable and board power, then reopen the terminal after the device reconnects. With USB cable power present, the firmware attaches the console at a measured board supply of 3.1 V or higher and detaches below 3.0 V. With the board independently powered, the buttons and outputs work with USB disconnected.

## J-Link RTT

The [RTT firmware](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#command-line-shell-over-j-link-rtt) puts the shell on J-Link instead of USB. Power the board separately, connect the J-Link to J3 and close other programs using the probe. With Python 3.9 or newer and SEGGER J-Link Commander installed, open PowerShell in the project root.

Run `py scripts\rtt.py` for an interactive prompt. Type `exit` or press Ctrl+C to release the probe. To run one command and disconnect, put it after the script name.

```powershell
py scripts\rtt.py version
py scripts\rtt.py show
py scripts\rtt.py shape square
py scripts\rtt.py freq 10kHz
py scripts\rtt.py mode freq
```

Use `py scripts\rtt.py --help` to list shortcuts without connecting. To choose a probe, put `--serial <J-Link serial number>` before the command.

The [launcher](https://github.com/baldengineer/Waveform-Workout/blob/main/scripts/rtt.py) accepts either case for `show` and the eight preset shortcuts from `mode` through `oled_addr`. It translates them into long commands for older firmware. Use lowercase for commands it sends directly to the board, such as `version`, `rainbow` and `drift`.

## Trainer commands

At the USB or RTT prompt, enter `help` to list commands. Use `version` to identify the firmware release, Git build and revision, console, board ID and Zephyr version. For individual versions, use `app version`, `app build-version` or `kernel version`.

Run `show` to see the saved settings. To restore the [quick-start waveform](#quick-start) and check the result, enter these commands one at a time.

```text
shape sine
amp 1Vpp
freq 1kHz
mode shape
show
```

### Saved settings

Enter a field name alone to read it, such as `amp`. Add a value to save it immediately, such as `amp 500mVpp`. Use lowercase command names. Short commands accept preset values in either case. The trainer verifies each new EEPROM record and restores it after reset.

| Command | Saved values | Default |
| --- | --- | --- |
| `mode` | `shape`, `amp`, `freq`, `dc`, `xy`, `trig` | `shape` |
| `shape` | `sine`, `square`, `triangle` | `sine` |
| `amp` | `200mVpp`, `500mVpp`, `1Vpp` | `1Vpp` |
| `freq` | `100Hz`, `1kHz`, `10kHz` | `1kHz` |
| `dc` | `250mV`, `500mV`, `1V` | `250mV` |
| `xy` | `0deg`, `90deg`, `180deg`, `drift0.1`, `drift0.3`, `drift0.5` | `0deg` |
| `trig` | `rare-pulse`, `pulse-width`, `missing` | `rare-pulse` |
| `oled_addr` | `0x3C`, `0x3D` (takes effect on the next boot) | `0x3D` |
| `led_timeout` | `1`–`255` seconds, or `off` / `0` for always on | `2` |
| `board_id` | `1`–`255` in decimal, or `0` for unassigned | `0` |

Only `mode` selects a different row. For example, `xy 90deg` saves the phase. Follow it with `mode xy` to see the circle on the scope. SHAPE, AMP and FREQ share one waveform, so changing any of those settings affects all three rows.

**Older scripts.** `trainer settings show` and `trainer settings set <field> <value>` still work. Match the spelling and capitalization in the table for the long form, as in `trainer settings set freq 10kHz`.

### Temporary frequency and XY drift

**`freq 1kHz` saves a preset. `freq 1000` lasts until reset or until you clear it.** Enter numbers without units for temporary changes. The two controls below work independently, leave the active row alone and never write to EEPROM.

To check whether your firmware supports temporary tuning, enter `drift` by itself. The board should report the current beat frequency. For RTT, use the latest launcher and try `py scripts\rtt.py drift`.

| Exercise | Set a temporary rate | Read the current rate | Restore the preset |
| --- | --- | --- | --- |
| SHAPE, AMP or FREQ | `freq 1234` sets both outputs. Use whole hertz from 1 to 10,000. | `freq` | `freq preset` returns to the saved frequency. |
| XY with drift selected | `drift 0.25` sets the beat frequency (B minus A). Use 0.05 to 20 Hz with up to three decimal places. | `drift` | `drift preset` restores the selected blue preset. |

`show` lists the saved settings first, then any temporary `freq_hz` and `drift` values. The timer rounds to available rates. For example, the reply to `freq 1234` is `freq_hz 1234 (nominal 1234.060 Hz, temporary)`.

On the FREQ row, the center VALUE LED turns blue for a temporary frequency. Changing shape or amplitude keeps that frequency. Selecting a named frequency preset clears it. Pressing VALUE while the FREQ indicator is lit clears it and advances from the saved preset.

**Try a slower XY pattern.** Enter the first two commands to save the exercise. The third changes the speed for this session.

```text
xy drift0.5
mode xy
drift 0.25
```

During this override, A runs at 1,000 Hz. B runs at about 1,000.250 Hz, so it gains one full cycle every four seconds. Enter `drift preset` to return to the original speed. RESET clears both temporary rates.

### Board ID and LEDs

- **Identify a board.** Use `board_id 1` to assign an ID, `board_id` to read it and `board_id 0` to clear it. The ID appears in `version`. The USB serial number stays the same.
- **Set the indicator time.** `led_timeout 10` keeps the MODE and VALUE LEDs lit for ten seconds after each press. `led_timeout off` or `led_timeout 0` keeps them on immediately and at every boot, so the first tap edits the selection. `led_timeout 2` restores the default. The optional OLED still times out after two seconds.
- **Test all nine LEDs.** Use `rainbow` to read the state, `rainbow on` to start the animation, `rainbow off` to stop it or `rainbow toggle` to switch states. Holding MODE for three seconds also toggles it. The animation leaves playback and saved settings unchanged and stops on reset.

## Optional OLED

Connect an I²C SSD1306 to **J6** before power-up. The default build expects a **128×64** display at 7-bit address **0x3D**. The display shows the active row and value when the panel wakes. The trainer also runs with J6 empty.

For a blank display, run `i2c_scan` in the trainer shell to find the address on J6. If it reports `0x3C`, enter `oled_addr 0x3C` and read it back with `oled_addr`. Press RESET, then press either panel button. Use the [128×32 build overlay](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#optional-ssd1306-oled) for that display size.

## How the firmware works

- **Startup and settings.** The Zephyr application on the STM32L072 loads the newest valid EEPROM record and starts the selected output. The buttons and shell feed the same settings handler. Two checksummed records let the firmware recover the previous saved settings if a write is interrupted. [Application and settings code](https://github.com/baldengineer/Waveform-Workout/tree/main/firmware/app/src)
- **Analog playback.** The sample count and clock rate depend on the waveform. TIM6 clocks both DACs for matching waveforms and fixed-phase XY. In XY drift, TIM7 clocks B independently so its phase advances relative to A. DC mode loads a fixed DAC value on each output. [DAC update rates](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#dac-update-rates)
- **Trigger playback.** The board switches to its digital output path. Synchronized timers TIM21 and TIM2 drive A and B, and DMA updates the pulse widths for each 100 µs slot. [Exercise definitions](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/app/src/lesson.c)
- **Panel and idle.** The CPU sleeps between application events while the timers and DMA keep playing. Separate timers control the LEDs and optional OLED power. D12 flashes briefly every five seconds during normal operation and stays lit after a setup or update error. [Firmware structure and tests](https://github.com/baldengineer/Waveform-Workout/blob/main/firmware/README.md#firmware-structure-and-host-check)
