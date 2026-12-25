# RoomPrint: Building a Spatial Audio Filter with various STM32 Boards

RoomPrint is a real-time room correction filter for my house's basement sound system. It sits between the preamp and the speaker processor, and cuts the bass frequencies that the room exaggerates.

- **STM32 Nucleo-F767:** reads stereo audio from a PCM1808 ADC, runs a cascade of biquad filters in double precision, and plays it through a PCM5102A DAC.
- **STM32F769I-Disco:** works as a standalone measurement mic, recording with its four onboard microphones and sending the audio to a PC as a `.wav` file.

![System overview](figures/system_overview.png)

## Report

[`report/RoomPrint_MPS_Final_Report.pdf`](report/RoomPrint_MPS_Final_Report.pdf) was written for ECSE-4790 Microprocessor Systems (MPS) at Rensselaer Polytechnic Institute, Fall 2026. It covers the firmware and hardware in detail, and leaves out the filter coefficient calculation because that is outside the scope of MPS.

## Results

- The weighted bass error to the target curve fell from 6.2 dB to 1.3 dB, and the mid error from 1.6 dB to 0.8 dB (four-stage filter, average of ten positions).
- It ran for four hours in the basement with no clipping, dropouts or tearing heard.
- In a blind listening test with 28 people, 22 of the 24 who had a preference chose RoomPrint.
- Buffering adds about 10.7 ms of latency.

![Room response before and after](figures/measured_before_after.png)

## Nucleo firmware

![Nucleo signal path](figures/nucleo_signal_path.png)

- **Audio I/O:** SAI1 in I2S format at 47,991 Hz, clocked from PLLSAI. Block A is the master transmitter and block B is its synchronous receiver.
- **Buffering:** circular DMA with half and full callbacks, with D-cache invalidate and clean around each block.
- **Filter:** direct form I biquads, with separate histories for left and right.
- **Protection:** the DAC stays muted at startup, a 250 ms watchdog resets the board if audio stalls, and a DPDT switch bypasses the filter completely.

| Stage | Type | f0 (Hz) | Gain (dB) | Q |
|---|---|---|---|---|
| 1 | Peak | 91.8 | −4.33 | 5.00 |
| 2 | Peak | 127.3 | −10.03 | 3.70 |
| 3 | Peak | 187.9 | −4.16 | 2.07 |
| 4 | Peak | 416.4 | −3.22 | 1.32 |
| 5 | Low shelf | 100.0 | +6.00 | 0.707 |

Stages 1 to 4 correct the room. Stage 5 is a bass boost for parties, and the input is scaled by 0.5032 to leave headroom for it.

## Disco capture

![Disco signal path](figures/disco_signal_path.png)

The firmware records 30 s at 47,991 Hz, averages the four mics into external SDRAM, and sends the samples over the ST-LINK UART at 921,600 baud. With the firmware running and no other program using the serial port:

    pip install pyserial
    python firmware/disco/capture_wav.py COM5 out.wav

The filter effect the Disco measured matches the designed five-stage filter to 1.2 dB RMS from 50 to 400 Hz:

![Filter effect measured by the Disco](figures/disco_filter_effect.png)

The Disco and Scarlett recordings of the same position do not match in the bass (about 15 dB RMS apart from 45 to 500 Hz). They were made in separate sessions with the room and equipment arranged differently. The plots are `figures/disco_vs_scarlett_unfiltered.png` and `figures/disco_vs_scarlett_filtered.png`.

## Filter design

1. Play a 20 Hz to 20 kHz sine sweep and record it at ten positions.
2. Deconvolve each recording into an impulse response, window it and smooth it.
3. Average the positions, weighted by how much each one matters.
4. Fit cut-only peaking biquads to the gap between the average and a target curve by least squares.

![Measurement positions and weights](figures/measurement_positions.png)

To rerun it with Python 3.10 to 3.13:

    pip install -r requirements.txt
    python3 scripts/design_filter.py

This rewrites `data/filter/`. Small differences in the last digits are normal on other machines.

## Repository layout

| Folder | Contents |
|---|---|
| `firmware/nucleo/` | Final five-stage filter firmware, as described in the report |
| `firmware/nucleo_4stage/` | Room correction only, without the bass boost |
| `firmware/disco/` | Microphone capture firmware and the PC script |
| `scripts/` | Filter design (`design_filter.py`) and its signal processing functions (`roomlib.py`) |
| `matlab/` | Sweep generation, clipping check and a check of the exported filter |
| `data/raw/` | The sweep, the before-filter recordings and position weights. After-filter recordings are in `post/` |
| `data/filter/` | Filter design output |
| `hardware/` | Wiring diagram and Fritzing source. The Nucleo part drawn is labeled STM32H755, but the project used the F767 |
| `figures/` | Measurement, design and results figures |

Building the firmware also needs the STM32 HAL and the MPS course template's `uart.h`, plus the Disco BSP SDRAM driver for the Disco. These are not included.

## Credits

The room measurements and filter design were a team project with Skyler Bell and Blake Hopper for ECSE 4530 Digital Signal Processing. Skyler wrote the Python filter design code and the MATLAB check scripts, and Blake wrote the sweep generator. The [full team project](https://github.com/hmcmanus05/RoomPrint) has its complete history.
