# SENT (SAE J2716) decoder for Saleae Logic 2

Decodes **SAE J2716 SENT** sensor signals in Saleae Logic 2. For every
message you get the status nibble, the data nibbles and the CRC, and a CRC
check. It handles pause pulses, and an optional view shows each sync,
nibble and pause pulse separately.

- Any tick from 0.5 to 100 µs. The real tick is measured again from every
  sync pulse, so sensor clock drift doesn't matter.
- 1 to 8 data nibbles.
- CRC over status and data nibbles, or over data nibbles only.
- CRC type 0x03 (SAE J2716 APR2016), 0x05 (a variant some sensors use), or
  the J2716 legacy CRC (FEB2008).
- Pause pulses of any length (12–768 ticks).
- One row per message in the data table, ready for CSV export.

> **Need more? Get the free C++ SENT analyzer.** It reads the SENT channel
> directly, so you don't need Async Serial. It finds the tick and the number
> of data nibbles by itself, decodes about three times faster, and can make
> simulated SENT data for Logic's demo device. Download it for Windows and
> Linux from
> [SENTToUSB → Saleae Logic 2 SENT decoders](https://github.com/ucandevices/SENTToUSB#saleae-logic-2-sent-decoders).

![SENT messages decoded in Logic 2](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/messages.png)

> **Want to read and send SENT without a logic analyzer?**
> The [**uCanDevices SENT USB converter**](https://ucandevices.github.io/sentusb.html)
> is an open source SENT ↔ USB dongle. It shows up as a virtual COM port on
> Windows, Linux and macOS, decodes sensors live (1–8 nibbles, any tick,
> both CRC modes, short and enhanced serial messages), and transmits SENT
> frames so you can bench-test an ECU without a sensor. This decoder was
> tested on signals from it.
> [Buy on Tindie](https://www.tindie.com/products/lll7/sent-j2716-usb-converter/) ·
> [Buy in the EU (Lectronz)](https://lectronz.com/stores/ucandevices) ·
> [Firmware and docs](https://github.com/ucandevices/SENTToUSB)

## Quick start

1. **Capture** the SENT line at **10 MS/s or more**. 24 MS/s on a Logic 8
   is plenty. At low sample rates the sample step becomes a large part of
   a tick and nibbles round to the wrong value.
2. **Add Async Serial** on the SENT channel with **Bit Rate 1000000** and
   the other settings at their defaults. Its bytes have no meaning here:
   this decoder only uses the time of each Async Serial frame, which is the
   falling edge of a SENT pulse.
3. **Add SENT J2716** with **Input Analyzer = Async Serial**. Set **Tick
   period** and **Data nibbles** to your sensor's values (3 µs and 6 nibbles
   for most sensors) and choose the CRC settings.

![SENT J2716 settings](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/settings.png)

| Setting | Meaning |
|---|---|
| CRC covers | **Status and data nibbles** (default) or **Data nibbles only**. If every message shows `CRC ERR`, try the other one. |
| Data nibbles | Data nibbles per message, 1–8. Status and CRC nibbles are not counted. |
| CRC type | **0x03 (J2716 APR2016)**: the CRC SAE J2716 recommends. **0x05 (field variant)**: seed 5, used by some sensors. **J2716 legacy (FEB2008)**: the CRC of older J2716 revisions. |
| Tick period [us] | The sensor's nominal tick. A sync pulse up to ±35 % away from it is accepted, and the measured tick is used for that message. |
| Show | **Messages**: one row per message (fast). **Messages and nibbles**: sync, status, each data nibble, CRC and pause as separate rows, about ten times as many rows. |

## Nibble view

With **Show = Messages and nibbles**, every pulse of the message is labeled:

![Sync, status, data, CRC and pause pulses](https://raw.githubusercontent.com/ucandevices/saleae-sent-analyzer/main/images/nibbles.png)

## Data table and export

| Row type | When | Columns |
|---|---|---|
| `sent` | Message with a correct CRC | `status`, `data` (hex, first nibble first), `crc`, `tick_us` |
| `crc_error` | Message with a wrong CRC | Same, plus `crc_calc` (the CRC the data should have had) |
| `error` | A pulse that fits no SENT interval, or a message cut short | `reason` |
| `sync`, `nibble`, `bad_crc`, `pause` | Nibble view only | The whole message is on the `sync` row; `nibble` rows have `field` and `value`, and `pause` rows have the pause length in `ticks`. When a message is cut short, its last pulse gets an `error` column. |

## Troubleshooting

| What you see | Cause and fix |
|---|---|
| Every row is `ERR` | The Async Serial bit rate is too low and it misses SENT edges. Use 1000000. A frame (10 bit times) has to fit into 12 ticks, so 1 Mbit/s works for ticks of 1 µs and up. |
| Every message is `CRC ERR` | Change **CRC covers**. If that doesn't help, try the other **CRC type**. |
| Wrong values, or `ERR` every few messages | Check **Tick period** and **Data nibbles**, and capture at 10 MS/s or more. |
| No rows at all | The Input Analyzer must be on the SENT channel, and the line must idle high with falling-edge pulses. |

You can use **Simple Parallel** instead of Async Serial as the input: set
Clock to the SENT channel and Clock State to falling edge, and set D0 to
any other channel.

## Limits

- A message is shown once its CRC nibble has arrived. A message cut off
  at the end of a capture is not shown.
- The status nibble is shown as it is. Slow-channel (short and enhanced
  serial) messages that are spread over the status bits of many messages
  are not put together. The
  [SENT USB converter](https://ucandevices.github.io/sentusb.html) decodes
  them.

## Development

`SENT.py` is the whole decoder. The tests run it without Logic 2 against
generated SENT signals: every nibble count and CRC type, pause pulses,
jitter, tick drift, extra Async Serial frames and noise. They also check
that frames never overlap, because overlapping frames can stall Logic 2.

```
python -m pytest tests          # tests
python tests/test_sent_hla.py   # tests and a speed benchmark
```

Logic 2 runs extensions with Python 3.14. The decoder uses only the
standard library.

## License

MIT. See [LICENSE](LICENSE).
