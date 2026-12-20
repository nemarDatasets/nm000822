# Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.

In short: fNIRS hyperscanning of live and static face viewing in online UK-US adult dyads (Hakim et al. 2026).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1162%2Fimag.a.1101-blue)](https://doi.org/10.1162/imag.a.1101)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- The associated paper (text copy in sourcedata/paper/10.1162_imag.a.1101.txt) says: "fNIRS data were converted from optical densities to HbO2 and HHb using the modified Beer–Lambert Law ( Matcher et al., 1995) using the Shimadzu LABNIRS in-built software." Whether further processing steps described in the paper (for example filtering, detrending or motion correction) were applied to the released files is not stated by the source, unless noted elsewhere in this README. Source format as read by the converter: signal tables.
## Original description (repository metadata, shortened)

Videoconferencing technology has become a staple of everyday life and has found widespread use in business, education, and telemedicine. Despite this, there have been few empirical studies investigating the neural correlates of interactions during this form of communication. This study investigates [...]


## Citation and contact

Hirsch, Joy, Hakim, Uzair, Noah, JA, Zhang, Xian, Gunasekaraa, N., Hamilton, A., Pinti, P., Tachtsidis, Ilias. "Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.". https://doi.org/10.5061/dryad.2ngf1vj10. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source

- Repository: dryad (dryad:10.5061/dryad.2ngf1vj10)
- Dataset DOI: https://doi.org/10.5061/dryad.2ngf1vj10
- URL: https://doi.org/10.5061/dryad.2ngf1vj10
- Creators (repository metadata): Hirsch, Joy; Hakim, Uzair; Noah, JA; Zhang, Xian; Gunasekaraa, N.; Hamilton, A.; Pinti, P.; Tachtsidis, Ilias
- Publication year: 2026
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1162/imag.a.1101 (Investigating face processing in online interactions via UK–US hyperscanning using fNIRS) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Ethics approval was granted by the Yale University Human Investigation Committee (HIC#: 1501015178) and the UCL Research Ethics Committee (5975/003).


## At a glance

- 40 participant(s); 179 SNIRF recording(s); task(s): faceviewing; device (sidecar): Shimadzu LABNIRS; sampling 12.3457 Hz (conversion is converted from upstream recordings; details in Conversion below).

## Contents of this copy

- Recordings converted: 179 of 179 selected (table files in the release); subjects: 40; total duration: 15.306 h.
- fNIRS recording files found by the census, by format: {'table': 179}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 159}. They stay available from the source repository.
- Tasks (BIDS task labels): faceviewing.
- Device (census): Shimadzu.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 22454, 'NIRSCWHBR': 22454, 'MISC': 74}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 40 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "All 40 participants were included in the analysis."
- Paper text on age range (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "In total, 40 self-declared healthy participants (20 dyads) participated in the study, 26 female, 11 male and 3 self-classified “others”; mean age: 28.2 +/- 8; a"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "In total, 40 self-declared healthy participants (20 dyads) participated in the study, 26 female, 11 male and 3 self-classified “others”; mean age: 28.2 +/- 8; a"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "In total, 40 self-declared healthy participants (20 dyads) participated in the study, 26 female, 11 male and 3 self-classified “others”; mean age: 28.2 +/- 8; a"
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC; some HbT columns were left out, see the notes); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Shimadzu LABNIRS csv exports: row 1 'CH<k>' labels, row 2 'time,flag,mark' then OxyHb/DeoxyHb/TotalHb per channel in channel order (128 or 134 channels at Yale, 88 at UCL); time in s; per the source README column 2 (flag) is the trigger of a task-condition onset and column 3 (mark) is empty.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal; for channels left out by the dataset config, see the notes, the comparison is with the source without them), and by counting events independently in the source.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Device | Shimadzu LABNIRS | a release file (.md) | fNIRS Data were collected via a multichannel continuous-wave system (LABNIRS, Shimadzu Corporation, Kyoto, Japan). | stated |
| Hemoglobin unit | mM*cm | test on the released values (lane facts unit decision, Job fb-facts-units-1440; R6/facts/units/dryad_10_5061_dryad_2ngf1vj10.md) | T1 n/a (release has Hb text exports only, no OMM/raw). T2 HbO range5-95 0.032 -> mM*cm /18 cm = 1.8 uM (in range); mM = 32 uM (10x above the 3 uM upper bound); HbO cardiac-band p-p 0.0238 -> mM*cm 1.3 uM, mM 24 uM (no clear cardiac peak at 8.13 Hz: band noise, used only as an upper bound). Median /x/ 0.0213 matches the brochure raw-signal example (+-0.06 mM cm). T3 n/a: the converted files carr... | derived-from-data |
| Wavelengths (nm) | 780, 805, 830 | https://doi.org/10.1162/imag.a.1101 (PMC12836396) | The LABNIRS systems emit NIR light at three wavelengths, 780, 805, and 830 nm. | paper |
| Sampling frequency (Hz) | Yale=8.13; UCL=12.34 | https://doi.org/10.1162/imag.a.1101 (PMC12836396) | Data were sampled at 8.13 Hz at Yale and 12.34 Hz at UCL. | paper |
| Path length | sd_distance_mm={'UCL': 30, 'Yale': '30 (head circ. >56.5 cm) or 27.5 (<56.5 c... | https://doi.org/10.1162/imag.a.1101 (PMC12836396) | Source and detectors were placed 3 cm apart at UCL, whilst Yale used distances of 3 cm for participants with head circumference greater than 56.5 cm, or 2.75 cm for a head circumference less than 56.5 cm. | paper |

- Flag: Hemoglobin unit not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Device: Paper (Hakim et al. 2025 Imaging Neuroscience, doi:10.1162/imag.a.1101, PMC12836396): "Each site uses the Shimadzu LABNIRS system."
- Wavelengths (nm): Also brochure C297-E089C p.3 (device-spec).
- Sampling frequency (Hz): UCL csv time column steps 0.081 s (=12.35 Hz) agree.
- Path length: No DPF stated.

## Known issues

- For 22 files HbT differs from HbO+HbR and is kept in a second SNIRF data block (/nirs/data2); MNE-Python reads HbO/HbR only.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (a) MNI / template 3D.

## Events

- 1453 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from column 2 (flag), described by the source README as the trigger indicating the onset of a task condition. trial_type is the raw trigger code; a single code 2 near the file start is not documented by the source.

## Known gaps

- two sites (Yale, UCL) reuse folder numbers S<nn> for different people; subject labels keep the site: leS<nn> = Yale/S<nn>, CLS<nn> = UCL/S<nn> (rename in the converted tree if preferred).
- channel k is the k-th OxyHb/DeoxyHb/TotalHb triplet (header CH<k>); no source/detector pairs in the table, MNI channel positions (MNI.txt) not converted.
- four conditions (live/static face x mask on/off) are separate runs in time order at Yale and one continuous file at UCL; the condition of each run is in RunOrder.txt (not mapped), so task is one label with run numbers; Yale S12 and S23 have fewer than 8 run files.
- column 3 (mark) is empty in the source and is not converted.

## Source data, code and quality checks (version 1.0.2)

- sourcedata/dryad_10.5061_dryad.2ngf1vj10/: provenance and exclusion records (`MANIFEST.tsv`, `EXCLUDED.tsv`; see `sourcedata/README`). Original archives, dated native recordings, workbooks, and auxiliary documents/images are omitted from this public deposit and remain available at the upstream source record.
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check FLAG (hbo: declared unit implies median SD 286 uM (outside 0.005-50.0 uM); magnitudes fit uM (scaling factor ~1e+4); declared unit implies median SD 307 uM (outside 0.005-50.0 uM); magnitudes fit uM (scaling factor ~1e+4); hbr: declared unit implies median SD 239 uM (outside 0.005-50.0 uM); magnitudes fit); channel layout VARIES, 38 outlier recordings.

## Paper and verification

- Paper: Uzair Hakim (first author) (2025). Investigating face processing in online interactions via UK–US hyperscanning using fNIRS. Imaging Neuroscience. https://doi.org/10.1162/imag.a.1101
- Association with this dataset: confirmed (data statement: Dryad record 'Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS' / deposit ReferencesAndLinks [...]; N: 40 participants (20 dyads) / deposit 40 sub-* folders; task: online live vs static face viewing / deposit TaskName faceviewing, 179 recordings; device: Shimadzu LABNIRS at both sites, 780/805/830 nm, 8.13 Hz (Yale) and 12.34 Hz (UCL), 134 / 88 channels / deposit 8.547 / 8.130 / 12.346 Hz; 128, 134, 88 o [...]; authors: Hakim U., ..., Tachtsidis I., Hirsch J. (Yale / UCL) / deposit Authors: Hirsch, Joy; Hakim, Uzair; Noah; Zhang; Gunasekara; Hamilton; Pinti; Tachtsidis).
- Checked against this deposit at commit 0e65b92e71d2 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Agrees (3): device.sampling_rate_hz (8.13, 12.34); placement.n_channels (134, 88); participants.n (40).
- Filled in from the paper (3): Manufacturer = Shimadzu in *_nirs.json (179 files) (doi:10.1162/imag.a.1101, page 6, paragraph 22); ManufacturersModelName = LABNIRS in *_nirs.json (179 files) (doi:10.1162/imag.a.1101, page 6, paragraph 22; note: one LABNIRS system per site (Yale and UCL)); EthicsApprovals = Ethics approval was granted by the Yale University Human Investigation Committee (HIC#: 1501015178) and the UCL Research [...] in dataset_description.json (doi:10.1162/imag.a.1101, page 5, paragraph 19).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (12): device.wavelengths_nm (780, 805, 830); placement.sd_distance_mm (30, 27.5); placement.regions (whole head (Yale), bilateral temporal, parietal and occipital regions (UCL)); placement.holder (cap); placement.anchors_10_20 (Cz); placement.digitized (yes); placement.digitizer (Polhemus Liberty electromagnetic digitiser (UCL); photogrammetry with a Structur [...]); participants.age_mean (28.2); participants.age_sd (8); participants.age_range (18, 50); participants.age_unit (years); participants.population (adults).
- Disagrees (0): nothing.
- Ethics (paper): "Ethics approval was granted by the Yale University Human Investigation Committee (HIC#: 1501015178) and the UCL Research Ethics Committee (5975/003)." (doi:10.1162/imag.a.1101, page 5, paragraph 19); consent: "All participants provided written informed consent in accordance with institutional guidance.".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 179 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.


## Directory layout

- `sub-CLS06/` .. `sub-CLS45/` (`40` subjects): Each subject directory contains `nirs/` with `*_task-faceviewing_nirs.snirf`, `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json` (`179` SNIRF recordings total).
- `participants.tsv`, `participants.json`: Participant IDs (`40` subjects).
- `derivatives/fnirs-montage/`, `derivatives/neuralreport/`: Optode montage tables and 4-file NeuralReport QC summary.
- `sourcedata/`: Source release manifest, exclusion inventory, licence notes, and paper text copy (no PDFs or images).
- `code/`: Conversion scripts and QC metadata.
- `dataset_description.json`, `CHANGES`, `README.md`: Root BIDS metadata.
