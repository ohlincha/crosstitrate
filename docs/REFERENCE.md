# CrossTitrate: reference

The [manual](MANUAL.md) explains how to work with it. This page holds the settings of a running titration, the data files, troubleshooting and notes for developers.

## Running a titration

1. **Burettes tab:** define each burette: the instrument that drives it, the dispensing
   rate, and the concentrations of components H, B, C and D in mM (negative H
   for a base). Tick the burette(s) to use.
2. **Sample tab:** start volume V₀, temperature, start concentrations, comment.
3. **Titration tab** (the front tab): point acceptance, equilibration time, volume step,
   "Adjust step by ΔEMF" and the stop conditions (volume, EMF limits). The **Method tab**
   has the same settings, plus the drift-control parameters and the step limits.
   - *constant*: wait the equilibration time, then read.
   - *drift*: read every interval until |EMF − EMF N readings earlier| is below the limit,
     or the maximum number of readings is reached.
   - Methods can be saved and loaded as JSON.
4. Choose the data file and press **▶ Start**. The plot shows accepted points in blue and
   intermediate drift readings in grey.
5. **During the titration:**
   - **Change the step size or stop conditions:** edit them, then press **Apply to running
     titration**. The change takes effect at the next addition and is logged in the data
     file.
   - **Pause / Resume** freezes the waiting time. An addition that has already started
     finishes first.
   - **Manual additions** (*Add … mL from …*) are done at once and recorded in the data file.
     The equilibration then restarts at the new volume.
   - **Change burette…** switches burettes, or updates concentrations, at the next addition.
     The data file records the change, and the segment volume restarts at 0.
   - **Notes** typed in the *Note* field are written into the data file at that moment.
6. Outside a titration, **Measure EMF** and manual additions appear in the table and plot.
   Use **Save table…** to keep them.

## Monitoring the EMF over time

**Monitor EMF** (Manual control) follows the EMF without adding anything. The display updates
about once a second. A reading, with temperature, is written to the data file every *save every*
seconds, until you press **Stop**. The plot shows EMF against time. Notes (e.g. "ice forming")
are written into the file and marked on the plot. The file is named `monitor_….csv` unless
you choose another name, and **Open data…** shows it again later.

The temperature column holds whatever the Titrino reports. Without a temperature sensor
this is probably the temperature entered manually on the instrument, not a measurement.

## Data files

**CSV** (primary). A header of `# key: value` lines holds the sample, method, burettes,
instruments and start/end times as JSON. It's followed by one row per reading:

```
timestamp,elapsed_s,segment,kind,burettes,v_total_ml,v_segment_ml,emf_mv,temperature_c,drift_mv,note
```

At the end of a titration the evaluation is added as a `# results: {…}` line (JSON), and
`<name>_results.csv` is written next to the data file with one row per equivalence point:

```
data_file,sample,ep,v_eq_ml,e_eq_mv,dedv_max_mv_per_ml,v_inflection_ml,dv_ml,titrant,c_titrant_mol_l,v0_ml,c_step_mol_l,c_cum_mol_l,stoichiometry
```

`c_step_mol_l` uses the volume since the previous equivalence point, `c_cum_mol_l` the whole
volume. With the Bjerrum tab filled in, `<name>_bjerrum.csv` holds `v_total_ml, emf_mv, ph, zbar`.
See the manual, *Evaluating and reporting results*.

`kind` is `eq` (accepted point), `drift` (intermediate reading), `manual`, `monitor` (EMF
monitor reading) or `event` (burette change, manual addition, settings change or note; details
in `note`). `v_total_ml` is cumulative over the whole titration; `v_segment_ml` restarts at
each burette change.

## Troubleshooting

Start with **Diagnostics…** on the Titration tab. Common causes:

- **No answer:** RS control is OFF; wrong port; straight instead of null-modem cable;
  Titrino busy or showing a question.
- **E42 on the Titrino display:** a handshake problem. Set handshake to `none` on the
  Titrino, or keep *Raise RTS/DTR* ticked and use a fully wired cable.
- **Garbled data / E36–E37:** baud, parity or data bits differ. The diagnostics scan finds
  the right settings.
- **Linux "permission denied":** installed from the .deb, unplug and replug the adapter (or reboot). Over SSH, or
  without the .deb: `sudo usermod -aG dialout $USER`, then log in again.
- **Windows, Prolific adapter "code 10":** use an FTDI-based adapter.

The *Communication log* tab shows every command and reply.

## Development

```sh
python -m venv .venv && .venv/bin/pip install pyserial
.venv/bin/python -m crosstitrate                  # GUI
.venv/bin/python -m unittest discover tests  # tests (use the simulator)
python -m crosstitrate.simserve                   # simulated Titrino on a virtual serial port
```

The user manual is `docs/MANUAL.md`. After editing it, run `tools/manual_pdf.sh` (needs pandoc
and Chrome/Chromium) to regenerate `docs/MANUAL.html` (shipped with the installers for
*Help → Manual*) and `docs/CrossTitrate-Manual.pdf`, and commit both.

Code layout: `protocol.py` (Titrino command language), `transport.py` (serial/simulator
I/O and the traffic log), `instrument.py` (driver), `titration.py` (titration logic and
worker thread), `evaluate.py` (equivalence points, concentrations, Bjerrum function; no GUI),
`diagnostics.py`, `datafile.py`, `simulator.py` (instrument and charge-balance chemistry, demo
samples), `gui/`.

Pushing a tag `vX.Y.Z` builds the Windows, macOS and Linux installers on GitHub Actions
and publishes a release.
