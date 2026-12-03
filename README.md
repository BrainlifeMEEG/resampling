<h1 align="center">Resample MEG/EEG Data</h1>

<p align="center">
  Resample continuous or epoched MEG/EEG data to a new sampling frequency using MNE-Python.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://github.com/BrainlifeMEEG/resampling"><img src="https://img.shields.io/badge/Brainlife-not_yet_registered-lightgrey.svg" alt="brainlife.io: not yet registered"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Resample continuous or epoched MEG/EEG data to a new sampling frequency using MNE-Python.**

Resamples MEG/EEG data to the sampling frequency `param_sfreq` with [`mne.io.Raw.resample`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.resample) for continuous data or [`mne.Epochs.resample`](https://mne.tools/stable/generated/mne.Epochs.html#mne.Epochs.resample) for epoched data (selected with `param_epoched_data`). It can keep a single channel type before resampling (`param_pick_type`) and, for continuous data, resample a BIDS `events.tsv` jointly with the data so that the event samples stay aligned with the new sampling rate; the resampled events are written as a BIDS-compliant `events.tsv`. If a BIDS `channels.tsv` is provided, the channels it marks bad replace the recording's bad channels. Use it to reduce the sampling rate of a recording before further processing. The app writes the resampled data and a `product.json` with processing messages; it does not produce figures or an HTML report.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meeg/mne/epochs` · `neuro/meg/fif` (optional companion files) |
| **Outputs** | `neuro/meeg/mne/raw` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 2 h walltime |
| **Run it** | Not yet registered on brainlife.io; [source on GitHub](https://github.com/BrainlifeMEEG/resampling) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meeg/mne/raw` (continuous) or `neuro/meeg/mne/epochs` (when `param_epoched_data` is true) | yes | MEG/EEG `.fif` file to resample. |
| `calibration` | `neuro/meg/fif` | no | Fine calibration file (`.dat`); not used for resampling, copied to `out_dir/calibration_meg.dat`. |
| `crosstalk` | `neuro/meg/fif` | no | Crosstalk compensation file (`.fif`); not used for resampling, copied to `out_dir/crosstalk_meg.fif`. |
| `headshape` | `neuro/meg/fif` | no | Head position file (`.pos`); not used for resampling, copied to `out_dir/headshape.pos`. |
| `destination` | `neuro/meg/fif` | no | Destination file (`.fif`); not used for resampling, copied to `out_dir/destination.fif`. |
| `events` | `neuro/meg/fif` | no | BIDS events file (`.tsv`) with `sample` and `value` columns, resampled jointly with continuous data when `param_save_jointly_resampled_events` is true. |
| `channels` | `neuro/meg/fif` | no | BIDS channels file (`.tsv`) with a `status` column; the channels marked `bad` replace the bad channels of the recording. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | Resampled data (`raw.fif`; epoched input is also saved under this name), the jointly resampled events (`events.tsv`, only when requested), and copies of the optional input files that were provided. |

<details>
<summary><b>Parameters</b> (10)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `param_epoched_data` | boolean | `required` | If `false`, the input is continuous data; otherwise it is read as epochs. |
| `param_sfreq` | number | `required` | New sampling frequency (Hz). |
| `param_npad` | number or `auto` | `required` | Amount to pad the start and end of the data: `auto` or a number of samples. |
| `param_window` | string | `required` | Frequency-domain window used for resampling (e.g. `boxcar`). |
| `param_stim_picks` | list | `required`; blank = `None` | Indices of the stim channels (continuous data only). Blank lets MNE choose the stim channels automatically. |
| `param_n_jobs` | number or `cuda` | `required` | Number of parallel jobs; `cuda` if cupy is installed. |
| `param_raw_pad` | string | `required` (continuous data) | Type of padding for continuous data (e.g. `reflect_limited`). |
| `param_epoch_pad` | string | `required` (epoched data) | Type of padding for epoched data (e.g. `edge`). |
| `param_save_jointly_resampled_events` | boolean | `required` | If `true`, resample the `events` file jointly with the data and save it as `out_dir/events.tsv`; an `events` file is then required. |
| `param_pick_type` | string | `required`; blank = `None` | Channel type to keep before resampling (e.g. `meg`, `eeg`). Blank keeps all channels. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

This App has not yet been registered on brainlife.io, so it cannot be run from the web interface yet.

### Locally

Requires Singularity/Apptainer; `main` runs `python3 main.py` in the `brainlifemeeg/mne:1.12.1` container, which it pulls from Docker Hub.

1. Clone the repository with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/resampling.git
   cd resampling
   ```

2. Create `config.json` with the config keys and paths to your input files (use `null` for the optional files you do not provide), for instance:

   ```json
   {
     "fif": "/path/to/sub-01_task-example_raw.fif",
     "calibration": null,
     "crosstalk": null,
     "headshape": null,
     "destination": null,
     "channels": null,
     "events": null,
     "param_epoched_data": false,
     "param_sfreq": 512,
     "param_npad": "auto",
     "param_window": "boxcar",
     "param_stim_picks": null,
     "param_n_jobs": 1,
     "param_raw_pad": "reflect_limited",
     "param_epoch_pad": "edge",
     "param_save_jointly_resampled_events": false,
     "param_pick_type": null
   }
   ```

3. Launch the App:

   ```bash
   ./main
   ```

   The resampled data are written to `out_dir/` and the processing messages to `product.json`.

## Configuration Parameters

The input files (`fif`, `calibration`, `crosstalk`, `headshape`, `destination`, `events` and `channels`) are listed under Inputs above; only `fif` is required, and the optional ones default to `null`. A blank value in `config.json` is read as `null` (`None`). The parameters below have no default: this App reads every `param_*` key directly, so a key missing from `config.json` stops the run with a `KeyError` (`param_raw_pad` is only read for continuous data and `param_epoch_pad` only for epoched data). A blank `param_stim_picks` or `param_pick_type` is meaningful (see the table). A blank `param_epoched_data` is treated as epoched data (only `false` selects continuous data), a blank `param_save_jointly_resampled_events` is treated as `false`, a blank `param_npad` or `param_n_jobs` raises an error, and a blank `param_sfreq`, `param_window`, `param_raw_pad` or `param_epoch_pad` is passed to MNE as `None`.

| key | type | default | description |
|---|---|---|---|
| `param_epoched_data` | boolean | `required` | If `false`, the input is continuous data (`mne.io.read_raw_fif`, resampled with `Raw.resample`); otherwise it is read as epochs (`mne.read_epochs`, resampled with `Epochs.resample`). |
| `param_sfreq` | number | `required` | New sampling frequency (Hz). |
| `param_npad` | number or `auto` | `required` | Amount to pad the start and end of the data: `auto` or an integer number of samples. |
| `param_window` | string | `required` | Frequency-domain window used for resampling (e.g. `boxcar`). |
| `param_stim_picks` | list | `required`; blank = `None` | Indices of the stim channels, which are simply subsampled or supersampled without filtering (continuous data only). Blank lets MNE choose the stim channels automatically. A string such as `[1, 2]` is also accepted. |
| `param_n_jobs` | number or `cuda` | `required` | Number of parallel jobs (integer); `cuda` if cupy is installed. |
| `param_raw_pad` | string | `required` (continuous data) | Type of padding used for continuous data (e.g. `reflect_limited`). |
| `param_epoch_pad` | string | `required` (epoched data) | Type of padding used for epoched data (e.g. `edge`). |
| `param_save_jointly_resampled_events` | boolean | `required` | If `true`, the `events` file is resampled jointly with the data and saved as `out_dir/events.tsv` (continuous data only). The app stops with an error if this is `true` and no `events` file is provided. |
| `param_pick_type` | string | `required`; blank = `None` | Channel type to keep before resampling (e.g. `meg`, `eeg`), passed to `data.pick`. Blank keeps all channels; channels of other types are dropped from the output. |

Parameter names and descriptions follow the arguments of `mne.io.Raw.resample` and `mne.Epochs.resample`.

## Technical Details

- Continuous data are read with `mne.io.read_raw_fif` (`allow_maxshield=True`), loaded into memory and resampled with `Raw.resample`; epoched data are read with `mne.read_epochs` and resampled with `Epochs.resample`.
- Events are resampled jointly with continuous data only: the `sample` and `value` columns of the events file are turned into an MNE events array (`first_samp + sample`), passed to `Raw.resample` and written back as a BIDS-compliant `events.tsv` with `mne_bids.write_raw_bids` (event types are named `events_1`, `events_2`, ...). The temporary `bids/` directory this creates is removed by `main` at the end of the run.
- If a channels file is provided, the channels whose `status` is `bad` replace `info['bads']` of the recording, and a warning is added to `product.json` when they differ.
- The calibration, crosstalk, head position and destination files are not used for resampling; the channels and events files are used as described above. Every optional file that is provided (and exists) is copied to `out_dir` by `read_optional_files` from `brainlife_utils` as `calibration_meg.dat`, `crosstalk_meg.fif`, `headshape.pos`, `destination.fif`, `channels.tsv` and `events.tsv` (the latter is replaced by the resampled events when `param_save_jointly_resampled_events` is true). `read_optional_files` also accepts `<name>_override` keys that take precedence over the plain key.

## Limitations

- When continuous data are resampled, `product.json` carries the reminder that it is generally recommended to epoch first and then downsample, rather than epoch downsampled data.
- The joint resampling of events is flagged in the code as still to be tested on non-resting-state data.
- The jointly resampled events are written with `mne_bids.write_raw_bids` using the BIDS datatype `meg`, so the data kept by `param_pick_type` must contain MEG channels for `param_save_jointly_resampled_events` to work (it stops with an error on EEG-only data).
- In the jointly resampled `events.tsv`, the `sample` column is expressed at the new sampling frequency but the `onset` column (in seconds) is computed by `mne_bids` from the sampling frequency of the input recording.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Resample MEG/EEG Data. brainlife.io App (not yet registered; source: [github.com/BrainlifeMEEG/resampling](https://github.com/BrainlifeMEEG/resampling))
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Appelhoff S, Sanderson M, Brooks T, et al. MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. *Journal of Open Source Software* 4:1896 (2019). [doi:10.21105/joss.01896](https://doi.org/10.21105/joss.01896)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Aurore Bussalb (https://github.com/abussalb)

**Contributors**

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
