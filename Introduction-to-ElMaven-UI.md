Following is the general workflow involved in El-MAVEN:  

![](http://i64.tinypic.com/xkzsrt.png)  
*El-MAVEN Workflow. Peak detection, alignment, grouping and scoring are done multiple times for best results. Data from different cohorts can be compared using visualisation tools and easily exported to other formats.*  

### Contents  
- [Global Settings](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#2-global-settings)  
- [Sample Upload](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#3-load-sample-files)  
- [Compound Database](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#4-load-reference-file)  
- [EIC](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#5-eic-window)  
- [Mass Spectra](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#6-mass-spectra)  
- [Alignment](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#7-alignment)  
- [Isotope Detection](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#isotope-detection)  
- [Peak Detection](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#8-peak-detection)  
- [Peak Table](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#peak-table)  
- [Statistics](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#statistics-module)  
- [Export](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#export-options)  

### 1. El-MAVEN UI
![Important spaces in El-MAVEN UI](https://user-images.githubusercontent.com/28925846/El-MAVENUI.png "Main Window")

### 2. Global Settings

Global Settings can be changed from the Options dialog ![](https://user-images.githubusercontent.com/28925846/29875919-f56a4454-8db8-11e7-8173-f5e587bbf76d.png).

#### Instrumentation
![](https://user-images.githubusercontent.com/28925846/Instrumentation.png "Instrumentation")

- _Polarity/Ionization mode_- Polarity information is required for m/z calculation. User can set the polarity of the metabolites in their experiment from the drop-down list or set it to Auto-detect. The Auto-detect option will automatically detect the polarity of the uploaded files.

- _Ionization type_- Ionization methods can affect m/z calculation. Drop-down provides a list of the most commonly used ionization types.

- _Q1 accuracy_- This is the mass resolution in amu of the first quadrapole.

- _Q3 accuracy_- This is the mass resolution in amu of the third quadrapole.

- _Filterline_- The drop-down lists different mass ranges and allows the user to process the data in these ranges separately with different parameters. This option is primarily used for polarity-switching experiments.

#### File Import
![](https://user-images.githubusercontent.com/28925846/file_import.png "File Import")

- _Centroid Scans_- Centroid acquisition is an acquisition method where only centroid m/z and intensity are stored. Centroid m/z is calculated based on the average m/z value weighted by the intensity and m/z values are assigned based on a calibration file. User may leave the box unchecked if they already have centroid data.

- _Scan Filter Polarity_- User can choose to import scans based on the polarity of ions in the scan. This is helpful especially in polarity-switching experiments.

- _Scan Filter MS Level_- User can choose to import only MS1 or MS2 scans. This feature can be used with MS/MS data.

- _Scan Filter Minimum Intensity_- User can set a minimum threshold for reading the intensity values. 

- _Scan Filter Intensity Minimum Quantile Cutoff_- This option filters out scans with x% of the intensity values below the threshold during import.

- _Enable Multiprocessing_- In order to reduce sample load time, El-MAVEN uses multiprocessing. User can check/uncheck this option based on the type and size of the data.

#### Peak Detection
![](https://user-images.githubusercontent.com/28925846/peak_detection.png "Peak Detection")

**Peak Detection and Grouping Settings**
- _EIC Smoothing Algorithm_- Smoothing of data points helps in increasing the signal/noise ratio. There are three algorithms provided for EIC smoothing: 
a) Savitzky-Golay- This algorithm preserves the original shape and features of the signal better than most other filters ([Learn more](https://www.researchgate.net/publication/270819321_Smoothing_and_Differentiation_of_Data_by_Simplified_Least_Squares_Procedures))
b) Gaussian- This algorithm reduces noise by averaging over the neighborhood with the central pixel having higher weight but successfully preserves the sharp edges.
([Learn more](https://people.csail.mit.edu/asolar/papers/pldi276-chaudhuri.pdf))
c) Moving Average- This algorithm takes the simple average of all points over time. Least preferred method for smoothing as its signal behaviour is not natural. ([Learn more](https://www.wavemetrics.com/products/igorpro/dataanalysis/signalprocessing/smoothing.htm))  

- _EIC Smoothing Window_- User can adjust number of scans used for fitting in the smoothing algorithm.

- _Max Retention Time Difference Between Peaks_- User can set a limit to RT difference between peaks in a group. Increase the value if alignment fails to center peaks as expected.

**Baseline Calculation**
- _Drop top x% intensities from chromatogram_- The baseline for every peak can be set by the user. Baseline is obtained once x% of the highest intensities in a peak are removed from consideration. Baseline should be set high when there is more noise in the data.

- _Baseline Smoothing_- User can adjust number of scans used for fitting in the smoothing algorithm here.

#### Peak Filtering
![](https://user-images.githubusercontent.com/28925846/peak_filtering.png "Peak Filtering")

- _Isotope Peak Filtering is same as Peak Filtering_- User can check/uncheck this option if parameters in Isotope Peak Filtering should be same as Parent Peak Filtering.

**Parent Peak Filtering**

- _Min. Signal Baseline Difference_- Minimum difference between intensity and baseline to detect any signal as a valid peak can be set using this option.

- _Min. Peak Quality_- 

#### EIC (XIC) [BETA]
![](https://user-images.githubusercontent.com/28925846/EIC_XIC.png "EIC (XIC) [BETA]")

- _EIC Type_- User can select a method to merge EICs over m/z. It consists of two options:
a) MAX- Merged EIC is created by taking the maximum intensity across the m/z window at a particular scan.
b) SUM- Merged EIC is created by taking the sum average of intensities across the m/z window at a particular scan.

#### Peak Grouping
![](https://user-images.githubusercontent.com/28925846/peak_grouping.png "Peak Grouping")

- _Peak Grouping Score_ - Peaks are assigned a grouping score to determine whether they should be grouped together. There are two formulas for grouping score calculation:
a) score = 1.0/((distX*A)+0.01)/((distY*B)+0.01)*(C*overlap)
b) score = 1.0/((distX*A)+0.01)/((distY*B)+0.01)

The score depends on the following parameters and their weights:

a) RT difference or DistX- This denotes the difference in RT between the peaks under comparison. Closer the peaks are assigned, higher the score.  
b) Intensity difference or DistY- This denotes the difference in intensity between peaks under comparison. Smaller difference accounts for higher score.  
c) Overlap- This denotes the fraction of RT overlap between the peaks under comparison. Greater the overlap higher the score. 

- _Consider Overlap_- Uncheck this box if user wants to calculate grouping score without overlap. 

- Sliders are provided to adjust the weights attached to each of the three parameters. 

#### Group Rank
![](https://user-images.githubusercontent.com/group_rank.png "Group Rank")

- _Group Rank Formula_- Group rank is one of the parameters for group filtering. It consists of two formulas for group rank calculation:

a) Group Rank = ((1.1 - Q)^A) * (1 /( log(I + 1))^B)  
b) Group Rank = ((1.1 - Q)^A) * (1 /( log(I + 1))^B) * (dRT)^(2*C)

The score depends on the following parameters and their respective weights A, B and C:

i) Q or Group Quality- This denotes maximum peak quality of a group. Here peaks are assigned a quality score by a machine learning algorithm in El-MAVEN. Better the quality of the peak higher the rank.  
ii) I or Group Intensity- This denotes maximum intensity of a group. Better intensity leads to a higher rank.  
iii) dRT or RT difference- This denotes difference between expected RT and group mean RT.

- _Consider Retention Time_- User can check/uncheck the box to use formula (b) for group rank calculation. Formula (a) is used by default.

- _Quality Weight_- Slider can be adjusted to set weight for group quality in group rank calculation by the user.

- _Intensity Weight_- Slider can be adjusted to set weight for group intensity in group rank calculation by the user.

- _dRT Weight_- Slider can be adjusted to set weight for RT difference in group rank calculation by the user. The slider is disabled if _Consider Retention Time_ is unchecked.

### 3. Load Sample Files 

Load ![](https://user-images.githubusercontent.com/28925846/open.png "Load samples") sample files into El-MAVEN and click on _Show Samples Widget_ ![](https://user-images.githubusercontent.com/28925846/show_samples_widget.png "Show samples") on the widget bar to show/hide the project space. Blanks will not show up in the sample list if the file names start with 'blan' or 'blank'. 
![](https://user-images.githubusercontent.com/28925846/samples_upload.png "Samples loaded")

There are three columns in the project space:
- _Sample_: This column contains the sample name and the random color assigned to the sample. Double-click the sample name to change the color.
- _Set_: This column is filled by the user to enter cohorts each sample belongs to. Example: subjects and controls. This is optional.
- _Scaling_: This column holds the normalization constant for every sample. For example, all intensities in a sample will be halved if the constant is two. This is done to normalize data if sample volumes are different. This is optional.
- _Injection Order_: User can provide the order in which samples were injected into the Mass-spec. This is also an optional.
- _Sample Number_: User can assign samples numbers to the sample files uploaded. 

**Sample Space Menu**

- ![](https://user-images.githubusercontent.com/28925846/load_samples.png "Load Project") Export Samples metadata- Exports a template file with sample names and which can be edited as a spreadsheet. This will ease the process of metadata file generation.
- ![](https://user-images.githubusercontent.com/28925846/load_meta.png "load meta") Load Metadata- This option enables user to upload metadata file containing Samples, Cohort, Scaling factor and Injection Order columns. This file is in a comma separated file (.csv). Meta file template is shown below:  
![](https://user-images.githubusercontent.com/28925846/meta_file.png "Sample Meta File") 
- ![](https://user-images.githubusercontent.com/28925846/change_sample_color.png "Change Sample Color") Change Sample Color- Sample colors can be changed by either clicking on this menu button or double-clicking the sample name. User can pick a color of their choice to represent their samples.
- ![](https://user-images.githubusercontent.com/28925846/remove_sample.png "Remove Samples") Remove Samples- Apart from deselecting samples, user can also remove samples from the sample space.
- ![](https://user-images.githubusercontent.com/28925846/show_hide_sample.png "Show/Hide Selected Samples") Show/Hide Selected Samples- Samples can be selected/deselected in batches. This is especially helpful when dealing with large datasets as the EIC window gets increasingly messy with more samples.
- ![](https://user-images.githubusercontent.com/28925846/set_blank_sample.png "Mark Sample as Blank") Mark Sample As Blank- User can select sample files and set them as blanks as depicted below. Clicking the button again will reverse the task.

### 4. Load Compound Database  
![](https://user-images.githubusercontent.com/28925846/load_comp_db.png "Reference File")

A compound database file contains list of metabolites and their properties that are used for peak detection. This is in the CSV or tab-separated (.tab) file containing compound name, id, formula, mass, expected retention time and category. The mandatory spaces to be filled include compound name and either mass or formula. Rest all is optional. In case both mass and formula are provided by the user, formula will be used to calculate the m/z. El-MAVEN has two in-house databases that can be used for peak-picking at MS level ('KNOWNS') and SRM analysis ('SRM2'). The - ![](https://user-images.githubusercontent.com/28925846/show_comp_widg.png "Show Compound Widget") _Show Compounds Widget_ on the widget toolbar enables user to view the compounds panel. 
- Users can import their custom database by importing it from local folder using ![](https://user-images.githubusercontent.com/lib_manager.png "Library Manager") Library Manager. If the compound database uploaded is shifted to another folder, the status of this database in Library Manager changes to 'Missing'. In this case, the user should re-import the database from the new folder. The figure below shows the Library Manager.

![](https://user-images.githubusercontent.com/28925846/lib_manager_import.png "Compounds panel")  

#### 5. EIC Widget

![](https://user-images.githubusercontent.com/28925846/EIC_widget.png "EIC Widget")

An Extracted Ion Chromatogram  is a graph of Intensity vs. RT for a certain m/z range. EIC window displays the EIC for every compound selected or m/z range provided. The compound name and/or the m/z range is displayed at the top. Following are the different toolbar options available on top of the EIC window:

- ![](https://user-images.githubusercontent.com/28925846/zoom_out.png) Zoom out - The EIC is by default zoomed-in to display the region near the expected RT of a group. This button will zoom out and display the whole RT range for the selected m/z range. User can zoom into a region by right-dragging the mouse over it. Left-dragging will zoom-out.
- ![](https://user-images.githubusercontent.com/28925846/bookmark_table.png) Bookmark Group - On clicking this option, user can bookmark a peak group while performing manual curation. When a peak group is bookmarked, a red line appears on the X-axis (RT) showing RT range considered to calculate the area. This can also be done by Shift+Drag on the peak. A bookmark table is auto-generated upon using this option.
- ![](https://user-images.githubusercontent.com/28925846/copy_group_info.png) Copy Group Information to Clipboard - On clicking this option, group information is copied to the clipboard with every row representing a different sample.
- ![](https://user-images.githubusercontent.com/28925846/history_back.png) History Back - EIC window display history is recorded. Clicking this button will display the previous state of the EIC window.
- ![](https://user-images.githubusercontent.com/28925846/history_forward.png) History Forward- EIC window display history is recorded. Clicking this button will display the next state of the EIC window if available.
- ![](https://user-images.githubusercontent.com/28925846/save_as.png) Save As...: Export the current EIC display in different formats. Clicking this button drops down the a menu where the user can select the following options:
- Save EIC image to PDF file - Saves the current EIC window display in a PDF file. 
- Copy EIC image to clipboard - Current EIC window display is copied to clipboard.
- Print EIC - Current EIC window display can be directly printed out.
- ![](https://user-images.githubusercontent.com/28925846/auto_zoom.png) Auto Zoom - Auto Zoom is selected by default. It zooms-in and centers the EIC to the expected retention time. The expected retention time is depicted as a vertical-dashed red line.
- ![](https://user-images.githubusercontent.com/28925846/show_TIC.png) Show TICs - Displays the Total Ion Current. TIC is the sum of all intensities in a scan.
- ![](https://user-images.githubusercontent.com/28925846/show_barplot.png) Show Bar plot - Displays the peak intensity for a group in every sample. Intensity can be calculated by various methods known as quantitation types in El-MAVEN. User can change the quantitation type from the drop-down list on the top right or choose to display other parameters like retention time and peak quality.
![](https://user-images.githubusercontent.com/28925846/show_barplot2.png)
- ![](https://user-images.githubusercontent.com/28925846/show_isotope_plot.png) Show Isotope Plot - Displays the isotope plot for a group. Each bar in the plot represents the relative fractions (percentage) of different isotopic species for the selected group in a sample.
![](https://user-images.githubusercontent.com/28925846/show_isotope_plot2.png)

- ![](https://user-images.githubusercontent.com/28925846/show_boxplot.png) Show Box plot - Displays the boxplot for a group. The box plot shows the spread of intensities in the group and where each peak lies in relation to the median. Median of the intensities is the vertical line between the boxes.

Apart from the top menu, there are other features in the EIC window. Right-click anywhere in the window and go to Options.
![](https://user-images.githubusercontent.com/28925846/right_click_EIC.png)

Some of the important options are:
- Show Peaks - Peaks are marked by the colored circles that represent the quality score of the peak. Bigger the circle, better the peak quality. This option allows the user to show/hide the peak quality score.
- Group Peaks Automatically - Peak grouping happens automatically when grouping parameters are changed. To prevent automatic grouping, user can uncheck this option.
- Show Baseline - Hide/Show the baseline for every peak. (Read more about baseline [here](INSERT CORRECT URL HERE PLEASE).
- Show Merged EIC - Merged EIC is the sum average of EICs across samples. It smoothens the data and helps in grouping peaks.
- Show EIC as lines - In case of large number of samples, it can get difficult to look at short individual peaks as they are obscured by larger peaks. Showing EIC as lines cleans up the display window and allows the user to look at small peaks.

### 6. Mass Spectra

Mass Spectra Widget displays each peak, its mass, and intensity for a scan. As the widget shows all detected masses in a scan, the ppm window for the EIC and consequently grouping can be adjusted accordingly. This feature is especially useful for MS/MS data and isotopic detection.

When focused, the user can navigate between last and next scans using left and right arrow keys respectively.

![](https://user-images.githubusercontent.com/28925846/29877841-5dc3e7a8-8dbe-11e7-804c-a897c15fe763.JPG)

### 7. Alignment  

Prolonged use of the LC column can lead to a drift in retention time across samples. Alignment shifts the peak RTs in every sample to correct for this drift and brings the peaks closer to median RT of the group.

Click on the _Align_ button ![](https://user-images.githubusercontent.com/28925846/29511344-9741e6cc-867c-11e7-8c85-e8a4cee544f6.png "Align") and adjust the settings.

![](https://user-images.githubusercontent.com/28925846/29772954-bafb7f3c-8c18-11e7-8a86-50aadee6298e.png "Alignment settings")

The first panel in Alignment options is for Group Selection criteria. 'Group' here refers to a set of peaks across samples that is annotated as a particular ion.

- _Group must contain at least [X] good peaks_ : The value of x is set to filter out groups that do not have at least x good peaks from the alignment process. As there is only one peak per sample for a group, this value should not exceed the number of samples in your project. This option allows the user to discard groups with very few good peaks under the assumption that those could be stray peaks.
- _Limit total number of groups in alignment to_ : User can change the number of groups being used for alignment in case there are too many groups detected after the peak detection process.
- _Peak Grouping Window_ : This value controls the number of scans required to get the most accurate peaks. Enter a high number if the reproducibility is low to ensure best results.

The next panel is for _Peak Selection_ settings:

- _Minimum Peak Intensity_ : The intensity value can be adjusted to only look at high or low intensity peaks in case you have prior information about the concentration of metabolite you are looking for.
- _Minimum peak S/N ratio_ : This is the minimum signal to noise ratio of your experiment. Increase the value if you see too much noise in the data.
- _Minimum Peak Width_ : This is the least number of scans to be considered to evaluate the width of any peak. -
- _Peak Detection Algorithm_ : Select the _Compound Database Search_ algorithm and then choose an appropriate database from the next drop-down menu.

The _Alignment Algorithm_ panel provides the following options:
- _Alignment Algorithm_ : There are three different algorithms for aligning peaks across samples:
	1. OBI-Warp  - Currently in beta, is the best of all three algorithms which aligns scan data by taking one of the samples for reference RT values.
	2. Poly fit - An algorithm that performs automated group detection and then aligns them.
	3. Loess fit - This algorithm also performs group detection along with alignment, but has now been deprecated (will be removed in future releases) due to poor alignment efficiency.
- _Maximum number of Iterations_ : This parameter is only required for Poly fit algorithm. Enter the number of times El-MAVEN should fit a model to the data in order to align it.
- _Polynomial Degree_ : This is the degree of the non-linear model we are trying to fit for Poly fit algorithm. Recommended settings are entered by default.

When OBI-Warp is selected from the algorithm drop-down menu, the dialog changes and only options required for the algorithm are then available. These options are:
- _Choose reference sample_: One of the samples can be chosen as the reference sample from this drop-down menu.
- _Show Advance Params_: Shows the advance parameters for the OBI-Warp algorithm. The default values set here work well for most chromatographic data.

Finally the _Align_ button at the bottom can be clicked to start alignment process. The progress bar informs the user about the status of completion. Alignment can be cancelled at any time while the operation is going on, which will roll back all the changes done to scan data. Unfortunately, the extra peaks added to bookmarks table, in case of using Loess fit or Poly fit, are not removed as of now.

Even after the completion of alignment, the user can revert back to (unaligned) original state by clicking the _Undo Alignment_ button, which only becomes active once alignment process has been completed, at least once.

#### Alignment Visualizations

El-MAVEN provides three visualizations for alignment analysis.
- Show Alignment Visualization: Click on ![](https://user-images.githubusercontent.com/28925846/29519321-9d41d366-869a-11e7-8b66-858af8c2a42a.png) in the widget bar to open this visualization. Click on any grouped peak to look at its delta Rt vs Rt graph as shown.

![](https://user-images.githubusercontent.com/28925846/29772958-bb02c3fa-8c18-11e7-8efb-2763fc64535a.png) 

- Show Alignment Visualization (For All Groups): Click on ![](https://user-images.githubusercontent.com/28925846/29521026-51eac178-86a1-11e7-8050-7be9c8293676.png) in the widget bar for this visualization.  

![](https://user-images.githubusercontent.com/28925846/29772953-bad88ef0-8c18-11e7-83bb-818adbf7d86c.png)

- Show Alignment Polynomial Fit: Click on ![](https://user-images.githubusercontent.com/28925846/29552113-89fe53bc-8733-11e7-8e37-0b2a6979633a.png) in the widget bar for Poly fit alignment.

![](https://user-images.githubusercontent.com/28925846/29772952-ba8b43d4-8c18-11e7-852d-34db2bf20ac6.png)

The above graphs give a clear indication of how aligned/misaligned the peaks are. User may run alignment again with different parameters if required (or with a different algorithm).

### 8. Peak Detection  

Peak detection algorithm pulls the EICs, detects peaks and performs grouping and filtering based on parameters controlled by the user. The algorithm groups identical peaks across samples and calculates the quality score by a machine learning algorithm. Click on the _Peaks_ icon ![](https://user-images.githubusercontent.com/28925846/29552508-527c771e-8735-11e7-93a9-1b37029eb072.png) on the top to open the settings dialog.

There are 3 tabs for setting Peak Detection parameters:

#### Feature Detection Selection
![](https://user-images.githubusercontent.com/28925846/29773647-f8a92dea-8c1b-11e7-8bab-65733fa07fd4.png "Feature Detection Selection")  

First panel has the following parameters:

**Automated Feature Detection**- This is one of the two strategies for finding peaks. Automated search creates thousands of mass slices across the whole m/z and retention time space to find all peaks present in the sample. This strategy is used when looking for new/unknown metabolites in the samples.

- Mass Domain Resolution- This value defines the m/z range of every mass slice in parts per million
- Time Domain Resolution- This value defines the scan range (or retention time range) of every mass slice
- Limit Mass Range- User can limit the automated search to a range of m/z according to their requirements
- Limit Time Range- User can limit the automated search to a retention time range according to their requirements

**Compound Database Search**- Database search is used to search for compounds listed in the reference file using their m/z information. For better accuracy, retention time information can also be used for the search. 

- Select database- Select a desired reference file for the search from the drop-down list
- EIC Extraction Window- Provide a ppm buffer range to all compound masses. A larger window is useful for processing low resolution data. The window should be smaller for high resolution data to reduce noise.
- Match Retention time- Enable/disable use of retention time information along with m/z to perform database search. Compounds can have different retention times in every experiment, therefore this option should only be checked if the reference file is specific to the experiment and the sampled used. Enter the time buffer in the accompanying box.
- Limit Number of Reported Groups Per Compound- Multiple groups can be annotated as the same compound, especially when retention time is not taken into consideration for the search. User can set the value to only report X best groups according to their rank. The group rank formula will be discussed later in the tutorial.

**Match Fragmentation**- This panel is activated for MS/MS data

**Report Isotopic Peaks**- Check this box to find and report isotopic peaks for labelled data.

To perform peak detection with reference, check the box next to _Compound Database Search_ and choose the appropriate database. The _EIC Extraction Window_ should be set according to the instrument's resolving power. Select the _Match Retention Time_ option if you wish to search for compounds using both the m/z ratio and rt value given in the database. In case of a generic database, searching by retention time is not recommended.   

#### Group Filtering  
![](https://user-images.githubusercontent.com/28925846/29773646-f89a8786-8c1b-11e7-9347-5dd7ff0ef7bf.png "Group Filtering")

After grouping is done, groups that do not fulfill the criteria shown above are filtered out.

- Minimum Peak Intensity- Groups with no peak intensities above this threshold are filtered out. The drop-down list beside the input box defines how intensity is calculated. Different methods of intensity calculation are known as quantitation types. The slider below can be adjusted to change the minimum percentage of peaks per group that must pass the threshold (minimum number of peaks is 1).

- Minimum Quality- Quality of peaks is calculated using a machine learning algorithm. Groups with no peak qualities above this threshold are filtered out. The slider below can be adjusted to change the minimum percentage of peaks per group that must pass the threshold (minimum number of peaks is 1).

- Minimum Signal/Blank Ratio- Signal/Blank ratio is the ratio of peak intensity over maximum intensity observed in blanks. Groups with no peaks above this threshold are filtered out. The slider can be adjusted to change the minimum percentage of peaks per group that must pass the threshold (minimum number of peaks is 1). This helps in filtering out peaks that are also present in blanks. 

- Minimum Signal/Baseline Ratio- Signal/Baseline ratio is the ratio of peak intensity over baseline value for that peak. Baseline calculation is used to filter out noise in the signal and will be discussed later in the tutorial. The slider can be adjusted to change the minimum percentage of peaks per group that must pass the threshold (minimum number of peaks is 1). 

- Minimum Peak Width- Peak width is equal to the number of scans that a peak is spread over. Groups with no peak widths above this threshold are filtered out. Spurious signals can be filtered out using this option.

- Peak Classifier Model File- This is the default model that is used by the machine learning algorithm for classifying peaks according to their quality.

Change the settings according to the data and click on _Find Peaks_ to run peak detection. For beginners, performing peak detection with default values at first is recommended. User may then adjust the settings depending on their results.

#### Peak Table

![](https://user-images.githubusercontent.com/28925846/29775112-8ff05c46-8c21-11e7-8132-15588a3829c3.png "Peak Table")

Groups information obtained after Peak Detection is stored and displayed in the form of a Peak table with a row representing a group and its corresponding features in columns. User can show/hide the peak table by clicking on ![](https://user-images.githubusercontent.com/28925846/29773645-f87137d2-8c1b-11e7-9435-108f4cfa6cd7.png) on the widget bar.

**Peak Table Features**
Following are the different features/columns in a peak table:

- _#_- is the serial number for a group
- _ID_- Group ID is assigned according to the search mode used during peak detection. In case of Automated search, groups are named by their m/z and RT values separated by '@' sign. For example, ID for a group with 230.2 m/z and 1.89 RT will be given as '230.2@1.89'. In case of Database search, groups are annotated as a compound from the reference file. For example, 'malate'.
- _Observed m/z_- is the median m/z of the group.
- _Expected m/z_- is the m/z value provided in the reference file for the compound represented by the group. This field is populated only in case of Database search.
- _rt_- is the median RT of the group.
- _rt delta_- is the difference between expected RT from the reference file and the observed RT. This field is set to -1 in case of Automated Search.
- _#peaks_- is the number of peaks in the group.
- _#good_- is the number of good peaks in a group. A good peak is defined as one with its quality score above the defined threshold in Peak Detection dialog.
- _Max Width_- is the maximum peak width in a group. Peak width is defined as the number of scans over which a peak is spread.
- _Max AreaTop_- is the maximum peak AreaTop intensity in a group. AreaTop is one of the quantitation types used to represent peak intensity in El-MAVEN. Read more about the different quantitation types [here](). 
- _Max S/N_- is the maximum peak signal/noise ratio in a group.
- _Max Quality_- is the maximum peak quality score in a group.
- _Rank_- is the group rank. The formula and parameters involved have been explained [here]().

**Peak table Menu Bar**
![](https://user-images.githubusercontent.com/28925846/29775111-8fd4a1ae-8c21-11e7-9290-6a96a5655b8d.png)

Multiple groups can be annotated as the same compound especially when retention time information is not used during Database search. The peak table provides options for filtering, comparing or exporting data from the table. Following are the different menu options available in the peak table:

- ![](https://user-images.githubusercontent.com/28925846/29773641-f86b52d6-8c1b-11e7-963c-270cba56b802.png) - This is the 'Switch between group and peak views' button. Switching to Peak view displays only Peak information. This includes group number, group ID, Expected m/z, Observed m/z, rt and intensity of all peaks in the group with sample names as the respective column headers. Peak intensity cells are colored based on their relative values in a group. Highest intensity value has the lightest color and vice-versa.
![](https://user-images.githubusercontent.com/28925846/29775258-1a42b114-8c22-11e7-9952-ed6f69f089d3.png)

- ![](https://user-images.githubusercontent.com/28925846/29773640-f86b261c-8c1b-11e7-95ae-6d03796a2094.png "Mark Group as Good") - 'Mark Group as Good' is used to manually curate selected peaks as 'good'. User can also press 'G' on their keyboard for the same. Manual curation has been described [here]().
![](https://user-images.githubusercontent.com/28925846/29877213-9e839c7c-8dbc-11e7-90fd-7f6f24629734.png)

- ![](https://user-images.githubusercontent.com/28925846/29773644-f86cd37c-8c1b-11e7-85e9-41809b405f77.png "Mark Group as Bad") - 'Mark Group as Bad' is used to manually reject peaks by marking them as 'bad'. User can also press 'B' on their keyboard for the same. Manual curation has been described [here](). 
![](https://user-images.githubusercontent.com/28925846/29877301-d7033904-8dbc-11e7-9c1d-e20ed92b2662.png)

- ![](https://user-images.githubusercontent.com/28925846/29773642-f86b8008-8c1b-11e7-92c8-311cf5dc8be5.png "Train Neural Net") - 'Train Neural Net' is used to retrain the neural net algorithm to recognize good/bad peaks. User manually curates 100 peaks to train the algorithm.
- ![](https://user-images.githubusercontent.com/28925846/29773639-f83cfada-8c1b-11e7-8d61-06de71daaf42.png "Delete Group") - 'Delete Group' deletes the selected group(s) from the peak table. 
- ![](https://user-images.githubusercontent.com/28925846/29773638-f810ad18-8c1b-11e7-8c48-7b028249b36d.png "Scatter Plot") - 'Show Scatter Plot' opens the Scatter plot widget used to compare different cohorts via Scatter plot and Volcano plot.

The remaining are export options and will be detailed in the [Export](https://github.com/ElucidataInc/ElMaven/wiki/Introduction-to-ElMaven-UI#export-options) section.

#### Statistics Module  

El-MAVEN comes equipped with a statistics module for comparing data across different cohorts. User can set the sample cohorts either by editing the Set column in the Sample space, or upload a meta file with sample and cohort names as detailed above under the "Sample space Menu" section.

The statistics module can be accessed through the Peak Table menu.  
![image](https://user-images.githubusercontent.com/28925846/38939042-a52afe60-4344-11e8-8a97-a5d828b7a49b.png)

- _Set1_/_Set2_- Select two cohorts to be compared
- _Min Log2 Fold Diff_- Fold difference is a measure of how much the intensity of a group changes from one cohort to another. User can set the minimum threshold for this value in log(base 2) format.  
- _Min Intensity_- Groups with all peak intensities less than this value will be filtered out from the comparison process.  
- _p value_- A t-test is performed to find if the intensity distributions of the two selected cohorts are significantly different from each other. This test returns a p-value indicating how significantly different a group behaves between the two cohorts. A lower p-value shows higher significance.  
- _Set Missing Values_- User can set the default intensity value to be used in case the group is missing from a sample.  
- _Min. Good Sample_- Groups should have a minimum number of good peaks (based on peak quality score) to be considered for comparison.  
- _FDR Correction_- False discovery rate is the expected proportion of false positives in a test. There are a number of ways to correct for false positives. ([Read More](http://nebc.nerc.ac.uk/courses/GeneSpring/GS_Mar2006/Multiple%20testing%20corrections.pdf))  
- _Compare Sets_- Click to get comparison results.  

_Compare Sets_ opens the scatter plot by default  
![](https://user-images.githubusercontent.com/28925846/39074185-137a9ae0-450e-11e8-845f-160d0df2524d.png)  

- ![image](https://user-images.githubusercontent.com/28925846/39097144-0fe3b718-4676-11e8-88bb-4a932f0482be.png)- Zoom out of the plot.  
- ![image](https://user-images.githubusercontent.com/28925846/39097160-6cc56490-4676-11e8-9427-baeed4cefa49.png)- Opens the Compare samples dialog again to adjust settings.  
- ![image](https://user-images.githubusercontent.com/28925846/39097175-8f733a80-4676-11e8-8f55-f5ab3c21f6f0.png)- Scatter Plot- The axes represent the average peak intensity (Peak Height) for sample 1 and 2 respectively. Each bubble is a group. The bubble size represents fold change between the samples. The significance (or p-value) of the fold change is represented by the bubble color. Red and blue signify higher intensity in sample 1 and 2 respectively. Opaqueness of the bubble represents the significance (or inverse of p-value) of the fold change between cohorts.  
- ![image](https://user-images.githubusercontent.com/28925846/39097866-bc0f8a72-467f-11e8-939b-8e75b3ddc61f.png)- Volcano Plot- The axes represent Fold change and significance of fold change respectively. Red and blue bubbles represent positive and negative fold change.  
- ![image](https://user-images.githubusercontent.com/28925846/39098175-836f56de-4684-11e8-90cd-9934e26f70bf.png)- Delete- Delete a data point from the graph.  
- ![image](https://user-images.githubusercontent.com/28925846/39098196-b7ba09b6-4684-11e8-8916-735e17e19422.png)- Scatter Plot Table- A separate Peak table is created with all filtered groups being used for statistical analysis. User can also export these in a CSV or JSON.  

#### Export options

User can either save the state of the project or export only relevant data from the peak table. These are the different export options available in El-MAVEN:

![](https://user-images.githubusercontent.com/28925846/29774399-edf408fe-8c1e-11e7-90d8-07640c60f734.png)
- _Save Project As_- This option is available in the File menu. It saves all peak tables and current settings in a .mzroll file. On loading the .mzroll file, all sample files are uploaded and the peak tables and EIC are available. If the user wishes to save only certain Peak Tables, they can click ![](https://user-images.githubusercontent.com/28925846/29774397-edf1f3de-8c1e-11e7-8f93-0e4313656c93.png) on top of the Peak table(s). This will only store that specific peak table instead of all.
- _Generate PDF Report_- This option is available on top of the Peak Table ![](https://user-images.githubusercontent.com/28925846/29774398-edf2ece4-8c1e-11e7-9d12-663fd692c925.png). It saves all EICs with their corresponding bar plots in a PDF file.
- _Export Groups to SpreadSheet(.csv)_- This option is available on top of the Peak Table ![](https://user-images.githubusercontent.com/28925846/29774400-edf6a348-8c1e-11e7-9afd-993c0c5cffdc.png). You can choose to export the whole table or a subset of the data. There are 4 possible selections- export only selected groups, export all groups, export only good groups or export only bad groups. The data is stored in a comma separated file.
![](https://user-images.githubusercontent.com/28925846/29774396-edf1b3a6-8c1e-11e7-84d6-a4b286557bf9.png)
- _Export EICs to Json'_- This option is available on top of the Peak Table ![](https://user-images.githubusercontent.com/28925846/29774395-edf0fd1c-8c1e-11e7-8669-70ad1d08ccb7.png). It exports all EICs to a Json file. 
