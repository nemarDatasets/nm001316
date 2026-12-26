[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001316-blue)](https://doi.org/10.82901/nemar.nm001316)

# ANPHY-Sleep: high-density sleep EEG and polysomnography in healthy adults

## Overview

**ANPHY-Sleep** (`doi:10.17605/OSF.IO/R26FH`, `CC0-1.0`; Wei et al., *Scientific Data*, 2024, `10.1038/s41597-024-03722-1`) comprises uninterrupted overnight `1,000 Hz` combined **83-channel high-density scalp electroencephalography (`HD-EEG`)** and **American Academy of Sleep Medicine (`AASM`) polysomnography (`PSG`: `EOG`, submental and bilateral anterior tibialis `EMG`, and modified lead-II `ECG`)** recorded from all `29` screened healthy adults (`13` female, `16` male; ages `20–44` years, `PSQI < 5`, `AHI <= 15/h`) at the Research Sleep Laboratory of the McGill University Health Centre Research Institute / Montreal Neurological Institute (`29` continuous overnight `EDF+C` recordings, **`217.7975` hours** total), curated into BIDS-EEG format with board-certified 30-second sleep-stage annotations (`*_events.tsv`) and co-registered 3D digitized scalp electrode coordinates (`*_electrodes.tsv`).

## Cohort, Upstream OSF Inventory, and Header Normalization (`doi:10.17605/OSF.IO/R26FH`)

- **Complete 29-participant cohort (`sub-EPCTL01`–`sub-EPCTL29`)**: All `29` overnight recordings (`EPCTL01-2025.zip` [`EPCTL01 - fixed.edf`] and `EPCTL02.zip`–`EPCTL29.zip`, `217.7975` hours total continuous recording duration including pre-lights-out/post-awakening `L` epochs; lights-off-to-lights-on `TRT` sums to `201.65` hours across participants, the sum of `trt_min` in `participants.tsv`) are included. Individual demographics and clinical sleep macrostructure metrics (`TRT`, `TST`, sleep efficiency, `SOL`, `REML`, `WASO`, and `N1`/`N2`/`N3`/`REM` durations) from `Details information for healthy subjects.csv` are preserved in `participants.tsv` and documented in `participants.json`.
- **In-place EDF+C header de-identification & unit normalization**: All `29` upstream recordings are continuous `EDF+C` files (`93` physiological channels at `1000 Hz` + `EDF Annotations`, `60 Hz` line frequency). Fixed `patient_id` (`X X X X`), `recording_id` (`Startdate X X X X`), and `startdate`/`starttime` (`01.01.85` / `00.00.00`) header fields were scrubbed in-place to remove acquisition calendar dates exported by `AnyWave_EDF+_exporter`. In the upstream AnyWave EDF signal headers, `EEG` and `ECG` channels specify `uV` (`[-8000, 8000]`), whereas bipolar `EOG` and surface `EMG` channels contain `'?'` in the 8-byte `physical_dimension` field (`[-10000, 10000]` microvolt range on the Nihon Kohden `JE-120` amplifier; Wei et al., 2024, Table 1); those `'?'` header fields were normalized in-place to `uV` (`µV` in `*_channels.tsv`) without modifying any 16-bit integer signal samples.
- **3D electrode coordinates & companion OSF files**: Co-registered group-average 3D scalp coordinates (`x` anterior, `y` left, `z` superior, in `cm`) for all `83` collodion-glued 10-10 electrodes from `Co-registered average positions.pos` are mapped to each participant's exact EDF channel labels in `sub-*_electrodes.tsv` and `sub-*_coordsystem.json`. Downstream MATLAB/Python helper scripts (`Code.zip`) and `High-Density-SleepCleaner` binary channel-by-epoch mask matrices (`Artifact matrix.zip`) are omitted from the raw BIDS tree and remain available at `https://osf.io/r26fh/`.
- **Authors note**: OSF metadata lists organizational account `ANPHY Lab` (`Birgit Frauscher` lab), while `dataset_description.json` `Authors` lists the full author team documented in `Readme.txt` and Wei et al. (*Scientific Data*, 2024, `10.1038/s41597-024-03722-1`).

## Channels and AASM Sleep Stage Annotations

- **Channels (`83` `EEG` + `2` `EOG` + `6` `EMG` + `2` `ECG` = `93` physiological channels at `1000 Hz`, `PowerLineFrequency = 60 Hz`)**: `83` collodion-glued 10-10 scalp electrodes (`Fp1`–`PO8`, `SO1`/`SO2`, `ZY1`/`ZY2`, inferior temporal/frontal/parietal ring `F9`/`F10`/`F11`/`F12`, `FT9`–`FT12`, `T9`/`T10`, `TP9`–`TP12`, `P9`–`P12`), `EOG1`/`EOG2`, submental chin (`ChEMG1`/`ChEMG2`) and bilateral anterior tibialis (`RLEG-`/`RLEG+`, `LLEG-`/`LLEG+`) `EMG`, and modified lead-II torso `ECG1`/`ECG2` recorded on a 256-channel Nihon Kohden `JE-120` system.
- **Sleep Stage Events (`*_events.tsv` / `events.json`; `26145` total 30-s epochs across `29` nights: `L` (`1948`), `N/A` (`4`), `N1` (`2406`), `N2` (`9874`), `N3` (`4450`), `R` (`3025`), `W` (`4438`))**: Manually scored in Neurotronics `Polysmith 12.0` by a board-certified polysomnography technologist per AASM guidelines (`W` = Wake, `N1` = NREM Stage 1, `N2` = NREM Stage 2, `N3` = NREM Stage 3 slow-wave sleep, `R` = REM sleep, `L` = laboratory lights-on state, `N/A` = unscored/indeterminate epoch).

## Ethics and Provenance

- **Ethics Approval** (`10.1038/s41597-024-03722-1`, Methods — Ethics statement): "All study participants provided written informed consent to the open publication of the data according to the study protocol approved by the Research Ethics Board of the Montreal Neurological Hospital and Institute (MP-37-2018-3886)."
- **Source Dataset (OSF)**: https://osf.io/r26fh/ (`10.17605/OSF.IO/R26FH`, Version `1`, `CC0-1.0`)
- **Companion Publication**: https://doi.org/10.1038/s41597-024-03722-1

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `NeuralReport`.


## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, cohort/header normalization notes, channel/event descriptions, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC0-1.0 legal text.
- `.bidsignore`, `.gitignore`: BIDS validator and git ignore rules.
- `.github/workflows/` (`bids-validation.yml`, `pr-merge.yml`, `version-check.yml`): CI workflows.
- `.nemar/metadata.json`: NEMAR publication metadata.
- `participants.tsv` / `participants.json`: demographics and overnight sleep macrostructure metrics for all 29 participants (`sub-EPCTL01`–`sub-EPCTL29`).
- `events.json` and `scans.json`: AASM sleep stage event and scan table column definitions.
- `sub-EPCTL01/` .. `sub-EPCTL29/`: one subject folder per participant, each with `sub-*_scans.tsv` and an `eeg/` folder holding the overnight 1000 Hz 93-channel HD-EEG + PSG EDF+C recording (`*_task-sleep_eeg.edf`, `*_task-sleep_eeg.json`), channel table (`*_task-sleep_channels.tsv`), 30-s AASM event table (`*_task-sleep_events.tsv`), electrode table (`*_electrodes.tsv`) and coordinate system (`*_coordsystem.json`).
- Counts: 29 participants, 0 sessions (no `ses-*` directories), 29 recordings (one per participant), 93 channels per recording (83 EEG, 2 EOG, 6 EMG, 2 ECG), sampling rate 1000 Hz.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary (`README.md`, `report.html`, `summary.json`, `dataset_description.json`).
