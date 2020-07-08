### Content

- [1. Preprocessing](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#1-Preprocessing)
- [2. Launch El-MAVEN](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#2-Launch-Elmaven)
- [3. Adjust Global Settings](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#3-Adjust-Global-Settings)
- [4. Load Samples](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#4-Load-Samples)
- [5. Load Compound Database](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#5-Load-Compound-Database)
- [6. Isotope Settings](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#6-Isotope-Settings)
- [7. Alignment](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#7-alignment)
- [8. Peak Grouping](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#8-peak-grouping)
- [9. Baseline smoothing](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#9-baseline-smoothing)
- [10. Manual Peak Settings](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#10-Manual-peak_Settings)
- [11. Mass Spectra Widget](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#11-Mass-Spectra-Widget)
- [12. Peak Curation](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#12-Peak-curation)
- [13. Peak Table](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#13-Peak-Table)
- [14. Export Options](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#14-Export-Options)
- [15. Pushing data to Polly](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#15-Pushing-Data-to-Polly)

### Preprocessing

msConvert is a command-line/ GUI tool that is used to convert between various mass spectroscopy data formats, developed and maintained by proteoWizard. Raw data files obtained from Mass Spectrometers need to be converted to certain acceptable formats before processing in El-MAVEN.

**Input**- msConvert supports the following formats:
- .mzXML
- .mzML
- .RAW Thermofisher
- .RAW Walters
- .d Agilent
- .wiff format ABSciex
The settings used for msConvert as a GUI tool are captured in the following picture:
[[images/MSConvertGUI.png]]

**NOTE:** Zlib compression is enabled by default in msConvert. El-MAVEN now supports Zlib compression.

- Output: msConvert can convert to an array of different formats but El-MAVEN primarily uses .mzXML and .mzML formats.

### 2. Launch El-MAVEN

Once sample files are ready for processing, launch El-MAVEN.
[[images/El-MAVENUI-new.PNG]]

### 3. Adjust Global Settings

Global Settings can be changed from the _Options_ dialog [[images/options_thumbnail.PNG]]. There are 9 tabs in the dialog. Each of these tabs has parameters related to a different module in El-MAVEN.
[[images/file_import.PNG]]

To know more about the functionality of different tabs and their settings, go to [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Global-Settings). Please be sure to set the desired settings before processing an input file.

### 4. Load Samples

Load sample files by clicking on _Open_ [[images/open_icon.PNG]]. Navigate to the folder containing the sample files in .mzXML or .mzML files and click Open. A loading bar displays the uploading progress at the bottom.
[[images/load_samples.PNG]]
When the samples have loaded, the user should see a sample panel on the left side. If it is not displayed automatically, click on the _Show Samples_ Widget [[images/show_samples_widget.PNG]] option on the toolbar. El-MAVEN automatically assigns a color to every sample. Users can select/deselect any sample by clicking the checkbox on the left of the sample name.
[[images/AfterUploadingSamples.png]]
Users can select sample files and mark them as blanks by using the 'Set As a Blank Sample' [[images/set_blank_sample.PNG]] option located in the sample space menu. Clicking the button again will reverse the task. Otherwise, before uploading the samples, the user can rename the blank samples as 'blan' or 'blank'. After uploading, these will be color-coded as black.

### 5. Compound Database

- Users can import their custom database (CSV format) by importing it from the local folder using  Library Manager [[images/lib_manager.PNG]] or use the in-house databases provided in the compound space dropdown namely: KNOWNS and SRM2. The former is used for any LCMS data, and the latter can be used for SRM experiments. 
- If the user uploads a custom database and the compound database uploaded is shifted to another folder, the status of this database in Library Manager changes to 'Missing'. In this case, the user should re-import the database from the new folder. The figure below shows the Library Manager.
[[images/lib_manager_import.PNG]]
-A sample compound database looks like the picture below. The mandatory spaces to be filled include the compound name and either mass or formula. Rest all is optional. In case both mass and formula are provided by the user, the formula will be used to calculate the m/z.
[[images/compound_db.PNG]]

### ### 6. Isotope settings [[images/isotopes_settings.PNG]]
Make sure that the_ Isotopes_ option is enabled/checked for any kind of Labeled analysis, as shown in the figure below.
[[images/enable_isotope.PNG]]

### Alignment

### 7. Alignment [[images/align_1.PNG]]

Prolonged use of the LC column can lead to a drift in retention time across samples. Alignment shifts the peak RTs in every sample to correct for this drift and brings the peaks closer to the median RT of the group. In case, the user finds the need to align some peak groups deviated from their RTs, they can set it right by selecting one of the two algorithms used to align the peak groups. A piece of detailed information on how each peak-alignment algorithm works can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#7-Alignment). The pictures below show EIC of UTP before and after alignment, respectively. Post-alignment the peaks in the group should appear closer to the median RT of the group.
[[images/PeaksBeforeAlign.png]]
[[images/AfterAlignment.png]]

- _Alignment visualization_: Details on alignment visualization and its usage can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#8-Alignment Visualizations).
- Users can run alignment again with different parameters if required (or with a different algorithm). Further details on Alignment settings are available on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#7-Alignment).

### 8. Peak Grouping

Go to Options dialog and select the Peak Grouping tab. In case the data contains noise and the user wants to change the baseline by avoiding this noise, these parameters can be set according to the user. More details on it can be found on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Global-Settings).

### 9. Baseline Smoothing

When measuring a number of peaks, it is often more effective to subtract an estimated baseline from the data. This baseline should be set where ideally no peaks occur. Although sometimes the program sets a particular baseline such that one or more peaks occur below that baseline value. In the following image, the dashed line represents each baseline:
![](https://user-images.githubusercontent.com/31105033/29868874-4e8121fe-8d9e-11e7-90fa-c8ba833c09bf.JPG)

The corresponding peaks are indicated with solid circles:
![](https://user-images.githubusercontent.com/31105033/29868877-4eaa67bc-8d9e-11e7-9128-a5265aef2c0f.JPG)

The baseline correction can be done in the _Peak Detection_ tab by clicking on _Options_ [[images/options_thumbnail.PNG]] button:
[[images/baseline_smoothing3.png]]

Further details on settings can be accessed [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#peak-detection).

### 10. Manual Peak Settings

The user has an option to set _Ionization_ mode to _Positive, Negative or Neutral_ from the top left part of the screen. El-MAVEN auto-detects the polarity once the user uploads the raw mzML/mzXML files. The _[m/z]_ option scans the groups to find any specific m/z value and plot its corresponding EIC. The _+/-_option to its right is to specify the expected mass resolution error in parts per million (ppm). 
[[images/El-MAVENUI-manual_options.png]]

### 11. Mass Spectra Widget

Mass Spectra Widget [[images/show_mass_spectra.PNG]] displays each peak, its mass, and intensity for a scan. As the widget shows all detected masses in a scan, the ppm window for the EIC and consequently grouping can be adjusted accordingly. This feature is especially useful for MS/MS data and isotopic detection. 
[[images/spectra_viz.PNG]]

### 12. Peak Curation

There are multiple ways to curate peaks in El-MAVEN. Users can follow these two broad workflows:
- Manual Peak Curation using Compound DB widget
- Automated Peak Curation

- **Manual Peak Curation using Compound DB widget**

To use manual curation using the compound DB widget, the user has to iterate over all the compounds from the compound DB selected. Upon selecting a compound, El-MAVEN shows the highest-ranked group for that m/z. The user can now choose a group or reject it. There are two ways of doing this.

1. In the first workflow, the user needs to double-click or Shift_Drag on the peak group of interest after selecting the manual integration icon from the EIC widget toolbar [[images/manual_integration_option.PNG]]. This will get the RT line to the median of the group and also add the metabolite to the bookmarks table (as shown in the image below). Users can read more about the bookmarks table [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#5-EIC-Widget)
[[images/manual_peak_curation1.PNG]]
This peak group gets auto-saved and if the user wants to return to the original state of the peak-group or repeat the iteration, can go to _History back_ option [[images/history_back.PNG]]
If the user tends to reiterate over an already bookmarked peak group, considering the different areas to be selected, a dialog pops up asking if the peak group of the same metabolite has to be added or not. If yes, then it names the bookmarked peak group with the metabolite name followed by a number.
[[images/manual_peak_curation2.PNG]]

2. The other sub-workflow is to mark peaks good or bad from the top of the EIC as shown in the screenshot below.
[[images/bad_manual_integration.PNG]]

Qualifying peaks as good or bad is explained [here](https://github.com/ElucidataInc/ElMaven/wiki/Guidelines-for-Peak-Picking).

- **Automated Peak Curation**

El-MAVEN can automatically select high intensity and high-quality groups. This workflow is called automatic peak curation. To enable this workflow the user has to click on the _Peaks_ widget [[images/peaks_option_mainmenu.PNG]] present in the Main widget toolbar. Upon clicking the widget the user will see the following dialog box.
[[images/peak_detection_algos.png]]
The user can read more about it [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#10-Peak-Detection).  

For a **Labeled/targeted** analysis, the user has to choose the _Compound Database Search_ algorithm. Upon selecting the default parameters, the user can click on _Find peaks_ to select the most important peaks. 
[[images/compounddb_selection.PNG]]
 In case, the compound database contains RT information, check on _Match Retention Time_ option. El-MAVEN also supports the detection of adducts, by checking the option _Detect Adducts Within_ option.

### 13. Peak Table/Bookmark Table

Once the peak detection is completed, a peak table shows up at the bottom of the window containing metabolites and its isotopologues. In the image shown below, the user can click on the tiny arrow in front of every parent label to check the isotopologues detected.
[[images/labeled_peak_table.PNG]]
The user can iterate over these peaks by marking them as good or bad by clicking on the good or bad buttons present in the peaks table as shown below.
[[images/labeled_good_bad.PNG]]

If the detected peaks derived out of automated peak curation or manual integration need more iterations, the user can go to _Peak Editor_ [[images/peak_editor.PNG]] widget on the _Peak Table_ widget toolbar. More details on peak editor can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#11-Peak-Table). 

**Isotopes Widget** [[images/isotope_widget.PNG]]
This option lists out the parent metabolite and its isotopologues on another window, as shown below. [[images/isotope_widget2.png|[]]

**Isotopes Plot** [[images/show_isotope_plot.PNG]]
This plot enables the user to view the percentage label contributed by parent ion and its isotopologues in every sample.
[[images/show_isotope_plot2.PNG]]

### 14. Export options

- There are multiple export options available for storing marked peak data. Users can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in CSV format, or export the EICs to a JSON file as shown below.
[[images/export_options.png]]

- User can select _All, Good, Bad, or Selected peaks_ to export.
[[images/csv_options.png]]

- The _Export Groups to CSV_ option [[images/csv1.PNG]] lets the user save the 'good'/'bad' labels along with the peak table. The user also has the option to filter out rows that have a certain label while exporting the table.

- _Generate PDF Report_ option [[images/pdf.PNG]] saves all EICs with their corresponding bar plots in a PDF file.

- _Export EICs to Json_ option [[images/export_json.PNG]] exports all EICs in JSON file format.

- Another option is to export the peak data in .emDB format that can be directly loaded into El-MAVEN by clicking on the File menu. For this, go to the _File_ option in the menu bar, and click on _Save Project_.
[[images/save_as.PNG]]

### 15. Pushing data to Polly [[images/export_polly.PNG]]

Users having Polly subscription can use this option to export their labeled LCMS results directly to PollyPhi. PollyPhi enables users to process labeled LCMS with insightful visualizations. The application performs natural abundance (NA) correction and provides fractional enrichment, pool totals, and NA corrected intensity visualizations across selected cohorts. A detailed workflow of how to push data to EL-MAVEN-PollyPhi integration can be accessed [here](https://polly-docs.readthedocs.io/en/latest/Apps/Metabolomic%20Data/El-MAVEN%20Phi%20Relative%20LC-MS.html)