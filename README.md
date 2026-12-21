[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001748-blue)](https://doi.org/10.82901/nemar.nm001748)

# Data from: Dissociable neural response signatures for slow amplitude and frequency modulation in human auditory cortex

Data from: Dissociable neural response signatures for slow amplitude and frequency modulation in human auditory cortex is a raw EEG dataset of passive listening to amplitude-modulated (AM) and frequency-modulated (FM) narrow-band noise (3 Hz modulation). It was collected by Henry & Obleser (2013, PLOS ONE 8(10):e78758, doi:10.1371/journal.pone.0078758) at MPI Leipzig. The original raw recordings are deposited in the Dryad Digital Repository (doi:10.5061/dryad.5922k, version 1, CC0-1.0). This BIDS release was converted from a re-hosted copy at https://huggingface.co/datasets/fabricioslv/omnimind-neuro-henry-obleser-meg-amfm (commit e3c537a55a80a9fc10edf3e60fdc80a0ebd8ee47).

Citation note: the HuggingFace mirror card lists DOI 10.1371/journal.pone.0035049, which is a typo and does not belong to this study. The article DOI is 10.1371/journal.pone.0078758, and the publication year is 2013.

Source and scope
- Original deposit: Dryad doi:10.5061/dryad.5922k (https://datadryad.org/dataset/doi:10.5061/dryad.5922k), licence CC0-1.0. The raw recordings are in HenryObleser_rawdata.zip.
- Converted input: https://huggingface.co/datasets/fabricioslv/omnimind-neuro-henry-obleser-meg-amfm/tree/e3c537a55a80a9fc10edf3e60fdc80a0ebd8ee47 (commit e3c537a55a80a9fc10edf3e60fdc80a0ebd8ee47), file HenryObleser_rawdata.zip containing 32 TMSi Refa recordings (16 participants x 2 conditions AM/FM). The mirror's licence field is CC-BY-4.0. This release is licensed CC-BY-4.0; the Dryad deposit it derives from is CC0-1.0.
- The source zip contains 67 files (32 .hdr + 32 .raw + folders). All 32 recordings were converted; no recording was omitted. HF derived_npz_parquet not used.
- Participants: sixteen participants. Original file IDs 17-31 plus 100/101 correspond to 16 individuals; files 100 FM and 101 AM are merged as sub-100. Zero-padded BIDS labels.
- Ethics: The procedure was approved of by the ethics committee of the medical faculty of the University of Leipzig and in accordance with the declaration of Helsinki. Written informed consent was obtained from all participants prior to the experiment.
- Processing: no signal preprocessing. The sidecars record SoftwareFilters as n/a. The only file under derivatives/ is the automated NeuralReport QC report (derivatives/neuralreport/), which contains no signal data.

Conversion and labels
- Input: TMSi Refa int32 interleaved, 67 channels per header (64 ExG EEG + Nase + 2 bipolar EOG + TRIGGER), 500 Hz, cnt_scale 0.0715 uV.
- Output: BrainVision binary float32 uV, 66 channels (64 EEG including Nase, plus 2 EOG: EOGH, EOGV). TRIGGER is excluded from the signal and saved as events.tsv. Sampling rate 500 Hz.
- Counts: 16 participants, 32 recordings (one per participant and task), 66 channels per recording.
- Task labels: task-am and task-fm from folder names.
- Measured recording duration: 13.135163 hours (13.1352 h).
- BIDS validation: not stated here; the CI workflow (bids-validation.yml) runs the central validator on each commit.

Directory layout
- Top level: dataset_description.json, README, CHANGES, LICENSE, participants.tsv, participants.json, .bidsignore, .gitattributes, .gitignore, .github/workflows/ (3 CI workflow files), .nemar/metadata.json (NEMAR platform metadata)
- sub-017 to sub-031 and sub-100 (16 folders), each with eeg/ containing, per task (task-am and task-fm):
  - sub-XXX_task-YY_channels.tsv
  - sub-XXX_task-YY_eeg.eeg (binary data, float32)
  - sub-XXX_task-YY_eeg.json
  - sub-XXX_task-YY_eeg.vhdr (BrainVision header)
  - sub-XXX_task-YY_eeg.vmrk (BrainVision markers)
  - sub-XXX_task-YY_events.json
  - sub-XXX_task-YY_events.tsv
  Every subject folder has the same set of 14 files (7 per task). Total: 224 files under sub-*/.
- derivatives/neuralreport/: README.md, dataset_description.json, report.html, summary.json (automated QC, not signal data).
- Total: 32 recordings (.vhdr/.vmrk/.eeg triplets).
