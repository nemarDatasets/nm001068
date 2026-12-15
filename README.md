[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001068-blue)](https://doi.org/10.82901/nemar.nm001068)

# Biomarker of Lateralization Index for Stress Calculated from Hemodynamic Responses of fNIRS for Subdividing between Eustress and Distress

Source: doi:10.21227/58s2-ma30 (CC-BY-4.0). Authors as listed by the source: SuJin Bak, Jaeyoung Shin, Jichai Jeong.
References: https://doi.org/10.3390/bios12010033

Prefrontal fNIRS (OBELAB NIRSIT Lite, 780/850 nm, 15 channels, 5 sources/7 detectors, 25 mm) from 44 participants (22 control, 22 stress by salivary alpha-amylase) during an image-target task in two counterbalanced sessions, as described in the release's Documentation.pdf and in Bak, Shin & Jeong (2022).

This BIDS-NIRS conversion holds 88 recording(s) from 44 participant label(s). Dataset type: raw.

## What the data are
- Two runs per participant: run-1 and run-2 = upstream files <group>_subject NN_1/_2.xlsx (the release's two sessions; the documentation says session 1 used triggers 1 and 11 and session 2 triggers 2 and 22).
- Raw light intensity per channel and wavelength as exported by the NIRSIT Lite analysis tool (arbitrary units). Time axis from the export's Time column, shifted to start at 0 (original first-sample time in scans.tsv).
- participants.tsv: group = upstream TwoGroup folder (control/stress); stress_subgroup = the ThreeGroup folder (control/eustress/distress) whose byte-identical file this participant appears under, n/a if not in ThreeGroup (the release's ThreeGroup files are all copies of TwoGroup files, so they are not converted twice).

## Conversion
- xlsx sheets D780/D850 converted to SNIRF; values unchanged.
- events.tsv from the Marker column (onset = time of the non-zero marker sample, duration 0, trial_type = marker value).

## Not stated by the source (left n/a, NaN or nominal)
- Source-detector identity of each channel in the export: channels are written as nominal S<k>_D<k> pairs (the documentation's Figure 2 shows the layout only as a drawing).
- Optode coordinates (NaN).
- Units of the exported intensities (arbitrary units).

## Reading the files
The SNIRF files open with mne.io.read_raw_snirf as fnirs_cw_amplitude channels; optical density works, Beer-Lambert conversion needs source-detector distances, which are not given per channel.

## Ethics
Ethics statement, verbatim from Bak, Shin & Jeong (2022) Biosensors 12(1):33, doi:10.3390/bios12010033 (PMC8773747), Institutional Review Board and Informed Consent Statements; same 44 participants (22 control, 22 stress; 11 per eustress/distress/control subgroup) and same task as the release's Documentation.pdf:

> The study was conducted according to the guidelines of the Declaration of Helsinki, and approved by the Institutional Review Board of Korea University (End-2021-0018, 3 March 2021). Informed consent was obtained from all subjects involved in the study, as described in Section 2.

## Citation and contact

SuJin Bak, Jaeyoung Shin, Jichai Jeong. "Biomarker of Lateralization Index for Stress Calculated from Hemodynamic Responses of fNIRS for Subdividing between Eustress and Distress". https://doi.org/10.21227/58s2-ma30. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matches the source IEEE DataPort record https://doi.org/10.21227/58s2-ma30, released under Creative Commons Attribution 4.0 International).
- Ethics approvals recorded in dataset_description.json: The study was conducted according to the guidelines of the Declaration of Helsinki, and approved by the Institutional Review Board of Korea University (End-2021-0018, 3 March 2021). Informed consent was obtained from all subjects involved in the study, as described in Section 2..

## At a glance

- 44 participant(s); 88 SNIRF recording(s); task(s): imagetarget; device (sidecar): OBELAB; sampling 8.138021 Hz (conversion is signal-identical; details in Conversion above).
