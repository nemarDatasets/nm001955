[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001955-blue)](https://doi.org/10.82901/nemar.nm001955)

# Data for: The upper bound of the misclassification risk for the long-term myoelectric signal recognition based on the adaptive learning

Surface EMG root-mean-square (RMS) envelope recordings of eight hand and wrist movements, converted to BIDS. This is a **derivative** dataset: the electrodes themselves output a smoothed RMS envelope (0-5 V), not the raw EMG signal.

## Source

Huang, Q., Jiang, L., Yang, D., & Liu, H. Mendeley Data, Version 2. https://doi.org/10.17632/j4pm6s3fzy.2 (CC-BY-4.0). Only the raw data folder (`RawEMGData`, 8 subjects x 24 session files) was converted. The classification result folders (`CCSResult`, `RCSResult`, `ZCSResult`) are not included.

The acquisition details below come from Huang et al. (2017), Sensors 17(6):1370, https://doi.org/10.3390/s17061370. The Mendeley record does not link this article; it was identified because its protocol matches the record (8 subjects, 24 sessions each recorded every half hour, 4000 samples per session, 500 per motion, 7 channels).

## Recordings

- Subjects: 8 (`sub-01` to `sub-08`), able-bodied; the article reports five men and three women, all right-handed, without per-subject values
- Sessions: 24 per subject (`ses-01` to `ses-24`), one every half hour during one day
- Recordings: 192 EDF files, `task-handwrist`; the `run` label equals the session number
- Channels: 7 electrodes (Otto Bock) around the forearm, in volts
- Sampling rate: 100 Hz; 4000 samples (40 s) per recording; 2.13 hours in total
- Recordings are **discontinuous**: only samples of contractions above 20 % of the maximum voluntary contraction were kept, so consecutive samples are not necessarily contiguous in real time

## Events

Column 8 of each source file is the motion label. `events.tsv` has one row per 500-sample block, with `trial_type` `motion-<code>` using the source codes 1, 6, 9, 14, 17, 22, 25 and 26. The source does not document which code means which movement. The article lists the eight movements as wrist flexion, wrist extension, ulnar deviation, radial deviation, all finger extension, all finger flexion, thumb-index extension and thumb-index flexion; no code-to-movement mapping is assumed here.

## Ethics

Quoted verbatim from Section 2.5.2 of Huang et al. (2017):

> All the experimental protocols of this study were approved by the Ethical Committee of Harbin Institute of Technology and conformed to the Declaration of Helsinki. All subjects were fully informed about the procedures, risk, and benefits of the study, and written informed consent was obtained from all subjects before the study.

## Licence

CC-BY-4.0; see `LICENSE`.

## Other contents

`derivatives/neuralreport/` holds an automated quality-control report.
