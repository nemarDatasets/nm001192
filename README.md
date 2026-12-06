[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001192-blue)](https://doi.org/10.82901/nemar.nm001192)

# Replication Data for: The ASME-speller: 30-class Auditory Brain-Computer Interface Speller Using Stream Segregation and the QWERTY Layout

## Overview

Raw `66`-channel BIDS-EEG dataset (`BIDS 1.10.0`, `DatasetType: raw`, European Data Format `.edf` at `1000.0 Hz`) mirroring the Harvard Dataverse release (`https://doi.org/10.7910/DVN/TYRCWL`, `Version 1.0`, `CC0-1.0`) accompanying Kojima & Kanoh (2026, *Frontiers in Human Neuroscience*, `20`:`1807535`, `https://doi.org/10.3389/fnhum.2026.1807535`).

- **Participants (`10` of `10` study & Dataverse subjects):** `10` healthy native Japanese-speaking adults (`sub-01` through `sub-10`; aged `21`–`28` years, mean `23.4` years, `4` female; upstream `participants.tsv` withholds per-subject demographics for anonymization). Note that `sub-10` is included in this repository and in all online/offline BCI classification analyses in Kojima & Kanoh (2026), and was excluded only from the grand-average ERP plot (Section 2.6 / Figure 3) due to noise.
- **Session & run breakdown (`150` EDF recordings, `15.400236` hours total):** Each participant completed `1` session (`ses-1`) comprising `15` recordings:
  - `task-oddball` (`run-1`, `run-2` = `20` EDFs): Two-stimulus auditory oddball (`250` standard `500 Hz` non-targets [`trial_type=1`] and `50` deviant `1000 Hz` targets [`trial_type=11`] per run).
  - `task-offline` (`run-1`..`run-6` = `60` EDFs): `30`-class ASME-speller offline calibration (`5` trials/run, `15` sequences x `30` spoken QWERTY-row letter/symbol stimuli at `0.2 s` SOA = `450` stimuli/trial).
  - `task-online` (`run-1`..`run-3` = `30` EDFs): `30`-class ASME-speller real-time online BCI spelling (`5` trials/run, shrinkage-LDA letter feedback).
  - `task-restingstateeyesopen` (`run-1` pre-task, `run-2` post-task = `20` EDFs) and `task-restingstateeyesclosed` (`run-1` pre-task, `run-2` post-task = `20` EDFs): `1`-minute resting-state recordings.
- **Event files (`128` of `150` recordings carry `*_events.tsv`):** All `110` active task recordings (`20` `oddball`, `60` `offline`, `30` `online`) contain full stimulus and trial-onset markers (`1`–`30` non-target `A`–`Z`/`SPACE`/`PERIOD`/`COMMA`/`DELETE`, `101`–`130` target stimuli, `201`–`230` trial-start target indicators; `1` and `11` in `oddball`, documented in `*_events.json`). During resting-state runs no experimental stimuli were presented; `18` of the `40` resting-state runs carry a single LSL/MNE `BAD_ACQ_SKIP` boundary annotation in `*_events.tsv`, while the remaining `22` resting-state runs contain `0` annotations and therefore have no `*_events.tsv` file.

## EEG acquisition and repository scope

- **Hardware & recording (`1000.0 Hz`, Shibaura Institute of Technology, Tokyo, `50 Hz` mains):** `64` passive `Ag/AgCl` scalp EEG channels (`Fp1`..`O2`, extended `10-20` layout, **EasyCap**) plus `2` EOG channels (`vEOG`, `hEOG`) amplified by a **Brain Products BrainAmp** system (`right mastoid` reference, `left mastoid` ground, streamed via Lab Streaming Layer and exported upstream to anonymized `.edf` without altering signal values).
- **Upstream non-EEG files:** The `30` Amazon Polly `.wav` voice stimulus files (`derivatives/stimuli/`) and `derivatives/online_classification_results.tsv` remain available at `https://doi.org/10.7910/DVN/TYRCWL`.

## Citation, licence, and ethics (`2026-12-06`)

- **Source dataset (`SourceDatasets`):** Simon Kojima (2026). *Replication Data for: The ASME-speller: 30-class Auditory Brain-Computer Interface Speller Using Stream Segregation and the QWERTY Layout* (`Version 1.0`). Harvard Dataverse, `https://doi.org/10.7910/DVN/TYRCWL`.
- **Associated publication:** Kojima, S., & Kanoh, S. (2026). *Frontiers in Human Neuroscience*, `20`:`1807535`, `https://doi.org/10.3389/fnhum.2026.1807535`.
- **Licence:** `CC0-1.0` (CC0 1.0 Universal Public Domain Dedication; see `LICENSE`).
- **Ethics approvals (`EthicsApprovals`):** `"The study protocol was approved by the Review Board on Bioengineering Research Ethics of the Shibaura Institute of Technology and conducted in accordance with the Declaration of Helsinki."` (verbatim from Section 2.1 of Kojima & Kanoh, 2026, `https://doi.org/10.3389/fnhum.2026.1807535`).
