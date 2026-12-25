# CrossTitrate

Open software for titrations with Metrohm Titrino instruments. It runs the titration, shows it live, and finds the equivalence points.

![CrossTitrate: phosphoric acid with NaOH, two equivalence points (simulated)](docs/screenshot-titration.png)

## Install

**[Download the latest release](https://github.com/ohlincha/crosstitrate/releases)** (newest at the top)

| System | File |
|---|---|
| Windows | `CrossTitrate.exe`: just run it. If Windows warns: *More info ▸ Run anyway* |
| macOS | `CrossTitrate-macOS-AppleSilicon.dmg` or `CrossTitrate-macOS-Intel.dmg`. The first time: right-click ▸ *Open* |
| Debian 13, Ubuntu 24.04 | the `.deb`, or `sudo apt install crosstitrate` from the [APT repository](https://ohlincha.github.io/apt). Then plug the adapter in again |

No instrument? The built-in simulator titrates acids and bases, up to 300 times faster than real time: `crosstitrate --demo`.

## Instruments

| Model | |
|---|---|
| 785 DMP | Tried with the real instrument: a full titration |
| 718 STAT, 702, 716, 719, 736, 794 | Same command language, not tried |
| 751 GPD, 798 MPT, 799 GPT | Not tried; also with burettes D0, D1, D2 |
| 720, 758, 784, 795 | As burettes only: they do not measure mV |

The newer instruments with USB only (Titrino plus 848 and 877, Titrando, OMNIS) are not supported.

## Connect

1. **Cable**: the Titrino's RS232 socket to the computer with a **null-modem** cable, or Metrohm's 6.2125.060. A straight cable does not
   work. For USB, adapters with an FTDI chip are the most reliable.
2. **On the Titrino**: `<configuration>`, then `>RS232 settings`:

   | Setting | Value |
   |---|---|
   | baud rate, data bit, stop bit, parity | 9600, 8, 1, none |
   | handshake | none |
   | **RS control** | **ON** |

   Under `>peripheral units`, set *send to* to `IBM`.
3. **In CrossTitrate**: **Connect…**, choose the port, **Test connection**. If it fails, the program says what to check.

## Titrate

1. **Burettes**: what is in each one, and its concentration.
2. **Sample**: start volume and start concentrations.
3. **Titration**: when a point counts (after a fixed time, or when the EMF no longer drifts), the volume step, and when to stop.
4. **▶ Start**. You can pause, change the step or change the burette while it runs.
5. **Results**: equivalence points and concentrations, marked in the plot and saved with the data. *Bjerrum* gives Z̄ against pH with
   estimates of pKa.

Every reading is saved at once, so a crash or a power cut loses nothing. **Monitor EMF** follows the EMF against time without titrating.

The [manual](docs/MANUAL.md) ([PDF](docs/CrossTitrate-Manual.pdf); in the program: *Help ▸ Manual*, F1) has it step by step. Data files,
troubleshooting, development: [docs/REFERENCE.md](docs/REFERENCE.md).

## Run from source

Python 3.8 or later with Tk, on any system:

```
pip install pyserial
python -m crosstitrate
```

[What is new](CHANGELOG.md) · MIT licence · C. André Ohlin, Umeå University

Not affiliated with or endorsed by Metrohm or any other manufacturer; product names are used only to state compatibility.
