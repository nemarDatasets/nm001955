# Data for: The upper bound of the misclassification risk for the long-term myoelectric signal recognition based on the adaptive learning

Raw surface EMG dataset with 7 EMG channels and motion labels, converted to BIDS.

- Source: https://doi.org/10.17632/j4pm6s3fzy (Version 2), Mendeley Data
- Companion publication: Huang, Q., Yang, D., Jiang, L., Zhang, H., Liu, H., & Kotani, K. (2017). A Novel Unsupervised Adaptive Learning Method for Long-Term Electromyography (EMG) Pattern Recognition. Sensors, 17(6), 1370. https://doi.org/10.3390/s17061370
- License: CC-BY-4.0 (official text in `LICENSE`)
- Subjects: 8 (`sub-01`..`sub-08`)
- Sessions: 192 (24 sessions per subject, `ses-01`..`ses-24`)
- Recordings: 192 EDF files (one per session)
- EMG channels: 7 per recording
- Sampling rate: 1000 Hz (4000 samples per recording, 4.0 s)
- Total recording duration: 0.2133 hours

Each source `.dat` file (4000 samples x 8 columns: 7 EMG channels plus a motion label column) was converted to EDF. Motion label changes are written to the matching `*_events.tsv` file as `trial_type` values `motion-<label>`.

## Licence and ethics

- **Licence:** CC-BY-4.0. The official licence text is in the `LICENSE` file at the root of this dataset. The `License` field in `dataset_description.json` matches it.
- **Companion publication:** Huang et al. (2017), Sensors 17(6):1370, doi:10.3390/s17061370. The data were recorded for the study described in this paper.
- **Ethics approval:** The approval statement below is quoted verbatim from Section 2.5.2 of the companion publication (PMC5492218). It is also recorded in the `EthicsApprovals` field of `dataset_description.json`:

  > All the experimental protocols of this study were approved by the Ethical Committee of Harbin Institute of Technology and conformed to the Declaration of Helsinki. All subjects were fully informed about the procedures, risk, and benefits of the study, and written informed consent was obtained from all subjects before the study.

## Directory layout

```
dataset_description.json          BIDS dataset metadata (Name, Version 1.0.1, License, SourceDatasets, EthicsApprovals, ReferencesAndLinks)
participants.tsv                  8 rows: sub-01 .. sub-08
participants.json                 Column description for participants.tsv
LICENSE                           Official CC-BY-4.0 licence text
README.md                         This file
CHANGES                           Version history
.bidsignore
.gitignore
.nemar/metadata.json              NEMAR platform metadata (not BIDS data)
sub-01/ ... sub-08/
  ses-01/ ... ses-24/
    emg/
      sub-XX_ses-YY_task-rest_run-YY_emg.edf          EMG recording (7 channels, 1000 Hz)
      sub-XX_ses-YY_task-rest_run-YY_emg.json         Recording metadata
      sub-XX_ses-YY_task-rest_run-YY_channels.tsv     Channel names (EMG1..EMG7), type EMG, units uV
      sub-XX_ses-YY_task-rest_run-YY_events.tsv       onset, duration, trial_type (motion label changes)
derivatives/
  neuralreport/                   NeuralReport quality-control output (not raw data)
    README.md
    dataset_description.json
    summary.json
    report.html
```

Every `sub-XX/ses-YY/emg/` directory contains exactly the four files listed above. Each session's `run` label equals its session number (for example `ses-07` is `run-07`).
