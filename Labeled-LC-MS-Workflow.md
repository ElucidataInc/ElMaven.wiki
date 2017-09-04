This is a tutorial for processing Labeled LC/MS data files through ElMaven.

#### Content

- [Pre-processing](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#pre-processing)
- [Launch ElMaven](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#launch-elmaven)
- [Adjust Global Settings](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#set-global-settings)
- [Load Samples](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#load-samples)
- [Load Compound Database](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#load-compound-database)
- [Mark Blanks](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#mark-blanks)
- [Alignment](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#alignment)
- [Peak Grouping](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#peak-grouping)
- [Baseline](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#baseline)
- [Mass Spectra](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#mass-spectra)
- [Isotopes Detection](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#isotope-detection)
- [Peak Detection](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#peak-detection)
- [Peak Curation](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#peak-curation)
- [Guidelines for Peak Picking](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#guidelines-for-peak-picking)
- [Export options](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LC-MS-Workflow#export-options)

### Pre-processing

msConvert is a command-line/ GUI tool that is used to convert between various mass spectroscopy data formats, developed and maintained by proteoWizard. Raw data files obtained from mass spectrometers need to be converted to certain acceptable formats before processing in ElMaven.

**Input**

msConvert supports the following formats:

- .mzXML
- .mzML
- .RAW Thermofisher
- .RAW Walters
- .d Agilent
- .wiff format ABSciex

The settings used for msConvert as a GUI tool are captured in the following screenshots:
![](https://user-images.githubusercontent.com/31105033/29806555-76a41a08-8c7f-11e7-8801-24a47a992118.png)

NOTE: Zlib compression is enabled by default in msConvert. ElMAVEN in its current form does not support Zlib compression. It is important to uncheck "Use Zlib compression" box.

**Output**

msConvert can convert to an array of different formats but ElMaven primarily uses .mzXML and .mzML formats.


### Launch ElMaven

Once sample files are ready for processing, launch ElMaven.
![](https://user-images.githubusercontent.com/31105033/29807145-1c7de60a-8c82-11e7-86c1-f53d8c6f308c.JPG)


### Adjust Global Settings

Global Settings can be changed from the _Options_ dialog ![](https://user-images.githubusercontent.com/28925846/29875919-f56a4454-8db8-11e7-8173-f5e587bbf76d.png). There are 9 tabs in the dialog. Each of these tabs has parameters related to a different module in ElMaven. For example, 
a tab for Instrumentation details, a tab for file import settings, et cetera.
![](https://user-images.githubusercontent.com/31105033/29807196-5be60dd6-8c82-11e7-8280-dd0071ddc5e8.JPG)

The user has an option to set _Ionization_ mode to _Positive, Negative or Neutral_ from the top left part of the screen:
![](https://user-images.githubusercontent.com/31105033/29995851-c1ff44c0-9010-11e7-9aff-67a66a257a91.png)

The _[m/z]_ option scans the groups to find any specific m/z value and plot its corresponding EIC. The _+/-_ option to its right is to specify the expected mass resolution error in parts per million (ppm).  
![](https://user-images.githubusercontent.com/31105033/29995850-c1fedb20-9010-11e7-90cf-e3b7ee65b519.png) 

To know more about the functionality of different tabs and their settings, user can see the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Different-widgets-in-El-Maven-and-their-uses). Please be sure to set the desired settings before processing an input file.


### Load Samples

User can go to File in the Menu, click on _Load Samples|Projects|Peaks_ option in the File menu. Then navigate to the folder containing the sample data, select all .mzXML or .mzml files and click Open. A loading bar displays the progress at the bottom.
![](https://user-images.githubusercontent.com/31105033/29779454-3b31519c-8c30-11e7-9a5f-4f2c35380c4a.JPG)

When the samples have loaded, user should see a sample panel on the left side. If it is not displayed automatically, click on the _Show Samples Widget_ button ![](https://user-images.githubusercontent.com/28925846/29509592-61a2d91e-8676-11e7-9873-5423566f0dce.png) on the toolbar. ElMaven automatically assigns a color to every sample. User can select/deselect any sample by clicking the checkbox on the left of the sample name.
![](https://user-images.githubusercontent.com/31105033/29779455-3b3d85c0-8c30-11e7-89ef-027a7b36bf32.png)


### Compound Database

User can click on _Compounds_ option in the leftmost menu, navigate to the folder containing the standard database file, select the appropriate .csv or .tab file and click _Open_.
![](https://user-images.githubusercontent.com/31105033/29807262-b271e616-8c82-11e7-9136-43020c18a2fa.JPG)

This is a sample Compound Database:
![](https://user-images.githubusercontent.com/31105033/29910126-4dbadbd6-8e46-11e7-9435-6ddeb696516d.PNG)
It lists all metabolite names, chemical formula, HMDB ID, and the class/category of compounds they belong to (if known).

**Marking Blanks**

The user can mark the blanks by selecting the blank samples from the list in sample space, and clicking on the _Mark the Blanks_ icon ![](https://user-images.githubusercontent.com/28925846/29875383-8020ef3c-8db7-11e7-8b15-5dc275ead6c6.png) in Samples menu.
![](https://user-images.githubusercontent.com/31105033/29875739-667383f6-8d8a-11e7-9dc7-763864e629eb.png)

Multiple blanks can be marked together. The blanks will appear black as shown in the image below:
![](https://user-images.githubusercontent.com/31105033/29875534-dadc4bc0-8d89-11e7-83b0-c02e2dbb5a74.JPG)


### Alignment

Prolonged use of the LC column can lead to a drift in retention time across samples. Alignment shifts the peak Rts in every sample to correct for this drift and brings the peaks closer to median Rt of the group.

![](https://user-images.githubusercontent.com/31105033/29965245-892e5e74-8f2a-11e7-888c-5f2e1ebe5de0.PNG)

In the above image, EIC for a UTP group is displayed. If the samples were aligned, all peaks would lie at the same RT. Since this is not the case the samples need to be aligned.

_Alignment visualization_ ![](https://user-images.githubusercontent.com/28925846/29519321-9d41d366-869a-11e7-8b66-858af8c2a42a.png) can be used to judge the extent of deviation from median RT.
![](https://user-images.githubusercontent.com/31105033/29817378-4ab73876-8ca7-11e7-9ccc-51cddf7675d9.JPG)

In the above visualization, each box represents a peak from the selected group at its current RT. Samples are said to be perfectly aligned when all peak boxes lie on the same vertical axis. The peaks are considerably scattered in the above image and therefore the samples should be aligned for better grouping of peaks. 

**Perform Alignment**

Alignment settings can be adjusted using the Align button ![](https://user-images.githubusercontent.com/28925846/29511344-9741e6cc-867c-11e7-8c85-e8a4cee544f6.png). This example was aligned with _Loess fit_ algorithm with default parameters.
![](https://user-images.githubusercontent.com/31105033/29779459-3b64d6fc-8c30-11e7-86d8-41892a011795.png)

Post-alignment the peaks in the group should appear closer to the median Rt of the group.
![](https://user-images.githubusercontent.com/31105033/29779462-3b772a64-8c30-11e7-9113-a7682f42d9b2.png)

![](https://user-images.githubusercontent.com/31105033/29817379-4ab90a70-8ca7-11e7-987c-53990b5e265d.JPG)

Pre-alignment, the peaks were considerably scattered while the aligned peaks lie nearly on the same axis. User can run alignment again with different parameters if required (or with a different algorithm). Further details on Alignment settings are available on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#7-alignments).


### Peak Grouping

Peak grouping is an integral part of the ElMaven workflow that categorizes all detected peaks into groups on the basis of certain user-controlled parameters. A group score is calculated for every peak during the process. The formula for this score takes into account the difference in Rt and intensities between peaks (smaller difference leads to a better score) and any existing overlap between them (higher extent of overlap leads to better score). All three parameters have certain weights attached to them that can be controlled by the user. The formula for the score is shown in the image. More details on it can be found on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI).

![](https://user-images.githubusercontent.com/21240516/28222428-181bd7ea-68e5-11e7-875a-e77318a978c0.png)
![](https://user-images.githubusercontent.com/21240516/28222406-0183c6d2-68e5-11e7-8e29-514f434491f4.png)

The above image shows two groups in the EIC window. The highlighted (solid circles) peaks belong to group A, the peaks to its left with empty circles belong to another group B. The short peaks in group A that are close to the baseline and peaks in group B come from the same samples. Additionally, the high intensity peaks of group A have a similar peak shape to group B peaks. These peaks might have been wrongly classified into separate groups because of the difference in Rt range of the two sets of peaks. The weights attached to difference in Rt and intensities, and extent of overlap can be adjusted for better grouping.

Grouping parameters can be changed from the Options dialog ![](https://user-images.githubusercontent.com/28925846/29875919-f56a4454-8db8-11e7-8173-f5e587bbf76d.png)

![](https://user-images.githubusercontent.com/21240516/28223059-845df24c-68e7-11e7-936d-93aa680fa9e0.png)
![](https://user-images.githubusercontent.com/31105033/29993855-45d7183a-8fe0-11e7-9f7d-37e51277e261.PNG)

Giving less priority to difference in RTs and intensities results in the two groups being merged into a single group while the peaks that lay close to the baseline are no longer classified as valid peaks.


### Baseline

When measuring a number of peaks, it is often more effective to subtract an estimated baseline from the data. This baseline should be set where ideally no peaks occur. Although sometimes the program sets a particular baseline such that one or more peaks occur below that baseline value. In the following image, the dashed line represents each baseline:
![](https://user-images.githubusercontent.com/31105033/29868874-4e8121fe-8d9e-11e7-90fa-c8ba833c09bf.JPG)

The corresponding peaks are indicated with solid circles
![](https://user-images.githubusercontent.com/31105033/29868877-4eaa67bc-8d9e-11e7-9128-a5265aef2c0f.JPG)

The baseline correction can be done in the _Peak Detection_ tab by clicking on _Options_ button
![](https://user-images.githubusercontent.com/31105033/29868873-4e57ef1e-8d9e-11e7-9d15-6b7d0a999da5.JPG)

Further details on settings can be accessed [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#peak-detection).


### Mass Spectra

Mass Spectra Widget ![](https://user-images.githubusercontent.com/28925846/29878828-26c4c8c8-8dc1-11e7-8ff6-f0962ce07bb4.png) displays each peak, its mass, and intensity for a scan. As the widget shows all detected masses in a scan, the ppm window for the EIC and consequently grouping can be adjusted accordingly. This feature is especially useful for MS/MS data and isotopic detection. 
![](https://user-images.githubusercontent.com/28925846/29877841-5dc3e7a8-8dbe-11e7-804c-a897c15fe763.JPG)


### Isotope Detection

The _Peaks_ dialog ![](https://user-images.githubusercontent.com/28925846/29552508-527c771e-8735-11e7-93a9-1b37029eb072.png) can be used to detect labeled peaks along with the unlabeled ones in the Peaks Table.
![](https://user-images.githubusercontent.com/31105033/29967885-7d866498-8f36-11e7-9424-4ba4a27ffd9c.PNG)

On opening the _Feature Detection Selection_ tab, the _Report Isotopic Peaks_ box must be checked. Clicking on the _Isotope Detection Options_ gives the following window. Alternately, these settings can also be accessed from the _Options_ dialog.
![](https://user-images.githubusercontent.com/31105033/29968316-b93262e2-8f38-11e7-9be9-366b2f1b75a1.PNG)

- _Bookmarks, peak detection, file export_- To select the labeled atoms that should be used in bookmarking, peak detection and export. D2: Deuterium, C13: Labeled carbon, N15: Labeled nitrogen, S34: Labeled sulphur.

- _Isotopic barplot_- To select the labeled atoms that should be displayed in the isotopic barplot. D2: Deuterium, C13: Labeled carbon, N15: Labeled nitrogen, S34: Labeled sulphur.

- _Isotopic widget_- To select the labeled atoms that should be displayed in the isotopic widget. D2: Deuterium, C13: Labeled carbon, N15: Labeled nitrogen, S34: Labeled sulphur.

- _Number of M+n isotopes_- To set the maximum number of labeled atoms per ion in the experiment. 

- _Abundance Threshold_- To set the minimum threshold for isotopic abundance. Isotopic abundance is the ratio of intensity of isotopic peak over the parent peak.

**Filter Isotopic Peaks based on these criteria**
- _Minimum Isotope-Parent Correlation_- To set the minimum threshold for isotope-parent peak correlation. This correlation is a measure of how often they appear together.

- _Isotope is within [X] scans of parent_- To set the maximum scan difference between isotopic and parent peaks. This is a measure of how closely they appear together on the RT scale. 

- _Maximum % Error to Natural Abundance_- To set the maximum natural abundance error expected. Natural abundance of an isotope is the expected ratio of amount of isotope over the amount of parent molecule in nature. Error is the difference between observed and natural abundance as a fraction of natural abundance.

- _Correct for Natural C13 Isotope Abundance_- The box should be checked to correct for natural C13 abundance.

In the image below, Peak Table 3 has a drop down button with metabolites that shows all labeled isotopologues of that particular metabolite.
![](https://user-images.githubusercontent.com/31105033/30014680-38dd3c5e-916b-11e7-9988-87e43249fdd5.PNG)
![](https://user-images.githubusercontent.com/31105033/30014681-38e34374-916b-11e7-9db2-62d6d7dffda5.PNG)
![](https://user-images.githubusercontent.com/31105033/30014679-38dbfb5a-916b-11e7-9729-a002b5c40f49.PNG)

**Show Isotope Plots**

This icon ![](https://user-images.githubusercontent.com/28925846/29777561-2339944c-8c2a-11e7-93b2-57a3c20e7f8d.png) on top displays the isotope plots for a group. The red colored bar plot for UTP group is shown below. Each bar in the plot represents the relative percentage of different isotopic species for the selected group in a sample.
![](https://user-images.githubusercontent.com/31105033/29994683-ec601960-8ff2-11e7-8433-f5c709c893aa.PNG)

### Peak Detection

Peak detection algorithm pulls the EICs, detects peaks, and performs grouping and filtering based on parameters controlled by the user. The algorithm groups identical peaks across samples and calculates the quality score by a machine learning algorithm. Clicking the _Peaks_ icon ![](https://user-images.githubusercontent.com/28925846/29552508-527c771e-8735-11e7-93a9-1b37029eb072.png) on the top opens the settings dialog.

![](https://user-images.githubusercontent.com/31105033/29779463-3b8a4c0c-8c30-11e7-8e1a-9889f5af305e.png)

_Feature Detection Selection_ tab has two search modes: _Automated Search_ and _Compound Database Search_. To perform peak detection with a reference file, the checkbox for database search should be checked. See image above for reference. Finally, click on _‘Find Peaks’_.
![](https://user-images.githubusercontent.com/31105033/29779464-3b8b3de2-8c30-11e7-8da8-b358867413d3.png)

This will display the extracted ion chromatogram (EIC) with peaks marked by empty circles and a table at the bottom with observed mass/charge (m/z) values, number of peaks, annotations, etc., for different m/z-retention time pairs present across samples.
![](https://user-images.githubusercontent.com/31105033/29779466-3bb4d2d8-8c30-11e7-9c4c-9015d977d8c4.png)

The _EIC Processing and Filtering_ tab gives settings like _Minimum Signal/Noise Ratio_ to adjust the quality of peaks.
![](https://user-images.githubusercontent.com/31105033/29968318-b934278a-8f38-11e7-863a-3ad5dad4b3b0.PNG)

For more details on Peak Detection settings, read this [Widgets page](https://user-images.githubusercontent.com/31105033/29779465-3b9a6c18-8c30-11e7-84a4-4bc33f6cd006.png).


### Peak Curation

Generally there are two broad workflows to curate peaks in ElMaven:
- Manual Peak Curation using Compound DB widget
- Automated Peak Curation

Although, for labeled data Automatic Peak Curation is not meaningful because it will not curate any labeled groups.

**Manual Peak Curation using Compound DB widget**

To use manual curation using the compound DB widget, the user has to iterate over all the compounds in the compound DB on the extreme left of the window, as highlighted in the image below.
![](https://user-images.githubusercontent.com/31105033/30029163-b37781ec-91a5-11e7-942f-2912c8974ce2.PNG)
![](https://user-images.githubusercontent.com/31105033/30029164-b378f8ec-91a5-11e7-9b19-890fb2262f8f.PNG)

Once on a compound, ElMaven shows the highest ranked group for that m/z. The user can now choose a group or reject it. There are two ways to do this.

In the first workflow, the user needs to double click on the peak group of his choice. This will get the Rt line to the median of the group and also add the metabolite to the bookmarks table (as shown in the image below). User can read more about the bookmarks table [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#5-eic-window).
![](https://user-images.githubusercontent.com/31105033/30028325-411b8f42-91a2-11e7-8b9d-7595821b631c.PNG)
![](https://user-images.githubusercontent.com/31105033/30028324-411aa870-91a2-11e7-8914-0651acf34042.PNG)

When the user selects the first group she would be asked if she would like to auto-save the state of the application. This feature allows the user to go back to his curated peaks if she so wishes in future.
![](https://user-images.githubusercontent.com/31105033/30028322-411873e8-91a2-11e7-8ea2-699abc17a7cc.PNG)

The user can then use dropdown arrow on bookmarked group to mark all its isotopologues as good or bad.
![](https://user-images.githubusercontent.com/31105033/30028324-411aa870-91a2-11e7-8914-0651acf34042.PNG)

After marking all the groups for a compound, the user can scroll down to the next compound and decide on the basis of shown EIC if the group should be marked for curation.
![](https://user-images.githubusercontent.com/31105033/30028831-41b19d32-91a4-11e7-9b88-dfead9da817f.PNG)

Double clicking on any peak(solid coloured circle) moves the Rt line along the group. And the group moves to the bookmark table.
![](https://user-images.githubusercontent.com/31105033/30028830-41ae60e0-91a4-11e7-8eca-f0f0e1d8efed.PNG)

Qualifying peaks as good or bad is explained in the next section.



### Guidelines for Peak Picking

1. Peak’s width and shape are two very crucial things to look at while classifying a peak as good or bad. Peak’s shape should have a Gaussian distribution and width should not be spread across a wide range of RT.
![](https://user-images.githubusercontent.com/31105033/29779465-3b9a6c18-8c30-11e7-84a4-4bc33f6cd006.png)

2. Peak Intensities for a group are plotted as bar plots for all the samples. These bar plots have heights relative to the other samples.Thus, for a good peak the intensities should be high.
![](https://user-images.githubusercontent.com/31105033/29779466-3bb4d2d8-8c30-11e7-9c4c-9015d977d8c4.png)
         
3. Intensity Barplot heights should be higher for all the samples than Blank samples. We use intensities of Blank samples to set our group baseline. Blank intensities are used to calibrate intensity values across zero concentration.

4. A good peak should have standards with varying intensity in a particular fashion (increasing or decreasing).

5. Quality Control (QC) samples give us information about the quality of the data, i.e., it assesses reproducibility and software performance. Samples whose intensities and concentrations are already known are used as QCs to determine if the instrument are working as expected. Values (and scales) can be calibrated using QCs.

6. If peak groups of a particular metabolite are separated apart (Not aligned well) then we should use stringent alignment parameters to overcome this problem.

7. For a particular metabolite, let’s say if it has n number of groups, then the group which is much closer to the above guidelines should be selected as good peak. Multiple groups can also be selected in case of ambiguity (if Rt information is not provided).

**A good peak would look similar to the following peaks:**

![](https://user-images.githubusercontent.com/31105033/30014996-7bc8695c-916c-11e7-8a1c-a7a314370acd.PNG)
![](https://user-images.githubusercontent.com/31105033/29805584-1e258524-8c7a-11e7-836f-11634cd61287.JPG)

- Gaussian shape
- Perfect grouping, narrow Rt
- Good sample intensities
- Low blank intensities
- QCs look good
- An observable trend in intensity bars of standards, as well as samples. 

## Some examples of bad peaks are given below:

1. The peaks do not have a Gaussian shape. Low intensity peaks are not grouping well. QC intensities (10^4) are too high wrt the low sample intensities (10^2), which are very close to the noise level.
![](https://user-images.githubusercontent.com/31105033/29805581-1e146f0a-8c7a-11e7-961e-a86fd2b2a0a5.JPG)

2. The peaks have a good Gaussian shape. But the blank intensity bars are high. All the sample intensity bars are shorter or roughly equal to the blank intensities, implying the peaks are most likely noise.
![](https://user-images.githubusercontent.com/31105033/29805582-1e14bd5c-8c7a-11e7-8970-2323f0bd8340.JPG)

3. The intensity levels are high. The blank intensities are lower. However, the peaks are spread over a long range of RTs, have poor grouping, and have forward trailing peak. If the signal to noise ratio was improved, this peak would probably not be detected.
![](https://user-images.githubusercontent.com/31105033/29805579-1e133ee6-8c7a-11e7-975c-8f336a05b7ec.JPG)

4. In the following image, many sample intensities are missing from the intensities bar plots. Peaks do not have a Gaussian shape, nor good grouping. These peaks are probably noise which have been wrongly annotated. The blank intensities are high as well.
![](https://user-images.githubusercontent.com/31105033/29966694-a9e26f06-8f30-11e7-8487-e6c1676dc551.PNG)

5. This is a noisy group. There are no discrete peaks visible in the image. The X-axis is crowded with noise. The peak shape is sharp, triangular, or line-like; not Gaussian. The intensity levels are high, but so are noise levels.
![](https://user-images.githubusercontent.com/31105033/29805580-1e13fdd6-8c7a-11e7-9e56-08574b5f7290.JPG)
Another example of a noisy peak:
![](https://user-images.githubusercontent.com/31105033/29805824-804ed1fa-8c7b-11e7-8ea2-a6d0894044cf.JPG)                                                                

6. The peaks don’t have a Gaussian shape, and are also noisy. The intensity values are very low.
![](https://user-images.githubusercontent.com/31105033/29966961-dbed889a-8f31-11e7-95b6-549410932cf1.PNG)

7. For low intensity groups like this, the peak characteristics can be determined by zooming in.
![](https://user-images.githubusercontent.com/31105033/29805586-1e2a11ca-8c7a-11e7-8688-accd599b052e.JPG)
The mouse can be used to select the area of the peak as shown below
![](https://user-images.githubusercontent.com/31105033/29805587-1e2cca8c-8c7a-11e7-936c-c7de9cdfdd32.JPG)
On zooming, it will be easy to make a decision on peak quality
![](https://user-images.githubusercontent.com/31105033/29805585-1e276754-8c7a-11e7-98ef-8cd40416f27d.JPG)

NOTE: The user can mark any ambiguous peaks as good, and can review all such peaks later in the process.

### Exporting data files out of ElMaven

There are multiple export options available for storing marked peak data. User can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in .csv format, or export the EICs to a Json file as shown below.
![](https://user-images.githubusercontent.com/31105033/29780575-e9373970-8c33-11e7-9807-31d4a06306f3.png)

User can select _All, Good, Bad or Selected peaks_ to export.
![](https://user-images.githubusercontent.com/31105033/29779468-3bc6e28e-8c30-11e7-9489-2dfca3ef8cae.png)

The _Export Groups to CSV_ option ![](https://user-images.githubusercontent.com/28925846/29774400-edf6a348-8c1e-11e7-9afd-993c0c5cffdc.png) lets the user save the 'good'/'bad' labels along with the peak table. User also has the option to filter out rows that have a certain label while exporting the table.

_Generate PDF Report_ option ![](https://user-images.githubusercontent.com/28925846/29774398-edf2ece4-8c1e-11e7-9d12-663fd692c925.png) saves all EICs with their corresponding bar plots in a PDF file.

_Export EICs to Json_ option ![](https://user-images.githubusercontent.com/28925846/29774395-edf0fd1c-8c1e-11e7-8669-70ad1d08ccb7.png) exports all EICs to a Json file.

Another option is to export the peak data in .mzroll format that can be directly loaded into ElMaven by clicking on the Load _Samples|Projects|Peaksoption_ in the File menu. For this, user go the File option in the menu bar, and click on _'Save Project'_.

![](https://user-images.githubusercontent.com/31105033/29780576-e93d083c-8c33-11e7-9c44-db900946a36c.png)