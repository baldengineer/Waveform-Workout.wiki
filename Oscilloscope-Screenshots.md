[Back to the exercises](https://github.com/baldengineer/Waveform-Workout/wiki#oscilloscope-exercises) · [SHAPE](#shape) · [AMP](#amp) · [FREQ](#freq) · [DC](#dc) · [XY](#xy) · [TRIG](#trig)

We used a Tektronix MSO58B to capture both outputs of a Waveform Workout Rev 1 running [firmware build 33](https://github.com/baldengineer/Waveform-Workout/commit/9383f277f56c09818fce29e5e8da0baedefbb247). Select any image to see the full-size screen.

**Follow the output labels.** In these screenshots, **B is CH1** (yellow, top trace) and **A is CH2** (cyan, bottom trace). The [quick start](https://github.com/baldengineer/Waveform-Workout/wiki#quick-start) uses the opposite channel order. Either hookup works. Set the trigger source to whichever channel carries the indicated output.

## SHAPE

Select **square**, **1 Vpp** and **1 kHz**. Both outputs switch between about +0.25 V and +1.25 V. At 200 µs/div, each cycle spans five divisions.

[![Two matching square waves, each spanning about five vertical divisions and two cycles across the screen.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/shape-square.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/shape-square.png)

## AMP

Change only AMP to **500 mVpp**. Each square wave is now about half as tall, with the same +0.75 V center and 1 ms period. The scope still uses 200 mV/div.

[![Both square waves shrink to about two and a half vertical divisions while their edges stay in the same positions.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/amp-500mvpp.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/amp-500mvpp.png)

## FREQ

Change only FREQ to **10 kHz**. The period drops to 100 µs. Count two cycles per horizontal division, or about 20 across the same 2 ms window.

[![About 20 cycles of a 500 mVpp square wave on each channel at 200 microseconds per division.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/freq-10khz.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/freq-10khz.png)

## DC

Select **+500 mV** and use DC coupling. At 100 mV/div, both traces sit five divisions above their zero markers. The mean reading on CH1 is about 502 mV. Use Auto trigger so the scope keeps updating without an edge.

[![Two horizontal traces at about half a volt above ground, with a CH1 mean of 501.8 mV.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/dc-500mv.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/dc-500mv.png)

## XY

Set AMP to **1 Vpp** and XY to **90°**. The upper plot uses CH1 (B) for X and CH2 (A) for Y. In the time traces below it, B crosses its midpoint going up while A is at its minimum. B leads A by a quarter cycle.

[![A circular XY trace above two sine waves separated by a quarter cycle.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-90deg.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-90deg.png)

**Why do the channel scales differ?** The plot is wider than it is tall. On this display, 500 mV/div on X and 130 mV/div on Y give nearly the same distance per volt. If a 90° trace looks oval, center the waveforms and adjust the axes to match the shape of your display.

### XY drift

Keep AMP at **1 Vpp**. Select the first blue VALUE LED with `xy drift0.1` and `mode xy`. B runs slightly faster than A. Leave the controls alone and watch the pattern change.

**First frame.** The sine waves are nearly 180° apart. As one voltage rises, the other falls.

[![A falling diagonal in the XY plot, with the peaks of one sine wave aligned with the troughs of the other.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-drift-a.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-drift-a.png)

**Three seconds later.** The waves are about a quarter cycle apart and the line has opened into a circle. This preset takes about 12 seconds for a full turn.

[![The same XY plot three seconds later, now nearly circular, with the two time traces a quarter cycle apart.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-drift-b.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/xy-drift-b.png)

## TRIG

Return to time view. For all three captures the scope triggers on the **rising edge of B** (yellow CH1) at 1.7 V. The marker holds the event still while you examine **A** (cyan CH2). With the quick-start hookup, trigger on CH2 instead.

### Rare pulse

At **2 µs/div**, the short pulse on A spans one division. The two width measurements show a 9.94 µs marker on B and a 1.99 µs pulse on A. The trainer inserts the short pulse once every 100 ms.

[![A 10 microsecond yellow marker and a 2 microsecond cyan pulse start together. The scope measures both positive pulse widths.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-rare.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-rare.png)

### Pulse width

At **40 µs/div**, start at the yellow marker and read the three cyan pulses from left to right. Their widths are **10, 40 and 80 µs**. The next marker starts another group.

[![A short, medium and long cyan pulse between consecutive yellow markers, with the shortest pulse aligned to the first marker.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-width.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-width.png)

### Missing pulse

At **40 µs/div**, look directly below the yellow marker. A stays low where the next rising edge should be. The neighboring rising edges are 200 µs apart instead of the usual 100 µs.

[![The yellow marker points to a gap in the cyan pulse train with one rising edge missing.](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-missing.png)](https://raw.githubusercontent.com/wiki/baldengineer/Waveform-Workout/images/modes/trig-missing.png)

Try the [trigger exercises on output A](https://github.com/baldengineer/Waveform-Workout/wiki#trigger-exercises) to isolate each event without using the marker.
