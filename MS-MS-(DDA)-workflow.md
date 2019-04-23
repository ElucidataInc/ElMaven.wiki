DDA or data-dependant acquisition is a standard way of running MS/MS experiments. In every cycle, there is one MS1 full-scan to survey the metabolite intensities and identify high intensity metabolites to fragment, and a series of MS2 scans where the forementioned precursors are isolated and fragmented to collect their product ion spectra.

These fragmentation patterns depend on the structure of the metabolite and therefore differ between two ions of the same m/z. Comparing the fragmentation pattern of a metabolite to publicly available spectral libraries can help in identifying metabolites much more accurately than LC-MS experiments.

This is a step-by-step tutorial for the complete DDA workflow to help you get the best results from your MS/MS data.

## 1. Launch El-MAVEN
[Screenshot of UI]

## 2. Import settings
[Screenshot of Options dialog with Import tab open and selection box over the Options button]

Go to the _Options_ dialog and move to the _Import_ tab. These settings need to be changed at the start of the analysis before any samples are loaded. If the data was collected for different polarities, processing should be done in two different sessions. One with the "Positive Scans Only" option and another with the "Negative Scans Only" option selected from the drop-down.

Additional filters are also available to reduce the amount of data imported into El-MAVEN

## 2. Import samples
[Screenshot of mainwindow with arrow pointed at "Open"]

El-MAVEN accepts the following input formats:
- mzXML
- mzML
- CDF
- mzrollDB (MAVEN project format)

Click on the "Open" button, select all samples from an experiment and open them. If you have an mzrollDB file from MAVEN, you can import that into El-MAVEN and continue your session as well.

[Screenshot with sample widget open and 'set' column visible with cohort information]
You can see the loaded samples in the sample widget on the left. If you have the cohort information for this dataset, you can enter that information in the _Set_ column and sort your samples by cohort.

## 3. Load spectral library
[Screenshot of MSP file]

Spectral libraries are available in 
## 4. Automated peak detection
## 5. Peak curation
## 6. Export