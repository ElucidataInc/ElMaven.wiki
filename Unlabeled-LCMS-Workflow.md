This is a tutorial for performing Untargeted LC-MS and LC-MS/MS analysis through El-MAVEN.

### Content

- [Preprocessing](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#preprocessing)
- [Launch ElMaven](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#launch-elmaven)
- [Adjust Global Settings](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#adjust-global-settings)
- [Load Samples](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#load-samples)
- [Load Compound Database](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#load-compound-database)
- [Mark Blanks](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#mark-blanks)
- [Alignment](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#alignment)
- [Peak Grouping](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#peak-grouping)
- [Baseline](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#baseline)
- [Mass Spectra](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#mass-spectra)
- [Peak Curation](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#peak-curation)
- [Guidelines for Peak Picking](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#guidelines-for-peak-picking)
- [Export options](https://github.com/ElucidataInc/ElMaven/wiki/Unlabeled-LCMS-Workflow#export-options)

Follow the below mentioned steps to perform Untargeted MS and MS/MS analysis.

### Preprocessing

msConvert is a command-line/ GUI tool that is used to convert between various mass spectroscopy data formats, developed and maintained by proteoWizard. Raw data files obtained from mass spectrometers need to be converted to certain acceptable formats before processing in ElMaven.

**Input**

msConvert supports the following formats:

- .mzXML
- .mzML
- .RAW Thermofisher
- .RAW Walters
- .d Agilent
- .wiff format ABSciex

The settings used for msConvert as a GUI tool are captured in the following picture:
![](https://user-images.githubusercontent.com/31105033/MSConvertGUI.png)

NOTE: Zlib compression is enabled by default in msConvert. ElMAVEN now supports Zlib compression.

### Launch ElMaven

Once sample files are ready for processing, launch ElMaven.
![](https://user-images.githubusercontent.com/31105033/El-MAVENUI-new.png)

### Adjust Global Settings

Global Settings can be changed from the _Options_ dialog ![](https://user-images.githubusercontent.com/28925846/options_thumbnail.png). There are 9 tabs in the dialog. Each of these tabs has parameters related to a different module in ElMaven.
![](https://user-images.githubusercontent.com/31105033/file_import.png)

To know more about the functionality of different tabs and their settings, go to [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-global-settings). Please be sure to set the desired settings before processing an input file.

### Load Samples

Load sample files by clicking on Open ![](https://user-images.githubusercontent.com/31105033/open_icon.png). Navigate to the folder containing the sample files in .mzXML or .mzml files and click Open. A loading bar displays the uploading progress at the bottom.
![](https://user-images.githubusercontent.com/31105033/load_samples.png)
When the samples have loaded, user should see a sample panel on the left side. If it is not displayed automatically, click on the Show Samples Widget ![](https://user-images.githubusercontent.com/31105033/show_samples_widget.png) option on the toolbar. El-Maven automatically assigns a color to every sample. User can select/deselect any sample by clicking the checkbox on the left of the sample name.
![](https://user-images.githubusercontent.com/31105033/AfterUploadingSamples.png)
User can select sample files and mark them as blanks by using the 'Set As a Blank Sample' ![](https://user-images.githubusercontent.com/31105033/set_blank_sample.png) option located in the sample space menu. Clicking the button again will reverse the task. Otherwise, before uploading the samples, user can rename the blank samples as 'blan' or 'blank'. After uploading, these will be color-coded as black.

### Load Compound Database

Users can import their custom database (CSV format) by importing it from local folder using  Library Manager or use the in-house databases provided in the compound space dropdown namely: KNOWNS and SRM2. The former is used for any LCMS data and the latter can be used for SRM experiments. If the user uploads custom database and the compound database uploaded is shifted to another folder, the status of this database in Library Manager changes to 'Missing'. In this case, the user should re-import the database from the new folder. The figure below shows the Library Manager.
![](https://user-images.githubusercontent.com/31105033/lib_manager_import.png)

A sample compound database looks the figure below. The mandatory spaces to be filled include compound name and either mass or formula. Rest all is optional. In case both mass and formula are provided by the user, formula will be used to calculate the m/z.
![](https://user-images.githubusercontent.com/31105033/compound_db.png)

### Isotope settings ![](https://user-images.githubusercontent.com/31105033/isotopes_setting.png)
Make sure that the_ Isotopes_ option is disabled/unchecked for any Untargeted analysis, as shown in the figure below.
![](https://user-images.githubusercontent.com/31105033/disable_isotope.png)

### Alignment ![](https://user-images.githubusercontent.com/31105033/align_1.png)

Prolonged use of the LC column can lead to a drift in retention time across samples. Alignment shifts the peak RTs in every sample to correct for this drift and brings the peaks closer to median RT of the group. In case, user finds the need to align some peak groups deviated from their RTs, they can set it right by selecting one of the two algorithms used to align the peak groups. A detailed information on how each peak-alignment algorithm works can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment). The pictures below show EIC of UTP before and after alignment, respectively. Post-alignment the peaks in the group should appear closer to the median RT of the group.

![](https://user-images.githubusercontent.com/31105033/PeaksBeforeAlign.png)
![](https://user-images.githubusercontent.com/31105033/AfterAlignment.png)

- _Alignment visualization_: Details on alignment visualization and its usage can be found [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment).

User can run alignment again with different parameters if required (or with a different algorithm). Further details on Alignment settings are available on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-Alignment).

### Peak Grouping

Go to Options dialog and select Peak Grouping tab. In case the data contains noise and user wants to change the baseline by avoiding this noise, these parameters can be set according to the user. More details on it can be found on the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI).

### Baseline Smoothing

When measuring a number of peaks, it is often more effective to subtract an estimated baseline from the data. This baseline should be set where ideally no peaks occur. Although sometimes the program sets a particular baseline such that one or more peaks occur below that baseline value. In the following image, the dashed line represents each baseline:
![](https://user-images.githubusercontent.com/31105033/29868874-4e8121fe-8d9e-11e7-90fa-c8ba833c09bf.JPG)

The corresponding peaks are indicated with solid circles:
![](https://user-images.githubusercontent.com/31105033/29868877-4eaa67bc-8d9e-11e7-9128-a5265aef2c0f.JPG)

The baseline correction can be done in the _Peak Detection_ tab by clicking on _Options_ button:
![](https://user-images.githubusercontent.com/31105033/baseline_smoothing3.png)

Further details on settings can be accessed [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#peak-detection).

### Manual Peak Settings
The user has an option to set _Ionization_ mode to _Positive, Negative or Neutral_ from the top left part of the screen. The _[m/z]_ option scans the groups to find any specific m/z value and plot its corresponding EIC. The _+/-_option to its right is to specify the expected mass resolution error in parts per million (ppm). 
![](https://user-images.githubusercontent.com/31105033/El-MAVENUI-manual_options.png)

### Mass Spectra Widget

Mass Spectra Widget ![](https://user-images.githubusercontent.com/31105033/show_mass_spectra.png) displays each peak, its mass, and intensity for a scan. As the widget shows all detected masses in a scan, the ppm window for the EIC and consequently grouping can be adjusted accordingly. This feature is especially useful for MS/MS data and isotopic detection. 
![](https://user-images.githubusercontent.com/31105033/spectra_viz.png)

### Peak Curation

There are multiple ways to curate peaks in El-MAVEN. Users can following these two broad workflows:
- Manual Peak Curation using Compound DB widget
- Automated Peak Curation

- **Manual Peak Curation using Compound DB widget**

To use manual curation using the compound DB widget, the user has to iterate over all the compounds from the compound DB selected. Upon selecting a compound, El-MAVEN shows the highest ranked group for that m/z. The user can now choose a group or reject it. There are two ways of doing this.

1. In the first workflow, the user needs to double-click or Shift_Drag on the peak group of interest after selecting the manual integration icon from the EIC widget toolbar ![](https://user-images.githubusercontent.com/31105033/manual_integration_option.png). This will get the RT line to the median of the group and also add the metabolite to the bookmarks table (as shown in the image below). User can read more about the bookmarks table [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#5-eic-window).

![](https://user-images.githubusercontent.com/31105033/manual_peak_curation1.png)
This peak group gets auto-saved and if user wants to return to the original state of the peak-group or repeat the iteration can go to _History back_ option ![](https://user-images.githubusercontent.com/28925846/history_back.png)
If user tends to reiterate over an already bookmarked peak group, considering different area to be selected, a dialog pops up asking if the peak group of the same metabolite has to be added or not. If yes, then it names the bookmarked peak group with the metabolite name followed by a number.
![](https://user-images.githubusercontent.com/31105033/manual_peak_curation2.png)

2. The other sub-workflow is to mark peaks good or bad from the top of the EIC as shown in the screenshot below.
![](https://user-images.githubusercontent.com/31105033/bad_manual_integration.png

Qualifying peaks as good or bad is explained in the next few sections.

- **Automated Peak Curation**

El-MAVEN can automatically select high intensity and high quality groups. This workflow is called automatic peak curation. To enable this workflow the user has to click on the -Peaks_ widget ![](https://user-images.githubusercontent.com/28925846/peaks_option_mainmenu.png) present in the Main widget toolbar. Upon clicking the widget the user will see the following dialog box.
![](https://user-images.githubusercontent.com/28925846/peak_detection_algos.png)
The user can read more about it [here](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#8-peak-detection). 

For an Untargeted analysis, user has to choose the _Automated Feature Detection_ algorithm. Upon selecting the default parameters, the user can click on _Find peaks_ to select the most important peaks. In case user has a database to match against the sample peaks, one can enable the _Identify using Database_ option. 
![](https://user-images.githubusercontent.com/31105033/untargeted_algo.png)
![](https://user-images.githubusercontent.com/31105033/identify_using_db1.png)

### Peak Table 

Once the peak detection is completed a peak table shows up at the bottom of the window containing 'features'. If the _Identify using Database_ option has been enabled, the peak table will contain both matched and unmatched features, as shown below. The format of these 'features' identified is 'm/z@rt'
The user can now iterate over these peaks by marking them as good or bad by clicking on the good or bad buttons present in the peaks table as shown below.
![](https://user-images.githubusercontent.com/31105033/identify_using_db2.png)

If the detected peaks derived out of automated peak curation or manual integration need more iterations, user can go to _Peak Editor_ ![](https://user-images.githubusercontent.com/28925846/peak_editor.png) widget on the Peak Table widget toolbar. More details on peak editor can be found [here]. 

### Export options

- There are multiple export options available for storing marked peak data. User can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in .csv format, or export the EICs to a Json file as shown below.
![](https://user-images.githubusercontent.com/31105033/export_options.png)

- User can select _All, Good, Bad or Selected peaks_ to export.
![](https://user-images.githubusercontent.com/28925846/csv_options.png)

- The _Export Groups to CSV_ option ![](https://user-images.githubusercontent.com/28925846/csv1.png) lets the user save the 'good'/'bad' labels along with the peak table. User also has the option to filter out rows that have a certain label while exporting the table.

- _Generate PDF Report_ option ![](https://user-images.githubusercontent.com/28925846/pdf.png) saves all EICs with their corresponding bar plots in a PDF file.

- _Export EICs to Json_ option ![](https://user-images.githubusercontent.com/28925846/export_json.png) exports all EICs in .json file format.

- Another option is to export the peak data in .emDB format that can be directly loaded into El-MAVEN by clicking on the File menu. For this, go to the _File_ option in the menu bar, and click on _'Save Project'_.
![](https://user-images.githubusercontent.com/31105033/save_as.png)

### Guidelines for Peak Picking

1. Peak’s width and shape are two very crucial things to look at while classifying a peak as good or bad. Peak’s shape should have a Gaussian distribution and width should not be spread across a wide range of RT.
![](https://user-images.githubusercontent.com/31105033/peak_picking1.png)

2. Peak Intensities for a group are plotted as bar plots for all the samples. These bar plots have heights relative to the other samples.Thus, for a good peak the intensities should be high.
![](https://user-images.githubusercontent.com/31105033/peak_picking2.png)
         
3. Intensity barplot heights should be higher for all the samples than Blank samples. We use intensities of Blank samples to set our group baseline. Blank intensities are used to calibrate intensity values across zero concentration.

4. A good peak should have standards with varying intensity in a particular fashion (increasing or decreasing).

5. Quality Control (QC) samples give us information about the quality of the data, i.e., it assesses reproducibility and software performance. Samples whose intensities and concentrations are already known are used as QCs to determine if the instrument are working as expected. Values (and scales) can be calibrated using QCs.

6. If peak groups of a particular metabolite are separated apart (not aligned well) then user should use stringent alignment parameters to overcome this problem.

7. For a particular metabolite, let’s say, if it has n number of groups, then the group which is much closer to the above guidelines should be selected as good peak. Multiple groups can also be selected in case of ambiguity (if Rt information is not provided).

#### **A good peak would look similar to the following peaks:**

![](https://user-images.githubusercontent.com/31105033/good_peak1.png)
![](https://user-images.githubusercontent.com/31105033/good_peak2.png)

- Gaussian shape
- Peak group with narrow RT and lying within a reasonable threshold
- Good sample intensities
- Low blank intensities
- QC samples show good peaks
- An observable trend in intensity bars of standards, as well as samples. 

#### Some examples of bad peaks are given below:

1. The peaks do not have a Gaussian shape. Low intensity peaks are not grouping well. QC intensities (10^4) are too high wrt the low sample intensities (10^2), which are very close to the noise level.
![](https://user-images.githubusercontent.com/31105033/bad_peak1.png)

2. The peaks have a good Gaussian shape. But the blank intensity bars are high. All the sample intensity bars are shorter or roughly equal to the blank intensities, implying the peaks are noisy. This should be marked bad if better groups of same metabolite are available.
![](https://user-images.githubusercontent.com/31105033/bad_peak2.png)

3. The intensity levels are high. The blank intensities are lower. However, the peaks are spread over a long range of RTs, have poor grouping, and have forward trailing peak. If the signal to noise ratio was improved, this peak would probably not be detected.

4. In the following image, many sample intensities are missing from the intensities bar plots. Peaks do not have a Gaussian shape, nor good grouping. These peaks are probably noise which have been wrongly annotated. The blank intensities are high as well.
![](https://user-images.githubusercontent.com/31105033/bad_peak4.PNG)

5. This is a noisy group. There are no discrete peaks visible in the image. The X-axis is crowded with noise. The peak shape is sharp, triangular, or line-like; not Gaussian. The intensity levels are high, but so are noise levels.
![](https://user-images.githubusercontent.com/31105033/bad_peak5.png)
Another example of a noisy peak:
![](https://user-images.githubusercontent.com/31105033/bad_peak6.png)                                                                

6. The peaks don’t have a Gaussian shape, and are also noisy. The intensity values are very low.
![](https://user-images.githubusercontent.com/31105033/bad_peak7.png)

7. For low intensity groups like this, the peak characteristics can be determined by zooming in.
![](https://user-images.githubusercontent.com/31105033/bad_peak8.png)
The mouse can be used to select the area of the peak as shown below. On zooming, it will be easy to make a decision on peak quality
![](https://user-images.githubusercontent.com/31105033/bad_peak9.png)

NOTE: The user can mark any ambiguous peaks as good, and can review all such peaks later in the process.

