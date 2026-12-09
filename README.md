# SENT (SAE J2716) decoders for Saleae Logic 2

Two free decoders for **SAE J2716 SENT** sensor signals in Saleae Logic 2.
For every message they show the status nibble, the data nibbles and the CRC,
with a CRC check, on the waveform and in the data table.

![SENT messages decoded in Logic 2](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/messages.png)

| | Python extension (Logic 2 Marketplace) | C++ analyzer (more features) |
|---|---|---|
| Install | Logic 2 → Extensions → search **SENT** → Install | Download from the [latest release](https://github.com/ucandevices/saleae-sent-analyzer/releases/latest), see [below](#c-analyzer) |
| Input | Async Serial (1 Mbit/s) on the SENT channel | The SENT channel directly |
| Tick period | Fixed setting, ±35 % | **Auto** (measured from the sync pulses) or fixed |
| Data nibbles | Fixed 1–8 | **Auto** (counted in every message) or fixed 1–8 |
| Decode time, 10 s capture with 7,000 messages | 3.5 s | 1.1 s |
| Simulated data on Logic's demo device | No | Yes |
| Platforms | Windows, Linux, macOS | Windows x64, Linux x64; macOS: build from source |

Both decoders support:
- 1–8 data nibbles and pause pulses of any length (12–768 ticks);
- CRC over status and data nibbles, or over data nibbles only;
- CRC type 0x03 (SAE J2716 APR2016), 0x05 (a variant some sensors use), or the J2716 legacy CRC (FEB2008);
- a nibble view that labels every pulse.

> **SENT hardware:** these decoders were tested on signals from
> [**SENTToUSB**](https://github.com/ucandevices/SENTToUSB), an open source
> SENT ↔ USB converter. It shows up as a virtual COM port on Windows, Linux
> and macOS. It decodes sensors live (1–8 nibbles, any tick, both CRC modes,
> short and enhanced serial messages) and transmits SENT frames, so you can
> bench-test an ECU without a sensor.
> [Buy on Tindie](https://www.tindie.com/products/lll7/sent-j2716-usb-converter/) ·
> [Buy in the EU (Lectronz)](https://lectronz.com/stores/ucandevices)

## Python extension

The extension is **SENT Protocol (SAE J2716)** on the Logic 2 Marketplace.
Its files are `extension.json` and `SENT.py` in the root of this repository.

1. **Capture** the SENT line at **10 MS/s or more**. 24 MS/s on a Logic 8
   is plenty. At low sample rates the sample step becomes a large part of
   a tick, and nibbles round to the wrong value.
2. **Add Async Serial** on the SENT channel with **Bit Rate 1000000** and
   the other settings at their defaults. This decoder only uses the time of
   each Async Serial frame, which is the falling edge of a SENT pulse.
3. **Add SENT J2716** with **Input Analyzer = Async Serial**. Set **Tick
   period** and **Data nibbles** to your sensor's values (3 µs and 6 nibbles
   for most sensors), and set the CRC options.

![SENT J2716 settings](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/settings.png)

| Setting | Meaning |
|---|---|
| CRC covers | **Status and data nibbles** (default) or **Data nibbles only**. If every message shows `CRC ERR`, try the other one. |
| Data nibbles | Data nibbles per message, 1–8. Status and CRC nibbles are not counted. |
| CRC type | **0x03 (J2716 APR2016)**: the CRC SAE J2716 recommends. **0x05 (field variant)**: seed 5, used by some sensors. **J2716 legacy (FEB2008)**: the CRC of older J2716 revisions. |
| Tick period [us] | The sensor's nominal tick, 0.5–100 µs. A sync pulse up to ±35 % away from it is accepted, and the measured tick is used for that message. |
| Show | **Messages**: one row per message (fast). **Messages and nibbles**: sync, status, each data nibble, CRC and pause as separate rows, about ten times as many rows. |

With **Show = Messages and nibbles**, every pulse of the message is labeled:

![Sync, status, data, CRC and pause pulses](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/nibbles.png)

### Data table and export

| Row type | When | Columns |
|---|---|---|
| `sent` | Message with a correct CRC | `status`, `data` (hex, first nibble first), `crc`, `tick_us` |
| `crc_error` | Message with a wrong CRC | Same, plus `crc_calc` (the CRC the data should have had) |
| `error` | A pulse that fits no SENT interval, or a message cut short | `reason` |
| `sync`, `nibble`, `bad_crc`, `pause` | Nibble view only | The whole message is on the `sync` row; `nibble` rows have `field` and `value`, and `pause` rows have the pause length in `ticks`. When a message is cut short, its last pulse gets an `error` column. |

### Troubleshooting

| What you see | Cause and fix |
|---|---|
| Every row is `ERR` | The Async Serial bit rate is too low and it misses SENT edges. Use 1000000. A frame (10 bit times) has to fit into 12 ticks, so 1 Mbit/s works for ticks of 1 µs and up. |
| Every message is `CRC ERR` | Change **CRC covers**. If that doesn't help, try the other **CRC type**. |
| Wrong values, or `ERR` every few messages | Check **Tick period** and **Data nibbles**, and capture at 10 MS/s or more. |
| No rows at all | The Input Analyzer must be on the SENT channel, and the line must idle high with falling-edge pulses. |

You can use **Simple Parallel** instead of Async Serial as the input: set
Clock to the SENT channel and Clock State to falling edge, and set D0 to
any other channel.

### Limits

- A message is shown once its CRC nibble has arrived. A message cut off
  at the end of a capture is not shown.
- The status nibble is shown as it is. Slow-channel (short and enhanced
  serial) messages that are spread over the status bits of many messages
  are not put together. [SENTToUSB](https://github.com/ucandevices/SENTToUSB)
  decodes them.

## C++ analyzer

The C++ low level analyzer reads the SENT channel directly, with no Async
Serial. It finds the tick and the number of data nibbles by itself, and
decodes about three times faster than the Python extension.

1. From the [latest release](https://github.com/ucandevices/saleae-sent-analyzer/releases/latest),
   download `SentAnalyzer.dll` (Windows) or `libSentAnalyzer.so` (Linux)
   into a folder of its own.
2. In Logic 2, open Preferences, set **Custom Low Level Analyzers** to that
   folder, and restart Logic 2.
3. Under Analyzers, click **+**, choose **SENT (SAE J2716)** and select the
   SENT channel. Leave Tick period and Data nibbles on Auto and set CRC
   covers. Capture at 10 MS/s or more.

Settings, frames, build steps for Windows, Linux and macOS, and tests are in
[SENTAnalyzer/README.md](https://github.com/ucandevices/saleae-sent-analyzer/blob/main/SENTAnalyzer/README.md).

## Development

Both decoders are tested without Logic 2 against generated SENT signals:
every nibble count and CRC type, pause pulses, jitter, tick drift and noise,
plus a real MLX90377 capture (`tests/digital.csv`). The tests also check
that frames never overlap, because overlapping frames can stall Logic 2.

```
python -m pytest tests/test_sent_hla.py       # Python extension
python3 SENTAnalyzer/test/test_sent_lla.py    # C++ decoder core (builds a test program with g++)
```

Logic 2 runs extensions with Python 3.14. `SENT.py` uses only the standard
library. For a Marketplace update, raise `version` in `extension.json` and
make a new GitHub release.

## License

MIT. See [LICENSE](LICENSE).
