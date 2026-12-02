[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000751-blue)](https://doi.org/10.82901/nemar.nm000751)

# Feasibility of utilizing a functional near-infrared spectroscopy to measure cognitive load of paramedicine students undertaking high-acuity clinical simulations in Australia: a case report

Source: https://doi.org/10.7910/DVN/WL9HPY (Harvard Dataverse, Version 1.0, CC0-1.0). Authors as listed by the source: Jason Betson, Erich Christian Fein, David Long, Peter Horrocks.
References: https://doi.org/10.7910/DVN/WL9HPY (source dataset v1.0); https://doi.org/10.3352/jeehp.2024.21.38 (associated article)

Prefrontal fNIRS (Artinis PortaLite MKII, 3 channels over the right prefrontal cortex) recorded while eight final-year paramedicine students each completed two high-acuity clinical simulation scenarios (case study, Betson et al. 2024).

This BIDS-NIRS conversion holds 16 recording(s) from 8 participant label(s). Dataset type: derivative.

## What the data are
- 8 participants (source codes PO1-PO8 -> sub-01..sub-08, participants.tsv source_code); two sessions: ses-scenario1 and ses-scenario2 (sheets S1 and S2).
- Per file: O2Hb and HHb for the three channels Rx1-Tx1, Rx1-Tx2, Rx1-Tx3 (6 channels), 10 Hz, continuous. This deposit contains research fNIRS recording signals only; Supplement 1 (OSCE grading template) and clinical performance or assessment scores are not included.
- Values are Oxysoft concentration changes; the paper reports O2Hb in micromolar (Table 1). The SNIRF dataUnit is left empty.
- In several recordings the release's O2Hb column is shorter than its HHb column (for example PO1 scenario 1, and the scenario 2 O2Hb sheet ends at the same spreadsheet row for several participants). The missing O2Hb tail is written as NaN, never as a value; scans.tsv gives o2hb_samples_in_source and hhb_samples_in_source for every file.

## What was changed in conversion
- Spreadsheet columns converted to SNIRF; values unchanged.
- Time axis built from the 10 Hz rate in the export header; O2Hb samples missing at the end of a recording (shorter O2Hb column) written as NaN.
- Export header fields (Windows file paths, export and measurement dates and times) not copied.

## Not stated by the source (left n/a, NaN or nominal)
- Optode positions (NaN); the paper places the sensor about 2 cm above the right eyebrow with inter-optode distances of 29, 35 and 41 mm but does not map them to Tx1-Tx3.
- Event markers (the export holds none), so no events.tsv.
- Why some O2Hb columns end before the HHb columns.
- The paper states a 100 Hz sample rate; the release's export header states 10 Hz, which is used here.

## Reading the files
The SNIRF files open with mne.io.read_raw_snirf as hbo/hbr channels. Per-transmitter wavelengths from the export header are in channels.tsv (tx_wavelengths_nm); probe/wavelengths holds Tx1's pair.

## Ethics
Ethics statement, verbatim from Betson et al. 2024, J Educ Eval Health Prof 21:38 (doi:10.3352/jeehp.2024.21.38; Europe PMC PMC11717433), Methods, Ethics statement; the paper cites this record as its data:

> Ethical approval was granted by the University of Southern Queensland’s Human Research Ethics Committee (HREC) on 26 August 2021 (reference number: H21REA158). Administrative review and ethics ratification were sought from the Australian Catholic University HREC and approved on 10 September 2021 (reference number: 2021-204R).

## Citation and contact

Jason Betson, Erich Christian Fein, David Long, Peter Horrocks. "Feasibility of utilizing a functional near-infrared spectroscopy to measure cognitive load of paramedicine students undertaking high-acuity clinical simulations in Australia: a case report". https://doi.org/10.7910/DVN/WL9HPY. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC0-1.0, confirmed on the source Harvard Dataverse v1.0 record (https://doi.org/10.7910/DVN/WL9HPY).
- Ethics approvals recorded in dataset_description.json: Ethical approval was granted by the University of Southern Queensland’s Human Research Ethics Committee (HREC) on 26 August 2021 (reference number: H21REA158). Administrative review and ethics ratification were sought from the Australian Catholic University HREC and approved on 10 September 2021 (reference number: 2021-204R).

## At a glance

- 8 participant(s); 16 SNIRF recording(s); task(s): highacuitysimulation; device (sidecar): Artinis Medical Systems; sampling 10.0 Hz (conversion is signal-identical; details in What was changed in conversion above).
