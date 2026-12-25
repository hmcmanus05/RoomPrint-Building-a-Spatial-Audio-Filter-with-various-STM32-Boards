# Filter design output

Regenerate from the project folder with `python3 scripts/design_filter.py`. Settings are in the CONFIG block at the top of that script.

| File | What it is |
|---|---|
| `sections.csv` | The filter as designed: center frequency (Hz), gain (dB) and Q for each of the four cuts |
| `sos_48k.csv` | The same filter as second-order sections at 48 kHz, `[b0 b1 b2 a0 a1 a2]` |
| `filter_coeffs.h` | C header in CMSIS float32 order. The firmware uses its own double-precision copy of these coefficients |
| `test_input_48k.wav` | Test signal: 2 s log sweep, 0.5 s silence, 1 s low-frequency noise |
| `expected_output_48k.wav` | What the filter should output for that input |
| `design_summary.json` | Design settings, room values, error per section count and stability checks |
