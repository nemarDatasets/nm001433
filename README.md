[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001433-blue)](https://doi.org/10.82901/nemar.nm001433)

# Data from: Preparatory encoding of intended movement in human motor cortex and implications for brain-computer interfaces

## What This Dataset Is

This BIDS `ieeg` derivative dataset contains preprocessed intracortical Utah-array neural features and cursor trajectories across BrainGate2 participants.

## Source & License

- **Dryad Upstream**: `10.5061/dryad.brv15dvr9` (Version `3`, https://datadryad.org/dataset/doi:10.5061/dryad.brv15dvr9) — **License: `CC0-1.0`**
- **Companion Paper**: Rigotti-Thompson et al. (2026), *Current Biology*, `doi:10.1016/j.cub.2026.07.040` (preprint `doi:10.1101/2025.09.24.678356`)

## Converted vs. Omitted Files

- **Converted**: Intracortical Utah-array neural + cursor HDF5 recordings for all `3` BrainGate2 participants (`sub-T11, sub-T16, sub-T5`) exported to BrainVision `ieeg` (`acq-sbp` / `acq-tx` / `acq-neural` + `acq-kin` `MISC` cursor trajectories, `42` neural recordings, **`7.8966` unique hours**).
- **Omitted**: Pure behavior/start cursor-only `.h5` summaries (`fig5_*_start*.h5`), duplicate neural matrix re-exports across figures, and raw `.h5` containers were omitted.

## Ethics

> This study includes data from three participants, referred to as T16, T11, and T5, who each gave informed consent and were enrolled in the BrainGate2 Neural Interface System clinical trial (ClinicalTrials.gov Identifier: NCT00912041, registered June 3, 2009). This pilot clinical trial was approved under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (Investigational Device Exemption #G090003; CAUTION: Investigational device. Limited by federal law to investigational use), as well as granted approval by the Emory University IRB (protocol #00003070), the Mass General Brigham IRB (protocol #2009P000505), the Providence VA Medical Center, and the Stanford University IRB (protocol #20804). All research was performed in accordance with relevant guidelines and protocols.
