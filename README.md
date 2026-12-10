# ricoh-apu-2a03

The audio unit of the Ricoh 2A03, the NES CPU, as a Rust crate you can use on
its own.

| Crate | Registry |
|---|---|
| [`emu198x-ricoh-apu-2a03`](https://github.com/emu198x/ricoh-apu-2a03/tree/main/crates/emu198x-ricoh-apu-2a03) | [crates.io](https://crates.io/crates/emu198x-ricoh-apu-2a03) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The NES machine uses it, and so does
[Play198x](https://play198x.github.io/) for NSF playback.

## What it models

The audio half of the NES's CPU die. The crate covers the APU only; the 6502
core is a separate crate.

- **Channels:** two pulse channels with sweep and envelope, a triangle channel
  with a linear counter, a noise channel, and a DMC channel that fetches
  delta-encoded samples over DMA, stealing CPU cycles one byte at a time.
- **Frame counter:** four-step and five-step modes, the delayed `$4017`
  write, and the frame interrupt.
- **Registers:** `$4000`-`$4017`, including the `$4015` status read.
- **Output:** the channels mixed through the non-linear mixer formula from the
  NESdev wiki, then downsampled to 48 kHz. Host-side per-channel mute and gain
  controls sit outside the emulated registers.

The crate knows nothing about the rest of the machine. The caller ticks it
once per CPU cycle (about 1.789 MHz on NTSC) and supplies DMC sample bytes.

`ApuRegion` selects NTSC or PAL timing tables. The crate models nothing finer
than that, and I have not checked whether any 2A03 revision behaves
differently.

## Using it

```rust
use emu198x_ricoh_apu_2a03::Apu;

let mut apu = Apu::new();
apu.write(0x4015, 0x0F); // enable the four tone channels
apu.write(0x4000, 0xBF); // pulse 1: duty 2, constant volume 15
apu.write(0x4002, 0xFD); // timer low
apu.write(0x4003, 0x08); // timer high and length

for _ in 0..29_830 {
    apu.tick();
}
let samples = apu.take_buffer();
assert!(!samples.is_empty());
```

The [API documentation](https://docs.rs/emu198x-ricoh-apu-2a03) is on docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/ricoh-apu-2a03/blob/main/crates/emu198x-ricoh-apu-2a03/src/lib.rs). The table lists the sources that the source
comments name. "Mesen2" means behaviour compared with that emulator, which is
an implementation, not a measurement of hardware. I could not find the blargg
test ROMs run in this repository; the comments cite them as the origin of
the behaviour.

| Area | Checked against |
|---|---|
| Frame counter step boundaries | NESdev wiki values, per the source comment |
| `$4017` write delay, reset behaviour, IRQ flag timing | blargg's `4017_written`, `apu_reset` and `6-irq_flag_timing` tests, as the comments describe them |
| Length counter halt and reload timing | blargg's `len_halt_timing` and `len_reload_timing`; two unit tests replay sub-tests 4 and 5 |
| Triangle holding its step when gated | NESdev wiki `APU_Triangle`, per the test comment |
| DMC transfer start | Mesen2's `StartDmcTransfer`, per the source comment |
| Sweep silencing, pulse output when negate is disabled | Mesen2's `SquareChannel`, per the source comment |
| Downsampler rate, and a 440 Hz pulse at 48 kHz | Tests of the crate's own output; no external source named |

No test here compares the crate with a recording from a real NES.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aricoh-apu-2a03),
where this chip's issues carry the `chip:ricoh-apu-2a03` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **PAL in a whole machine.** The crate has PAL tables and a PAL frame-counter
  test. The open issue
  [emu198x#80](https://github.com/emu198x/emu198x/issues/80) says the NES
  machine hardwires NTSC, so PAL timing is not used end to end. I have not
  checked whether that is still so.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the console model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a wiki page, a recording, or a test from a suite such as blargg's.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/ricoh-apu-2a03/blob/main/crates/emu198x-ricoh-apu-2a03/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
