This is a tutorial for processing Labeled LC-MS and LC-MS/MSdata files through El-MAVEN.

#### Content

- [Preprocessing](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#preprocessing)
- [Launch ElMaven](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#launch-elmaven)
- [Adjust Global Settings](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#adjust-global-settings)
- [Load Samples](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#load-samples)
- [Load Compound Database](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#load-compound-database)
- [Mark Blanks](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#mark-blanks)
- [Alignment](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#alignment)
- [Peak Grouping](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#peak-grouping)
- [Baseline](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#baseline)
- [Mass Spectra](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#mass-spectra)
- [Isotopes Detection](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#isotope-detection)
- [Peak Curation](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#peak-curation)
- [Guidelines for Peak Picking](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#guidelines-for-peak-picking)
- [Export options](https://github.com/ElucidataInc/ElMaven/wiki/Labeled-LCMS-Workflow#export-options)

### Preprocessing

msConvert is a command-line/GUI tool that is used to convert between various mass spectroscopy data formats, developed and maintained by ProteoWizard. Raw data files obtained from mass spectrometers need to be converted to certain acceptable formats before processing in El-MAVEN.

**Input**

msConvert supports the following formats:

- .mzXML
- .mzML
- .RAW Thermofisher
- .RAW Walters
- .d Agilent
- .wiff format ABSciex

The settings used for msConvert as a GUI tool are captured in the following screenshots:
![](https://user-images.githubusercontent.com/images/MSConvertGUI.png)

NOTE: Zlib compression is enabled by default in msConvert. ElMAVEN now supports Zlib compression. 

- Output: msConvert can convert to an array of different formats but El-MAVEN primarily uses .mzXML and .mzML formats.

### Launch El-MAVEN

Once sample files are ready for processing, launch El-MAVEN.
![](https://user-images.githubusercontent.com/images/El-MAVENUI-new.png)

### Adjust Global Settings

Global Settings can be changed from the _Options_ dialog ![](https://user-images.githubusercontent.com/images/options_thumbnail.png). There are 9 tabs in the dialog. Each of these tabs has parameters related to a different module in El-MAVEN. 

To know more about the functionality of different tabs and their settings, user can see the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Different-widgets-in-El-Maven-and-their-uses). Please be sure to set the desired settings before processing an input file.


### Load Samples

Load sample files by clicking on _Open_ ![](https://user-images.githubusercontent.com/images/open_icon.png). Navigate to the folder containing the sample files in .mzXML or .mzml files and click Open. A loading bar displays the uploading progress at the bottom.
![](https://user-images.githubusercontent.com/images/load_samples.png)
When the samples have loaded, user should see a sample panel on the left side. If it is not displayed automatically, click on the Show Samples Widget ![](https://user-images.githubusercontent.com/images/show_samples_widget.png) option on the toolbar. El-MAVEN automatically assigns a color to every sample. User can select/deselect any sample by clicking the checkbox on the left of the sample name.
![](https://user-images.githubusercontent.com/images/AfterUploadingSamples.png)
User can select sample files and mark them as blanks by using the 'Set As a Blank Sample' ![](https://user-images.githubusercontent.com/images/set_blank_sample.png) option located in the sample space menu. Clicking the button again will reverse the task. Otherwise, before uploading the samples, user can rename the blank samples as 'blan' or 'blank'. After uploading, these will be color-coded as black.

### Compound Database

Users can import their custom database (CSV format) by importing it from local folder using  Library Manager or use the in-house databases provided in the compound space dropdown namely: KNOWNS and SRM2. The former is used for any LCMS data and the latter can be used for SRM experiments. If the user uploads custom database and the compound database uploaded is shifted to another folder, the status of this database in Library Manager changes to 'Missing'. In this case, the user should re-import the database from the new folder. The figure below shows the Library Manager.
![](https://user-images.githubusercontent.com/images/lib_manager_import.png)

A sample compound database looks the figure below. The mandatory spaces to be filled include compound name and either mass or formula. Rest all is optional. In case both mass and formula are provided by the user, formula will be used to calculate the m/z.
![](https://user-images.githubusercontent.com/images/compound_db.png)

### Isotope settings ![](https://user-images.githubusercontent.com/images/isotopes_setting.png)
Make sure that the_ Isotopes_ option is enabled/checked for any kind of Labeled analysis, as shown in the figure below.
![](https://user-images.githubusercontent.com/images/enable_isotope.png)

### Alignment

Prolonged use of the LC column can lead to a drift in retention time across samples. Alignment shifts the peak RTs in every sample to correct for this drift and brings the peaks closer to median RT of the group. In case, user finds the need to align some peak groups deviated from their RTs, they can set it right by selecting one of the two algorithms used to align the peak groups. A detailed information on how each peak-alignment algorithm works can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment). The pictures below show EIC of UTP before and after alignment, respectively. Post-alignment the peaks in the group should appear closer to the median RT of the group.

![](https://user-images.githubusercontent.com/images/PeaksBeforeAlign.png)
![](https://user-images.githubusercontent.com/images/AfterAlignment.png)

- _Alignment visualization_: Details on alignment visualization and its usage can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment).

User can run alignment again with different parameters if required (or with a different algorithm). Further details on Alignment settings are available on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment).

### Peak Grouping

### Peak Grouping

Go to Options dialog and select Peak Grouping tab. In case the data contains noise and user wants to change the baseline by avoiding this noise, these parameters can be set according to the user. More details on it can be found on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI).

### Baseline

When measuring a number of peaks, it is often more effective to subtract an estimated baseline from the data. This baseline should be set where ideally no peaks occur. Although sometimes the program sets a particular baseline such that one or more peaks occur below that baseline value. In the following image, the dashed line represents each baseline:
![](https://user-images.githubusercontent.com/31105033/29868874-4e8121fe-8d9e-11e7-90fa-c8ba833c09bf.JPG)

The corresponding peaks are indicated with solid circles
![](https://user-images.githubusercontent.com/31105033/29868877-4eaa67bc-8d9e-11e7-9128-a5265aef2c0f.JPG)

The baseline correction can be done in the _Peak Detection_ tab by clicking on _Options_ button
![](https://user-images.githubusercontent.com/31105033/29868873-4e57ef1e-8d9e-11e7-9d15-6b7d0a999da5.JPG)

Further details on settings can be accessed [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#peak-detection).

### Manual Peak Settings

The user has an option to set _Ionization_ mode to _Positive, Negative or Neutral_ from the top left part of the screen. El-MAVEN auto-detects the polarity once the user uploads the raw mzml/mzxml files. The _[m/z]_ option scans the groups to find any specific m/z value and plot its corresponding EIC. The _+/-_option to its right is to specify the expected mass resolution error in parts per million (ppm). 
![](https://user-images.githubusercontent.com/images/El-MAVENUI-manual_options.png)

### Mass Spectra Widget

Mass Spectra Widget ![](https://user-images.githubusercontent.com/images/show_mass_spectra.png) displays each peak, its mass, and intensity for a scan. As the widget shows all detected masses in a scan, the ppm window for the EIC and consequently grouping can be adjusted accordingly. This feature is especially useful for MS/MS data and isotopic detection. 
![](https://user-images.githubusercontent.com/images/spectra_viz.png)

### Isotope settings ![](https://user-images.githubusercontent.com/images/isotopes_setting.png)

This option has to be checked for performing labeled analysis. For more information on adjusting the parameters, click [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#isotope detection)
![](https://user-images.githubusercontent.com/images/enable_isotope.png)

### Peak Curation

There are multiple ways to curate peaks in El-MAVEN. Users can following these two broad workflows:
- Manual Peak Curation using Compound DB widget
- Automated Peak Curation

- **Manual Peak Curation using Compound DB widget**

To use manual curation using the compound DB widget, the user has to iterate over all the compounds from the compound DB selected. Upon selecting a compound, El-MAVEN shows the highest ranked group for that m/z. The user can now choose a group or reject it. There are two ways of doing this.

1. In the first workflow, the user needs to double-click or Shift_Drag on the peak group of interest after selecting the manual integration icon from the EIC widget toolbar ![](https://user-images.githubusercontent.com/images/manual_integration_option.png). This will get the RT line to the median of the group and also add the metabolite to the bookmarks table (as shown in the image below). User can read more about the bookmarks table [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#5-eic-window).

![](https://user-images.githubusercontent.com/images/manual_peak_curation1.png)
This peak group gets auto-saved and if user wants to return to the original state of the peak-group or repeat the iteration can go to _History back_ option ![](https://user-images.githubusercontent.com/images/history_back.png)
If user tends to reiterate over an already bookmarked peak group, considering different area to be selected, a dialog pops up asking if the peak group of the same metabolite has to be added or not. If yes, then it names the bookmarked peak group with the metabolite name followed by a number.
![](https://user-images.githubusercontent.com/images/manual_peak_curation2.png)

2. The other sub-workflow is to mark peaks good or bad from the top of the EIC as shown in the screenshot below.
![](https://user-images.githubusercontent.com/images/bad_manual_integration.png

Qualifying peaks as good or bad is explained in the next few sections.

- **Automated Peak Curation**

El-MAVEN can automatically select high intensity and high quality groups. This workflow is called automatic peak curation. To enable this workflow the user has to click on the _Peaks_ widget ![](https://user-images.githubusercontent.com/images/peaks_option_mainmenu.png) present in the Main widget toolbar. Upon clicking the widget the user will see the following dialog box.
![](https://user-images.githubusercontent.com/images/peak_detection_algos.png)
The user can read more about it [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#8-peak-detection). 

For a labeled/targeted analysis, user has to choose the _Compound Database Search_ algorithm. Upon selecting the default parameters, the user can click on _Find peaks_ to select the most important peaks. 
![](https://user-images.githubusercontent.com/images/compounddb_selection.png)
 In case, compound database contains RT information, check on _Match Retention Time_ option. El-MAVEN also supports detection of adducts, by checking the option _Detect Adducts Within_ option.

### Peak Table/Bookmark Table

Once the peak detection is completed, a peak table shows up at the bottom of the window containing metabolites and its isotopologues. In the image shown below, user can click on the tiny arrow in front of every parent label to check the isotopologues detected.
![](https://user-images.githubusercontent.com/images/labeled_peak_table.png)
The user can iterate over these peaks by marking them as good or bad by clicking on the good or bad buttons present in the peaks table as shown below.
![](https://user-images.githubusercontent.com/images/labeled_good_bad.png)

If the detected peaks derived out of automated peak curation or manual integration need more iterations, user can go to _Peak Editor_ ![](https://user-images.githubusercontent.com/images/peak_editor.png) widget on the Peak Table widget toolbar. More details on peak editor can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#8-peak-detection). 

**Isotopes Widget** ![](https://user-images.githubusercontent.com/images/isotope_widget.png)
This option lists out the parent metabolite and its isotopologues on another window, as shown below. ![](https://user-images.githubusercontent.com/images/isotope_widget2.png)

**Isotopes Plot** ![](https://user-images.githubusercontent.com/images/show_isotope_plot.png)
This plot enables user to view the percentage label contributed by parent ion and its isotopologues in  every sample.
![](https://user-images.githubusercontent.com/images/show_isotope_plot2.png)

### Export options

- There are multiple export options available for storing marked peak data. User can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in .csv format, or export the EICs to a Json file as shown below.
![](https://user-images.githubusercontent.com/images/export_options.png)

- User can select _All, Good, Bad or Selected peaks_ to export.
![](https://user-images.githubusercontent.com/images/csv_options.png)

- The _Export Groups to CSV_ option ![](https://user-images.githubusercontent.com/images/csv1.png) lets the user save the 'good'/'bad' labels along with the peak table. User also has the option to filter out rows that have a certain label while exporting the table.

- _Generate PDF Report_ option ![](https://user-images.githubusercontent.com/images/pdf.png) saves all EICs with their corresponding bar plots in a PDF file.

- _Export EICs to Json_ option ![](https://user-images.githubusercontent.com/images/export_json.png) exports all EICs in .json file format.

- Another option is to export the peak data in .emDB format that can be directly loaded into El-MAVEN by clicking on the File menu. For this, go to the _File_ option in the menu bar, and click on _'Save Project'_.
![](https://user-images.githubusercontent.com/images/save_as.png)

### Pushing data to Polly ![](https://user-images.githubusercontent.com/images/export_polly.png)

Users having Polly subscription can use this option to export their labeled LCMS result directly to PollyPhi. PollyPhi enables users to process labeled LCMS with insightful visualizations. The application performs natural abundance (NA) correction and provides fractional enrichment, pool totals and NA corrected intensity visualizations across selected cohorts. A detailed workflow of how to push data to EL-MAVEN-PollyPhi integration can be accessed [here](https://polly-docs.readthedocs.io/en/latest/Apps/Metabolomic%20Data/El-MAVEN%20Phi%20Relative%20LC-MS.html)