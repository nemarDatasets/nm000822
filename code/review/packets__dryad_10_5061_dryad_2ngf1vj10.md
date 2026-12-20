# Review packet: dryad_10_5061_dryad_2ngf1vj10

- cid: dryad:10.5061/dryad.2ngf1vj10 | family: table | census format: generic:csv | device: Shimadzu | licence: CC0-1.0 | census hours 12.9 | census participants 31
- BIDS tree: <WORK_DIR>
- converter snapshot: <WORK_DIR> (commit ca02b73ce3)
- dataset config: <WORK_DIR>

## Gate report
```json
{
 "id": "dryad_10_5061_dryad_2ngf1vj10",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 4120,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 3759,
   "warning:JSON_KEY_RECOMMENDED": 361
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 179,
  "ok": 179,
  "data_exact": 179,
  "n_times_ok": 179,
  "time_equal": 179,
  "mne_ok": 179
 },
 "events": {
  "expected": 1453,
  "tsv": 1453,
  "src_stim_rows": 1453,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 802,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 802,
 "bytes": 1094310127,
 "subjects": 40,
 "hours": 15.306,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 179, 'duplicates_by_fingerprint': 0}; selected 179; ok 179; fail 0; subjects 40 (census measured 20); hours 15.306; subject rules {'regex': 179}
- errors: 0
- first and last recordings (of 179):
  - {"bids": "sub-CLS06/nirs/sub-CLS06_task-faceviewing_nirs.snirf", "n_times_src": 19228, "n_times_out": 19228, "n_ch_src": 176, "data_exact": true, "time_equal": true, "events_src": 33, "events_tsv": 33, "events_from": "reader_stim", "fs": 12.3457, "duration_s": 1557.47, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper: paper: Methods > Data acquisition > Functional near-infrared spectroscopy | Euro"], "types": {"NIRSCWHBO": 88, "NIRSCWHBR": 88}}
  - {"bids": "sub-CLS07/nirs/sub-CLS07_task-faceviewing_nirs.snirf", "n_times_src": 19746, "n_times_out": 19746, "n_ch_src": 176, "data_exact": true, "time_equal": true, "events_src": 33, "events_tsv": 33, "events_from": "reader_stim", "fs": 12.3457, "duration_s": 1599.43, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper: paper: Methods > Data acquisition > Functional near-infrared spectroscopy | Euro"], "types": {"NIRSCWHBO": 88, "NIRSCWHBR": 88}}
  - {"bids": "sub-CLS08/nirs/sub-CLS08_task-faceviewing_nirs.snirf", "n_times_src": 19459, "n_times_out": 19459, "n_ch_src": 176, "data_exact": true, "time_equal": true, "events_src": 37, "events_tsv": 37, "events_from": "reader_stim", "fs": 12.3457, "duration_s": 1576.18, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper: paper: Methods > Data acquisition > Functional near-infrared spectroscopy | Euro"], "types": {"NIRSCWHBO": 88, "NIRSCWHBR": 88}}
  - {"bids": "sub-leS25/nirs/sub-leS25_task-faceviewing_run-7_nirs.snirf", "n_times_src": 989, "n_times_out": 989, "n_ch_src": 271, "data_exact": true, "time_equal": true, "events_src": 5, "events_tsv": 5, "events_from": "reader_stim", "fs": 8.13008, "duration_s": 121.647, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "HbT is kept for pairs whose HbT differs from HbO+HbR (such files do not load in MNE-Python)", "HbT channels are stored in a second SNIRF data block (/nirs/data2, same time vector); /nirs/data1 holds the other channels, because mne.io.read_raw_snirf reads only da
  - {"bids": "sub-leS25/nirs/sub-leS25_task-faceviewing_run-8_nirs.snirf", "n_times_src": 989, "n_times_out": 989, "n_ch_src": 271, "data_exact": true, "time_equal": true, "events_src": 5, "events_tsv": 5, "events_from": "reader_stim", "fs": 8.13008, "duration_s": 121.647, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "HbT is kept for pairs whose HbT differs from HbO+HbR (such files do not load in MNE-Python)", "HbT channels are stored in a second SNIRF data block (/nirs/data2, same time vector); /nirs/data1 holds the other channels, because mne.io.read_raw_snirf reads only da
- aggregates over recordings: {'data_exact': 179, 'time_equal': 179, 'mne_ok': 179, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 179, 'events_from_reader_stim': 179}

## Tree (top level + first subject; tree total 802 files)
- .bidsignore
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-CLS06
- sub-CLS07
- sub-CLS08
- sub-CLS09
- sub-CLS10
- sub-CLS11
- sub-CLS12
- sub-CLS13
- sub-CLS14
- sub-CLS15
- sub-CLS16
- sub-CLS17
- sub-CLS18
- sub-CLS19
- sub-CLS20
- sub-CLS21

## dataset_description.json
```
{
  "Name": "Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "Hirsch, Joy",
    "Hakim, Uzair",
    "Noah, JA",
    "Zhang, Xian",
    "Gunasekaraa, N.",
    "Hamilton, A.",
    "Pinti, P.",
    "Tachtsidis, Ilias"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5061/dryad.2ngf1vj10",
    "https://doi.org/10.1162/imag.a.1101"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ca02b73ce3",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5061/dryad.2ngf1vj10",
      "URL": "https://doi.org/10.5061/dryad.2ngf1vj10"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1162/imag.a.1101)."
}

