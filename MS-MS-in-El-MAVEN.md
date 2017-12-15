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
| 303.230/301.215 | ![image](https://user-images.githubusercontent.com/28925846/33998826-c0affd4a-e10e-11e7-9b2e-e7c50fb584e5.png) | ![image](https://user-images.githubusercontent.com/28925846/34026198-5ddedc60-e17a-11e7-986c-8b11bae67d0e.png) |
| 335.22/306.180 | ![image](https://user-images.githubusercontent.com/28925846/34026249-a0b1122e-e17a-11e7-9e2f-e3ddb91dd105.png)
 | ![image](https://user-images.githubusercontent.com/28925846/34026258-ba1c5f34-e17a-11e7-8d1d-fb15757f7e22.png) |
| 325.2/326.752 | ![image](https://user-images.githubusercontent.com/28925846/34026308-17c8764a-e17b-11e7-83f8-2ae487303495.png) | ![image](https://user-images.githubusercontent.com/28925846/34026333-410acdaa-e17b-11e7-97ca-37fc085d6b29.png) |

### Chromatogram validation

Dataset 1: Multiple Reaction Monitoring

| Fragment | Skyline | El-MAVEN |
| --- | --- | --- |
| #1 | ![image](https://user-images.githubusercontent.com/28925846/34026566-04b5905e-e17d-11e7-8854-b5f2345b978b.png) | ![image](https://user-images.githubusercontent.com/28925846/34026585-2695c61c-e17d-11e7-8148-f69fa1188b70.png) |
| #2 | ![image](https://user-images.githubusercontent.com/28925846/34026636-64d930bc-e17d-11e7-9d1d-0463f3ef5d1c.png) | ![image](https://user-images.githubusercontent.com/28925846/34026706-e05ff31a-e17d-11e7-82a4-a1a38975ade9.png) |
| #3 | ![image](https://user-images.githubusercontent.com/28925846/34026771-5163fa7a-e17e-11e7-8758-249ac655a2ca.png) | ![image](https://user-images.githubusercontent.com/28925846/34026798-80c378ae-e17e-11e7-8cc6-dda734fb8450.png) |
| #4 | ![image](https://user-images.githubusercontent.com/28925846/34027124-a3937dfa-e180-11e7-9305-66e745cf8a4c.png) | ![image](https://user-images.githubusercontent.com/28925846/34027145-bd4777ec-e180-11e7-9649-1bc7e7a0083e.png) |

Multiple Transition cases: The same precursor/product pairs can be tracked in multiple runs, for example, in cases where two metabolites have common fragments like Pyruvate 89/89 and Lactate 89/89. El-MAVEN lists these runs separately in the SRM List widget. Following are some cases:

| Fragment | Skyline | El-MAVEN | Comments |
| --- | --- | --- | --- |
| Lactate Fragment #1 | ![image](https://user-images.githubusercontent.com/28925846/34027923-f9d6c226-e185-11e7-9ca1-bb241b8c079f.png) | Compound widget: ![image](https://user-images.githubusercontent.com/28925846/34028052-ac93a366-e186-11e7-850d-fce823b64e8d.png) Both runs for this fragment have been annotated as Lactate in the SRM widget. Transition 1: ![image](https://user-images.githubusercontent.com/28925846/34028052-ac93a366-e186-11e7-850d-fce823b64e8d.png) Transition 2: ![image](https://user-images.githubusercontent.com/28925846/34028747-fcee2f76-e18a-11e7-9caf-7cc77298878e.png) | Skyline EIC matches Transition 2 from the SRM widget in El-MAVEN |
| Pyruvate Fragment #1 | EIC is same as that of Lactate for this fragment. Different peak is selected according to the expected retention time. ![image](https://user-images.githubusercontent.com/28925846/34028898-9e0be984-e18b-11e7-91f4-88a9f4e63328.png) | Compound widget: ![image](https://user-images.githubusercontent.com/28925846/34028915-b8386792-e18b-11e7-911d-1db06924d657.png) 
Zoomed in: ![image](https://user-images.githubusercontent.com/28925846/34029277-abdb2ed8-e18d-11e7-91e4-ee86c4767dcb.png) SRM widget: No transitions mapped to Pyruvate | Unable to find record of another transition in Skyline. The choppy peaks in El-MAVEN are due to merging of the two transitions annotated as Lactate |

