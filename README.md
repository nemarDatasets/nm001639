[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001639-blue)](https://doi.org/10.82901/nemar.nm001639)

# A Kinematic and Electromyographic Dataset for Ergonomic Risk Assessment in Manual Material Handling

This is an EMG-only BIDS conversion of the raw forearm EMG signals in the source release. It contains 40 participants, 467 BDF EMG recordings with 8 channels per recording, sampled at 500 Hz, totalling 14.540833333 hours measured from sample counts. The recording sidecars sum to 14.540574 hours. The difference is one sampling interval (2 ms) per recording, or 0.934 seconds overall.

Events: every recording has an `events.tsv` built from the source video-based activity annotations (Lifting-Lowering, Transition, Push, Pull). No hardware trigger or marker channel exists in this dataset (TriggerChannelCount 0), so no hardware event markers are included.

## Source
Zenodo record 24949663, https://doi.org/10.5281/zenodo.24949663 (CC-BY-4.0). The conversion uses the EMG Files.zip archive only.
Study methods: https://doi.org/10.1038/s41597-026-08812-w.
The source release contains 40 participant EMG CSVs. Only EMG_CH1 through EMG_CH8 are converted, in source order, from microvolts to BDF physical microvolt values. Filtered/normalized EMG_MVC channels, demographic and anthropometric columns, wall-clock timestamps, IMU and Kinect recordings, source archives and documents are omitted. The source paper documents missing trials and a partially missing final trial; no missing samples or trials are fabricated. Additionally, 4 source trials are omitted because their timestamps are discontinuous at the expected 2 ms sampling interval; no gap is filled or silently compressed.

## Acquisition and conversion
The Mindrove armband recorded eight channels at 500 Hz on the dominant right forearm. Electrodes 7 and 8 were over brachioradialis and extensor carpi radialis longus; the other positions were distributed around the forearm without a specific muscle assignment. The paper identifies EMG_CH channels as unfiltered raw data, separate from filtered and normalized EMG_MVC channels.
No filtering, resampling, interpolation or rereferencing is applied by this conversion. BDF quantization is checked by reading every recording back. Source dates and identifying header fields are omitted; the BDF writer uses a non-source placeholder date. Source CSVs and demographics are not included. The reference and ground locations are left unspecified in the sidecars because the source metadata does not identify them.

## Labels and events
Subject labels come from the P-prefixed source filenames and remain consistent across trials. The task label materialhandling denotes the paper's lifting/lowering and cart pushing/pulling protocol. Run numbers are the source Trial Number. Events retain the source Activity strings (Lifting-Lowering, Transition, Push and Pull) and use sample-relative onset and duration. The source trial label is retained in the event column source_trial, including the documented Fatigue suffix where present. The events reflect source video-based annotations, not newly detected hardware triggers. Source timestamps are checked for monotonic 2 ms spacing within each trial and then omitted.

## Ethics
From the ethics statement of the data descriptor (https://doi.org/10.1038/s41597-026-08812-w): "The study procedures were approved by the Institutional Review Board (IRB) of Virginia Tech (IRB-24–376), and conducted in compliance with the ethical principles for research involving human subjects expressed in the Declaration of Helsinki."

## Citation
Cite the pinned dataset and its paper. Creators are listed in dataset_description.json in source order.

## License
Released under CC-BY-4.0, as declared in dataset_description.json. The LICENSE file in this dataset is the official CC-BY-4.0 text.

## File layout
```
README.md                           this file
LICENSE                             CC-BY-4.0 license text
CHANGES                             version history
dataset_description.json            BIDS dataset metadata
participants.tsv                    one row per participant (40)
participants.json                   description of participants.tsv columns
.bidsignore                         excludes .nemar/ from BIDS validation
.gitattributes                      git-annex large-file rules
.gitignore                          ignores .nemar/
.nemar/metadata.json                NEMAR platform metadata
.github/workflows/                  bids-validation.yml, pr-merge.yml, version-check.yml
sub-P1/ ... sub-P40/                one folder per participant (40 folders)
    sub-<label>_scans.tsv           scan list for the participant
    emg/                            EMG recordings for the participant
        sub-<label>_task-materialhandling_run-<N>_emg.bdf         raw EMG (BDF, 8 channels, 500 Hz)
        sub-<label>_task-materialhandling_run-<N>_emg.json        recording sidecar
        sub-<label>_task-materialhandling_run-<N>_channels.tsv    channel list (EMG_CH1-EMG_CH8)
        sub-<label>_task-materialhandling_run-<N>_events.tsv      activity annotations (onset, duration, trial_type, source_trial)
        sub-<label>_task-materialhandling_run-<N>_events.json     event column and code descriptions
derivatives/neuralreport/           NeuralReport QC output (not signal analysis)
    README.md                       QC summary
    dataset_description.json        derivative metadata
    report.html                     QC report
    summary.json                    QC metrics
```
The 467 recordings are spread across the 40 `sub-*/emg/` folders, one `_emg.bdf` per recording with its sidecars.

## Local quality checks
All retained recordings were read back and compared with the source values within BDF quantization precision. Header durations, participant identities and source trial counts were reconciled. NeuralReport summarizes metadata and recording timelines. It does not assess task decoding or signal quality across all samples.
