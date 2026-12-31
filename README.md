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

## Correction: the signal is not an envelope (version 1.0.2)

This section corrects the text above; the text above is kept as published.

The recordings hold the high-gamma band itself (voltage band-passed to 70-150 Hz, 400 Hz, common average reference). They are neither raw broadband voltage nor an amplitude envelope. The source's own `*_ieeg.json` ("Envelope of band-passed signal via Hilbert transform") and its `code/utils/Hilbert_transform.py` speak of a Hilbert envelope, and the first NEMAR versions repeated that.

Measured in all 20 recordings:

- every channel has a mean near zero (|mean|/SD at most 0.0004), and about half of its samples are negative (49.7-50.0 %);
- 94-96 % of the power lies in 70-150 Hz, with the peak at about 79-82 Hz and almost none below 20 Hz.

An amplitude envelope would be positive, with most of its power below 20 Hz. To get the high-gamma envelope, take the magnitude of the analytic signal, for example `abs(scipy.signal.hilbert(x))`. The EDF files store the signal in uV (NWB values in V x 1e6).

Reported by Julien Gadonneix; measured and written up by Bruno Aristimunha.
