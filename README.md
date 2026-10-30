[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000501-blue)](https://doi.org/10.82901/nemar.nm000501)

Huashan tonal speech ECoG (Zhang et al. Sci Data 2026), BIDS ingest.
SIGNAL IS HIGH-GAMMA ENVELOPE (70-150 Hz Hilbert), not raw voltage.
Source NWB iEEG series + *_ieeg.json document the envelope derivation.
EDF stores envelope in uV; round-trip max error per file in convert_report.json.
One misnamed duplicate NWB (sub-01 ses-05 run-05) excluded; requirements.txt excluded.

## Ethics

Zhang et al. (2026), Methods (verbatim):

> The study was approved by the Huashan Hospital Institutional Review Board of Fudan University (HIRB, KY2017-437), and the conducting of research complied with all relevant ethical considerations.
>
> Participants signed their names on informed consent the day before surgery and were told that the task was only for research purposes, which could be terminated at any time during the task.

Source: Zhang H, Zhang D, Wu J, Li Y, Lu J, et al. (2026). A Fine-grained Spatiotemporal ECoG Dataset during Speech Perception in Tonal Language. Scientific Data. https://doi.org/10.1038/s41597-026-07619-z (PMC13635214)

## Electrode positions, channel names and syllable timing (fix-20261030, Oct 2026)

- **MNI positions added.** Up to version 1.0.2 only the subject-native ACPC positions were included
  (`*_electrodes.tsv` with `*_coordsystem.json`: `ACPC`, mm), and their `IntendedFor` T1 image is not part of this
  copy. The source release (ScienceDB doi:10.57760/sciencedb.27618, V5) also gives the authors' positions in MNI space
  (FreeSurfer `cvs_avg35_inMNI152`, MNI152 linear, mm). These are now included as
  `sub-<n>_ses-<m>_space-MNI152Lin_electrodes.tsv` (+ `_coordsystem.json`, `_electrodes.json`) in every session folder,
  copied from the release's `sub-<n>/ieeg/sub-<n>_space-MNI152_*` files (one table per participant, the same for all
  sessions; 128, 128, 256 and 256 contacts). The contact order and names equal the ACPC tables; the EDF label padding
  (trailing blanks) was removed from the names so that they match `channels.tsv`. The release's T1 images are not
  copied here; use the release for them.
- **Channel names keep the release's quotes.** The names are `'G1'`, `'G2'`, ... with literal single quotes, as in the
  release's EDF labels and its own `channels.tsv`/`electrodes.tsv`. They are kept so that `channels.tsv` matches the EDF
  headers; renaming would need new EDF headers (annexed files).
- **Syllable offsets are not in events.tsv.** `events.tsv` gives each syllable's onset with duration 0. The release
  keeps the syllable timing per session in NumPy files (`*_task-audio_syllable.npy`, `*_pinyin.npy`, `*_silence.npy`,
  ...), stored as pickled object arrays; reading them requires unpickling, which executes code from the file, so they
  were not converted. Proposed: a reviewed, non-executing reader (opcode-level inspection) that fills `duration` from
  the syllable offsets.