```
## participants.tsv
```
participant_id
sub-CLS06
sub-CLS07
sub-CLS08
sub-CLS09
sub-CLS10
sub-CLS11
sub-CLS12
sub-CLS13
sub-CLS14
sub-CLS15
sub-CLS16
sub-CLS17
sub-CLS18
sub-CLS19
sub-CLS20
sub-CLS21
sub-CLS22
sub-CLS23
sub-CLS24
sub-CLS25
sub-leS06
sub-leS07
sub-leS08
sub-leS09
sub-leS10
sub-leS11
sub-leS12
sub-leS13
sub-leS14
sub-leS15
sub-leS16
sub-leS17
sub-leS18
sub-leS19
sub-leS20
sub-leS21
sub-leS22
sub-leS23
sub-leS24
sub-leS25

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Data from: Investigating face processing in online interactions via UK-US Hyperscanning using fNIRS.

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Videoconferencing technology has become a staple of everyday life and has found widespread use in business, education, and telemedicine. Despite this, there have been few empirical studies investigating the neural correlates of interactions during this form of communication. This study investigates [...]

## Source

- Repository: dryad (dryad:10.5061/dryad.2ngf1vj10)
- Dataset DOI: https://doi.org/10.5061/dryad.2ngf1vj10
- URL: https://doi.org/10.5061/dryad.2ngf1vj10
- Creators (repository metadata): Hirsch, Joy; Hakim, Uzair; Noah, JA; Zhang, Xian; Gunasekaraa, N.; Hamilton, A.; Pinti, P.; Tachtsidis, Ilias
- Publication year: 2026
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1162/imag.a.1101 (Investigating face processing in online interactions via UK–US hyperscanning using fNIRS) [paper link (confirmed, repo;reverse;title)]

## Contents of this copy

- Recordings converted: 179 of 179 selected (table files in the release); subjects: 40; total duration: 15.306 h.
- fNIRS recording files found by the census, by format: {'table': 179}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 159}. They stay available from the source repository.
- Tasks (BIDS task labels): faceviewing.
- Device (census): Shimadzu.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 22454, 'NIRSCWHBR': 22454, 'MISC': 74}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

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
- 179 of 179 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: HbT channels are stored in a second SNIRF data block (/nirs/data2, same time vector); /nirs/data1 holds the other channels, because mne.io.read_raw_snirf reads only data1 and refuses HbT (dataset config hbt_separate_block: lane 9: 22/179 files keep HbT (differs from HbO+HbR beyond 1e-4, verify l9) and fail MNE; HbT written to /nirs/data2, HbO/HbR in data1, values unchanged); HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt); HbT is kept for pairs whose HbT differs from HbO+HbR (such files do not load in MNE-Python); probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper: paper: Methods > Data acquisition > Functional near-infrared spectroscopy | Euro; signal table without a probe layout: source/detector indices are the table channel numbers.

## Known issues

- The release does not state the unit of the HbO/HbR values: channels.tsv gives units n/a and the values are stored as released (their magnitudes alone do not identify the unit).
- For 22 files HbT differs from HbO+HbR and is kept in a second SNIRF data block (/nirs/data2); MNE-Python reads HbO/HbR only.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (a) MNI / template 3D.

## Events

- 1453 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from column 2 (flag), described by the source README as the trigger indicating the onset of a task condition. trial_type is the raw trigger code; a single code 2 near the file start is not documented by the source.

## Known gaps

- two sites (Yale, UCL) reuse folder numbers S<nn> for different people; subject labels keep the site: 
```
## sample sub-CLS06/nirs/sub-CLS06_task-faceviewing_nirs.json
```
{
  "TaskName": "faceviewing",
  "SamplingFrequency": 12.3457,
  "NIRSChannelCount": 176,
  "NIRSSourceOptodeCount": 88,
  "NIRSDetectorOptodeCount": 88,
  "RecordingDuration": 1557.47,
  "RecordingType": "continuous"
}

