VERDICT: FIX

# QA review: dryad_10_5061_dryad_2ngf1vj10 (Shimadzu LABNIRS csv in UCL.tar/Yale.tar -> SNIRF), snapshot fb068e7744

## Summary
Signals are copied exactly (179/179 data_exact, time_equal) and subject grouping (20 Yale + 20 UCL = 40, as in the
paper) is right. But all task triggers were dropped: the config reads the empty `mark` column, while the source
README says column 2 (`flag`) is the trigger of each condition onset. The tree has 0 events and the README states
"The fNIRS files of this release carry no event markers", which is false. Fixable by config.

## Findings

### P1-1 Event triggers lost (wrong marker column) and README claim untrue
- Evidence: source README.md lines 122-124: "Column 1 is time in seconds. Column 2 is trigger indicating the onset
  of a task condition starting. Column 3 is empty". Header row 2 = `time,flag,mark`. Checked UCL/S06 (19228 samples):
  `mark` all 0; `flag` non-zero at 33 samples (32 x one code, 1 x '2'). Yale/S06 first run (1041 samples): `mark` all
  0; `flag` non-zero at 5 samples (4 x one code, 1 x '2'). Config `table.marker_col` = "mark" -> gate events
  expected 0 / tsv 0, validator EVENTS_TSV_MISSING x179. The gate cannot detect this (0 == 0).
- Also wrong: config `known_gaps` "flag column (constant 2 in samples) not converted" and README Events line.
- Fix (config): `table.marker_col` "flag"; drop that known_gaps line; add `events_note` quoting the source column
  description. Re-run and check event counts per file (~4 per Yale run, ~32 per UCL session file, plus the
  single '2' code whose meaning is not documented: keep it, state it as undocumented).

### P2-2 Condition per run not mapped (Yale) / not derivable for UCL
- RunOrder.txt gives the condition (1..4 = mask on/off x live/static) for each of the 8 runs per S-code; Yale runs are
  separate files. Mapping would need code (run index -> condition; S12 has 6 and S23 7 Yale files, so the
  position in time order may not equal the RunOrder column). Keep as known gap (already stated), or NEEDS_CODE.

### P3-3 Subject labels leS<nn>/CLS<nn>
- Produced by `subject_regex` "^(?:Ya|U)((?:le|CL)/S\d+)/" (captures the tail of the site name). Not a privacy issue
  and documented in README, but unintuitive. Suggest a label map (e.g. yale06/ucl06) if the Labeler allows it.

### P3-4 MNI channel positions not carried
- Per-subject MNI.txt (channel, not optode, MNI coordinates) exist; correctly not invented into optodes.tsv and
  stated as a gap. Could be added later as a channel-position derivative; no action needed for this release.

## Checks performed
- Packet, gate report, config, conversion_report aggregates (179 ok, subject rule bids for all).
- Source README.md (column definitions, site layout, conditions), RunOrder.txt, FileList.txt.
- Tar listings: UCL.tar also contains a full Yale/ copy; the 179 Yale members in both tars have identical sizes, so
  converting one copy is fine (no duplicates in tree: 20 UCL single files + 159 Yale runs = 179).
- Read UCL/S06 and Yale/S06 first csv: columns, flag/mark value counts (above).
- dataset_description: CC0-1.0, authors and paper DOI match source; README paper quotes labelled as paper text.
- Privacy: filenames carry acquisition date-times (not used in BIDS names; privacy report 0 findings).

## Not covered
- h5py open of output SNIRF; Hb unit (source states none, kept unknown — correct); MNE load (coordinator).

## NEEDS_CODE
- Optional: run -> condition mapping from RunOrder.txt into trial_type or acq.

## PROPOSED_CONFIG
```json
{
 "reader": "table",
 "include_regex": "(?:Yale|UCL)\\.tar!(?:Yale|UCL)/S\\d+/[^/]*S\\d+U?_+\\d{8}_\\d{6}\\.csv$",
 "exclude_regex": "/\\._",
 "table": {
  "kind": "csv",
  "sep": ",",
  "skiprows": 1,
  "header": true,
  "time_col": "time",
  "time_scale": 1,
  "columns": "^(OxyHb|DeoxyHb|TotalHb)$",
  "kind_map": {"HbO": "^OxyHb$", "HbR": "^DeoxyHb$", "HbT": "^TotalHb$"},
  "marker_col": "flag"
 },
 "subject_regex": "^(?:Ya|U)((?:le|CL)/S\\d+)/",
 "task": "faceviewing",
 "table_note": "Shimadzu LABNIRS csv exports: row 1 'CH<k>' labels, row 2 'time,flag,mark' then OxyHb/DeoxyHb/TotalHb per channel in channel order (128 or 134 channels at Yale, 88 at UCL); time in s; per the source README column 2 (flag) is the trigger of a task-condition onset and column 3 (mark) is empty.",
 "events_note": "Events come from column 2 (flag), described by the source README as the trigger indicating the onset of a task condition. trial_type is the raw trigger code; a single code 2 near the file start is not documented by the source.",
 "known_gaps": [
  "two sites (Yale, UCL) reuse folder numbers S<nn> for different people; subject labels keep the site: leS<nn> = Yale/S<nn>, CLS<nn> = UCL/S<nn> (rename in the converted tree if preferred)",
  "channel k is the k-th OxyHb/DeoxyHb/TotalHb triplet (header CH<k>); no source/detector pairs in the table, MNI channel positions (MNI.txt) not converted",
  "Hb unit not stated in the files or README",
  "four conditions (live/static face x mask on/off) are separate runs in time order at Yale and one continuous file at UCL; the condition of each run is in RunOrder.txt (not mapped), so task is one label with run numbers; Yale S12 and S23 have fewer than 8 run files",
  "column 3 (mark) is empty in the source and is not converted"
 ]
}
```
