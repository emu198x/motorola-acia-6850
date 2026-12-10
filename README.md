# motorola-acia-6850

The Motorola MC6850 asynchronous communications interface adapter, as a Rust
crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-acia-6850`](https://github.com/emu198x/motorola-acia-6850/tree/main/crates/emu198x-motorola-acia-6850) | [crates.io](https://crates.io/crates/emu198x-motorola-acia-6850) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari ST uses it twice, for the keyboard link
and the MIDI link.

## What it models

The 6850 is a serial port with a control and status register pair and a
transmit and receive data register pair. The crate models:

- **Registers:** control (write) and status (read) at RS=0, transmit data
  (write) and receive data (read) at RS=1.
- **Clock and word format:** the clock divider (divide by 1, 16 or 64) and the
  seven or eight data bit formats with optional parity and one or two stop
  bits.
- **Transmit and receive framing:** a frame takes the time its bits take at
  the chosen divider.
- **Overrun:** a second received byte left unread sets OVRN.
- **Interrupt request:** asserted while the receive interrupt is enabled and
  the receive register is full or has overrun, or while the transmit
  interrupt is enabled and the transmit register is empty.
- **Control lines:** the DCD and CTS inputs and the RTS output.

The chip owns no bus and makes no callbacks. The host clocks it: one `tick()`
is one edge of the transmit and receive clock input. Bytes from the far end
of the line arrive through `receive()`, and bytes the chip sends come out of
`take_transmitted()`, each once its frame has been clocked through.

The source describes one MC6850 and does not distinguish silicon revisions. I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_motorola_acia_6850::Acia6850;

let mut acia = Acia6850::new();
acia.write(false, 0x95); // control: divide by 16, 8N1, receive interrupt on
acia.receive(0xF0);
for _ in 0..160 {
    acia.tick(); // ten bits at divide by 16
}
assert_eq!(acia.read(true), 0xF0);
```

The [API documentation](https://docs.rs/emu198x-motorola-acia-6850) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/motorola-acia-6850/blob/main/crates/emu198x-motorola-acia-6850/src/lib.rs).
They cover power-on master reset, receive timing, overrun, transmit timing
with the transmit interrupt, seven-bit formats with parity, the divide-by-64
keyboard rate, master reset and serde round trips.

| Area | Checked against |
|---|---|
| Whole crate | The crate's source says its facts come from the MC6850 data sheet and were cross-checked against Hatari's `acia.c`. Individual tests name no source. |

Hatari is an emulator, not a measurement of hardware. No test here compares
the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-acia-6850),
where this chip's issues carry the `chip:motorola-acia-6850` label. This list
was last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Parity and framing errors.** They never occur. Bytes arrive as whole
  values from the host, not as a sampled bit stream.
- **Break transmission.** The control value is accepted and nothing is sent.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine, include the program or register
sequence, and say what real hardware does and how you know: a data sheet
page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-acia-6850/blob/main/crates/emu198x-motorola-acia-6850/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
