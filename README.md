[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000822-blue)](https://doi.org/10.82901/nemar.nm000822)

# Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.

fNIRS hyperscanning during live and video-mediated face viewing in adult dyads recorded at Yale and UCL. This NEMAR copy is a BIDS-NIRS (BIDS 1.10, SNIRF) conversion of the public Dryad release.

## Dataset type: derivative

The release holds oxygenated (HbO) and deoxygenated (HbR) haemoglobin concentration changes, not measured light intensities, so `DatasetType` is `derivative`. The paper states that optical densities were converted with the modified Beer-Lambert law in the Shimadzu LABNIRS software. The source README calls the released files unprocessed, which we read as no processing after that conversion; the filtering and global mean removal reported in the paper belong to its analysis. The released values are unchanged.

## Contents

- 40 participants: 20 from UCL (`sub-CLS*`) and 20 from Yale (`sub-leS*`). Both sites number their source folders `S<nn>`, so the site prefix keeps different people apart.
- 179 SNIRF recordings, 15.3 hours in total, task label `faceviewing`.
- `participants.tsv` holds participant IDs only; the release has no per-subject demographic table. The paper reports 40 participants (26 female, 11 male, 3 self-classified "others"), mean age 28.2 +/- 8.
- Device (paper): Shimadzu LABNIRS at both sites, wavelengths 780, 805 and 830 nm, 3 cm source-detector distance (2.75 cm at Yale for head circumference under 56.5 cm).

## Channels and sampling rates

| Site | Participants | Recordings | HbO/HbR channel pairs | Rows in `*_channels.tsv` | Time step (s) | Sampling frequency (Hz) |
|---|---|---|---|---|---|---|
| UCL | `sub-CLS19` to `sub-CLS21` | 3 | 76 | 152 | 0.081 | 12.346 (12.35) |
| UCL | the other 17 | 17 | 88 | 176 | 0.081 | 12.346 (12.35) |
| Yale | `sub-leS06` to `sub-leS17` | 96 | 128 | 256, 257, 258 | 0.117 | 8.547 (8.55) |
| Yale | `sub-leS18` to `sub-leS25` | 63 | 134 | 268, 269, 270, 271, 273, 274, 278, 279, 281 | 0.123 | 8.130 |

The sampling frequency is the inverse of the time step in the released files. At Yale it goes with the channel layout: every 128-channel recording has 8.547 Hz and every 134-channel recording has 8.130 Hz. The paper gives one value per site (8.13 Hz and 134 channels at Yale, 12.34 Hz and 88 channels at UCL), which matches only the 134-channel Yale recordings. The source README gives 128 channels for Yale and lists the three UCL participants with 76 channels. Use the `SamplingFrequency` of each recording, not one value per site.

HbO and HbR channels are typed `NIRSCWHBO` and `NIRSCWHBR`. In 22 Yale recordings the released total haemoglobin (HbT) differs from HbO + HbR on some channels; those HbT channels are kept in a second data block (`/nirs/data2`) and listed as `MISC` channels (row counts above 256 and 268). MNE-Python reads the HbO/HbR block only.

42 HbO and HbR channels in 9 UCL recordings are marked `bad` in `*_channels.tsv`, with the reason in `status_description`: each holds one constant value in more than half of its samples. In all 179 recordings, no channel marked `good` does.

## Units

The source files, the source README and the paper call the values haemoglobin concentrations but give no unit, so `channels.tsv` gives `units` as `n/a` and the SNIRF files carry no `dataUnit`. The Shimadzu LABNIRS brochure (C297-E089) describes the output of this system as concentration change multiplied by path length, in mM cm. That is the likely unit, but the release does not confirm it. Do not treat the values as molar concentrations.

## Events

179 `events.tsv` files with 1453 events. `trial_type` is the trigger code from column 2 (`flag`) of the source CSV, which the source README describes as "trigger indicating the onset of a task condition starting".

| Code | Events | Where it occurs |
|---|---|---|
| `576` | 711 | UCL only, after the start of the recording |
| `1088` | 563 | Yale only, after the start of the recording |
| `2` | 178 | first sample (onset 0) of 178 recordings |
| `578` | 1 | first sample of `sub-CLS07`, in place of code `2` |

- `576` and `1088` are the task triggers of the two sites. They come in groups with 30.1 to 30.8 s between triggers, up to 4 per run at Yale. This fits the 30 s task and rest cycle and the 2 min condition length given in the paper. They do not say which condition was shown.
- `2` and `578` occur only at the first sample. The source does not define them; from their position they mark the start of the recording, not a stimulus.
- 16 Yale recordings contain only code `2`: all 7 of `sub-leS23`, all 8 of `sub-leS24`, and `sub-leS17` run 5. Nine other Yale recordings have 3 task triggers instead of 4.

## Conditions and runs

The study crossed two factors: the partner's face shown live over video or as a static photograph, and the partner with or without a face mask. The source defines four conditions:

| Condition | Face | Mask |
|---|---|---|
| 1 | live | on |
| 2 | live | off |
| 3 | static | on |
| 4 | static | off |

The source file `RunOrder.txt` gives the order of eight 2 min runs for each participant number (`06` is the row for `sub-leS06` and `sub-CLS06`):

| Participant number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 06 | 4 | 3 | 2 | 3 | 1 | 4 | 2 | 1 |
| 07 | 2 | 3 | 4 | 1 | 1 | 2 | 3 | 4 |
| 08 | 3 | 1 | 2 | 4 | 2 | 3 | 4 | 1 |
| 09 | 4 | 2 | 3 | 1 | 2 | 3 | 4 | 1 |
| 10 | 1 | 3 | 2 | 4 | 4 | 3 | 1 | 2 |
| 11 | 2 | 1 | 3 | 4 | 4 | 2 | 1 | 3 |
| 12 | 4 | 1 | 3 | 2 | 2 | 3 | 4 | 1 |
| 13 | 4 | 2 | 1 | 3 | 2 | 4 | 1 | 3 |
| 14 | 2 | 3 | 1 | 4 | 4 | 2 | 3 | 1 |
| 15 | 4 | 2 | 1 | 3 | 1 | 2 | 4 | 3 |
| 16 | 2 | 1 | 3 | 4 | 2 | 4 | 1 | 3 |
| 17 | 1 | 3 | 2 | 4 | 1 | 4 | 3 | 2 |
| 18 | 3 | 4 | 1 | 2 | 3 | 4 | 2 | 1 |
| 19 | 3 | 2 | 4 | 1 | 4 | 2 | 1 | 3 |
| 20 | 4 | 2 | 3 | 1 | 2 | 1 | 3 | 4 |
| 21 | 2 | 3 | 4 | 1 | 4 | 1 | 3 | 2 |
| 22 | 4 | 3 | 1 | 2 | 4 | 3 | 1 | 2 |
| 23 | 1 | 4 | 2 | 3 | 1 | 4 | 2 | 3 |
| 24 | 2 | 4 | 1 | 3 | 4 | 3 | 1 | 2 |
| 25 | 1 | 2 | 4 | 3 | 1 | 2 | 3 | 4 |

How this applies to the files:

- Yale, one file per run. The source README says that each file is one condition run and that `RunOrder.txt` gives its condition. For the 14 participants with 8 full-length runs numbered in time order (`sub-leS06`, `09`, `10`, `11`, `13` to `16`, `18` to `22`, `25`), run *k* is therefore expected to be column *k*. The files themselves carry no condition label, so this cannot be checked from the data.
- Yale, not mapped: `sub-leS07` and `sub-leS08` have 9 runs, `sub-leS12` has 6, `sub-leS23` has 7, and `sub-leS17` has 8 of which run 5 stops after 42.7 s. The source does not say which runs were repeated or are missing.
- Run numbers of two participants are not in time order. In time order the runs of `sub-leS17` are 4, 5, 6, 7, 8, 1, 2, 3 and those of `sub-leS24` are 1, 2, 3, 8, 4, 5, 6, 7. For `sub-leS24`, that sequence is expected to follow columns 1 to 8.
- UCL, one continuous file per participant. Most hold more than 8 groups of task triggers, and the source does not say which group belongs to which condition, so they are not mapped.

Because the condition is not recorded in the files, all recordings share the task label `faceviewing` and the condition is not added to `events.tsv`.

## Positions and probe layout

The converted tables carry no source-detector pair list and no positions. Source and detector indices (`S<k>_D<k>`) are the channel numbers of the export, not optode identities, and positions are stored as `n/a` (NaN in SNIRF). The release has a channel position file with MNI coordinates (`MNI.txt`) for each participant; these files are not converted.

## Ethics and licence

- Ethics (paper, doi:10.1162/imag.a.1101): "Ethics approval was granted by the Yale University Human Investigation Committee (HIC#: 1501015178) and the UCL Research Ethics Committee (5975/003)."
- Licence: CC0-1.0, as stated by the source record; see `LICENSE`.

## Source and citation

Hirsch, Joy; Hakim, Uzair; Noah, JA; Zhang, Xian; Gunasekaraa, N.; Hamilton, A.; Pinti, P.; Tachtsidis, Ilias. "Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS." Dryad, version 6. https://doi.org/10.5061/dryad.2ngf1vj10

Associated paper: Investigating face processing in online interactions via UK-US hyperscanning using fNIRS. Imaging Neuroscience. https://doi.org/10.1162/imag.a.1101

## Files

This copy has no `sourcedata/` folder.

`sub-*/nirs/` (recordings and sidecars), `participants.tsv`, `participants.json`, `task-faceviewing_events.json`, `dataset_description.json`, `CHANGES`, `LICENSE`, `derivatives/neuralreport/` (quality-control summary).
