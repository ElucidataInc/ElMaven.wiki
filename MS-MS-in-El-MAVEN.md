# MS/MS Support in El-MAVEN

Tandem mass spectrometry or MS/MS is an important technique in analytical Mass spectrometry. Processing MS/MS data for a large batch of samples can be a time-consuming task. While MAVEN could handle , we have added some more functionalities t

Data acquired using the following methods are currently supported in El-MAVEN: Multiple Reaction Monitoring, Parallel Reaction Monitoring (or Full-Scan MS2) and Data Dependant MS2

## Feature additions

- Text search option using precursor and product m/z
- Targeted Peak Picking for MS/MS
- Manual annotation of SRM transition

## Validation

In order to ensure correct reading and processing of MS2 sample files in El-MAVEN, MS spectra and chromatograms from El-MAVEN were validated using Skyline by ProteoWizard. 

### Mass spectra validation

Dataset: Full-scan MS2 sample file

| Fragment | Skyline | ElMaven |
| -------- | ------- | ------- |
| 295.23/160.841 RT=1.48min | ![image](https://user-images.githubusercontent.com/28925846/33997997-3e5cff16-e10c-11e7-9a11-fffb29d308c7.png) | ![image](https://user-images.githubusercontent.com/28925846/33997946-19b742d4-e10c-11e7-89d0-0f1457f7d607.png) |
| 327.80/59.013 | ![image](https://user-images.githubusercontent.com/28925846/33998536-c6884156-e10d-11e7-9dc6-699689b8ceae.png) | ![image](https://user-images.githubusercontent.com/28925846/33998448-83880c2e-e10d-11e7-8fb1-35453cfa25b8.png) |
| 303.230/301.215 | ![image](https://user-images.githubusercontent.com/28925846/33998826-c0affd4a-e10e-11e7-9b2e-e7c50fb584e5.png) |  |