```
## sample sub-CLS06/nirs/sub-CLS06_task-faceviewing_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	n/a	good
S4_D4 hbr	NIRSCWHBR	S4	D4	n/a	n/a	good
S5_D5 hbo	NIRSCWHBO	S5	D5	n/a	n/a	good
S5_D5 hbr	NIRSCWHBR	S5	D5	n/a	n/a	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	n/a	good
S6_D6 hbr	NIRSCWHBR	S6	D6	n/a	n/a	good
S7_D7 hbo	NIRSCWHBO	S7	D7	n/a	n/a	good
S7_D7 hbr	NIRSCWHBR	S7	D7	n/a	n/a	good
S8_D8 hbo	NIRSCWHBO	S8	D8	n/a	n/a	good
S8_D8 hbr	NIRSCWHBR	S8	D8	n/a	n/a	good
S9_D9 hbo	NIRSCWHBO	S9	D9	n/a	n/a	good
S9_D9 hbr	NIRSCWHBR	S9	D9	n/a	n/a	good
S10_D10 hbo	NIRSCWHBO	S10	D10	n/a	n/a	good
S10_D10 hbr	NIRSCWHBR	S10	D10	n/a	n/a	good
S11_D11 hbo	NIRSCWHBO	S11	D11	n/a	n/a	good
S11_D11 hbr	NIRSCWHBR	S11	D11	n/a	n/a	good
S12_D12 hbo	NIRSCWHBO	S12	D12	n/a	n/a	good
S12_D12 hbr	NIRSCWHBR	S12	D12	n/a	n/a	good
S13_D13 hbo	NIRSCWHBO	S13	D13	n/a	n/a	good
S13_D13 hbr	NIRSCWHBR	S13	D13	n/a	n/a	good
S14_D14 hbo	NIRSCWHBO	S14	D14	n/a	n/a	good
S14_D14 hbr	NIRSCWHBR	S14	D14	n/a	n/a	good
S15_D15 hbo	NIRSCWHBO	S15	D15	n/a	n/a	good
S15_D15 hbr	NIRSCWHBR	S15	D15	n/a	n/a	good
S16_D16 hbo	NIRSCWHBO	S16	D16	n/a	n/a	good
S16_D16 hbr	NIRSCWHBR	S16	D16	n/a	n/a	good
S17_D17 hbo	NIRSCWHBO	S17	D17	n/a	n/a	good
S17_D17 hbr	NIRSCWHBR	S17	D17	n/a	n/a	good
S18_D18 hbo	NIRSCWHBO	S18	D18	n/a	n/a	good
S18_D18 h
```
## sample sub-CLS06/nirs/sub-CLS06_task-faceviewing_events.tsv
```
onset	duration	trial_type	value
0.0	n/a	2	1.0
143.532	n/a	576	1.0
173.907	n/a	576	1.0
204.282	n/a	576	1.0
234.495	n/a	576	1.0
321.975	n/a	576	1.0
352.107	n/a	576	1.0
382.482	n/a	576	1.0
412.695	n/a	576	1.0
518.724	n/a	576	1.0
549.099	n/a	576	1.0
579.393	n/a	576	1.0
609.687	n/a	576	1.0
703.242	n/a	576	1.0
733.617	n/a	576	1.0
763.83	n/a	576	1.0
794.124	n/a	576	1.0
880.794	n/a	576	1.0
911.088	n/a	576	1.0
941.301	n/a	576	1.0
971.595	n/a	576	1.0
1050.975	n/a	576	1.0
1081.35	n/a	576	1.0
1111.563	n/a	576	1.0
1141.695	n/a	576	1.0
1232.658	n/a	576	1.0
1262.871	n/a	576	1.0
1293.165	n/a	576	1.0
1323.459	n/a	576	1.0
1425.276	n/a	576	1.0
1455.489	n/a	576	1.0
1485.702	n/a	576	1.0
1515.915	n/a	576	1.0

```
## sample sub-CLS06/nirs/sub-CLS06_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
S29	source	n/a	n/a	n/a	n/a	n/a	n/a
S30	source	n/a	n/a	n/a	n/a	n/a	n/a
S31	source	n/a	n/a	n/a	n/a	n/a	n/a
S32	source	n/a	n/a	n/a	n/a	n/a	n/a
S33	source	n/a	n/a	n/a	n/a	n/a	n/a
S34	source	n/a	n/a	n/a	n/a	n/a	n/a
S35	source	n/a	n/a	n/a	n/a	n/a	n/a
S36	source	n/a	n/a	n/a	n/a	n/a	n/a
S37	source	n/a	n/a	n/a	n/a	n/a	n/a
S38	source	n/a	n/a	n/a	n/a	n/a	n/a
S39	source	n/a	n/a	n/a	n/a	n/a	n/a
S40	source	n/a	n/a	n/a	n/a	n/a	n/a
S41	source	n/a	n/a	n/a	n/a	n/a	n/a
S42	source	n/a	n/a	n/a	n/
```
## sample sub-CLS06/nirs/sub-CLS06_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
