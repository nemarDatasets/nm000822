# Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.

fNIRS hyperscanning during live and video-mediated face viewing in adult dyads recorded at Yale and UCL. This NEMAR copy is a BIDS-NIRS (BIDS 1.10, SNIRF) conversion of the public Dryad release.

## Dataset type: derivative

The release holds oxygenated (HbO) and deoxygenated (HbR) haemoglobin concentration changes, not measured light intensities, so `DatasetType` is `derivative`. The paper states that optical densities were converted with the modified Beer-Lambert law in the Shimadzu LABNIRS software. The source does not state whether further processing (for example filtering or motion correction) was applied. The released values are unchanged.

## Contents

- 40 participants: 20 from UCL (`sub-CLS*`) and 20 from Yale (`sub-leS*`). Both sites number their source folders `S<nn>`, so the site prefix keeps different people apart.
- 179 SNIRF recordings, 15.3 hours in total, task label `faceviewing`.
- `participants.tsv` holds participant IDs only; the release has no per-subject demographic table. The paper reports 40 participants (26 female, 11 male, 3 self-classified "others"), mean age 28.2 +/- 8.
- Device (paper): Shimadzu LABNIRS at both sites, wavelengths 780, 805 and 830 nm, 3 cm source-detector distance (2.75 cm at Yale for head circumference under 56.5 cm).

## Channels and sampling rates

| Site | Recordings | Channels per recording (rows in `*_channels.tsv`) | Sampling frequency (Hz, from the SNIRF time vector) |
|---|---|---|---|
| UCL | 20 | 152 (3 recordings), 176 (17) | 12.346 (12.35) |
| Yale | 96 | 256, 257, 258 | 8.547 (8.55) |
| Yale | 63 | 268, 269, 270, 271, 273, 274, 278, 279, 281 | 8.130 |

The paper reports 8.13 Hz at Yale and 12.34 Hz at UCL. The released time columns of 96 Yale recordings give 8.547 Hz; the source does not explain the difference.

HbO and HbR channels are typed `NIRSCWHBO` and `NIRSCWHBR`. In 22 Yale recordings the released total haemoglobin (HbT) differs from HbO + HbR; it is kept in a second data block (`/nirs/data2`) and listed as `MISC` channels (channel counts above 256 and 268). MNE-Python reads the HbO/HbR block only.

## Units

The release and the paper do not state the haemoglobin unit, so `channels.tsv` gives `units` as `n/a` and the SNIRF files carry no `dataUnit`. LABNIRS software conventionally exports mM*cm; this has not been verified for these files. Do not treat the values as molar concentrations without checking.

## Events

179 `events.tsv` files with 1453 events. `trial_type` is the raw trigger code from column 2 (`flag`) of the source CSV, which the source README describes as marking the onset of a task condition:

| Code | Events |
|---|---|
| `576` | 711 |
| `1088` | 563 |
| `2` | 178 |
| `578` | 1 |

This copy has no verified key from codes to conditions; code `2`, near the start of a file, is not documented by the source.

## Conditions and runs

The study crossed live versus video (static) viewing with mask on versus off. At Yale the conditions are separate runs, numbered in time order: most participants have 8, two have 9, one has 7 and one has 6. At UCL each participant has one continuous file. The run-to-condition order is in the source release (`RunOrder.txt`) and is not mapped here, so all recordings share one task label.

## Positions and probe layout

The converted tables carry no source-detector pair list and no positions. Source and detector indices (`S<k>_D<k>`) are the channel numbers of the export, not optode identities, and positions are stored as `n/a` (NaN in SNIRF). Position and layout files of the release are not converted.

## Ethics and licence

- Ethics (paper, doi:10.1162/imag.a.1101): "Ethics approval was granted by the Yale University Human Investigation Committee (HIC#: 1501015178) and the UCL Research Ethics Committee (5975/003)."
- Licence: CC0-1.0, as stated by the source record; see `LICENSE`.

## Source and citation

Hirsch, Joy; Hakim, Uzair; Noah, JA; Zhang, Xian; Gunasekaraa, N.; Hamilton, A.; Pinti, P.; Tachtsidis, Ilias. "Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS." Dryad, version 1. https://doi.org/10.5061/dryad.2ngf1vj10

Associated paper: Investigating face processing in online interactions via UK-US hyperscanning using fNIRS. Imaging Neuroscience. https://doi.org/10.1162/imag.a.1101

## Files

`sub-*/nirs/` (recordings and sidecars), `participants.tsv`, `participants.json`, `task-faceviewing_events.json`, `dataset_description.json`, `CHANGES`, `LICENSE`, `sourcedata/` (provenance records only) and `derivatives/neuralreport/` (quality-control summary).
