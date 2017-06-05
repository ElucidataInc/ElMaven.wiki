This is a detailed guide for targeted peak picking from unlabeled LCMS data with ElMaven. Using this protocol, you can identify and quantify metabolites with known m/z and retention time values. We advise you to go through our Getting Started guide to learn the basics (loading the sample, exporting data, etc). Following is the general workflow involved in ElMaven:  

![](http://i64.tinypic.com/xkzsrt.png)  
*ElMaven Workflow. Peak detection, alignment, grouping and scoring are done multiple times for best results. Data from two different sample sets can be compared using visualization tools and easily exported to other formats.*  

### 1. Load Sample  

Load all the .mzXML files into ElMaven. If your data has blank samples, select them and _Set as a blank sample_ as depicted below. Click on the _Show Samples Widget_ on the right toolbar in case the sample list is not visible.  

![](http://i63.tinypic.com/2moulnd.png "Setting blanks")  

The dataset provided does not have blanks and this is for demonstration purposes only.  

### 2. Load Compound Database  

Load the compound database file (.csv) into ElMaven. Click on the _Show Compounds Widget_ on the right toolbar to view the compounds panel.  

![](http://i63.tinypic.com/978wp3.png "Compounds panel")  

### 3. Alignment  

Multiple runs in LCMS can lead to a drift in retention time across samples. Alignment of the samples corrects for that drift. To perform alignment, click on the _Align_ button on the top tool bar as shown.  

![](http://i63.tinypic.com/208w6j7.png "Alignment settings")  

You will see a dialog box for alignment settings. The first panel is for group selection criteria. 'Group' here refers to the set of LCMS peaks caused by a particular metabolic ion in all the samples. Groups with high quality peaks are used for alignment purposes.  

The first entry in the panel, _Group must contain at least [X] good peaks_, defines the least number of samples that should have a particular peak to consider that peak group for alignment. Therefore its value should not exceed the number of samples in your experiment. The second input limits the total number of groups in an alignment. Setting too high a number increases the computation time while too low a number might lead to missing important peak groups. The default value of 1000 is considered appropriate for most experiments. Third entry is _Peak Grouping Window_ which controls the number of scans required to get the most accurate peaks. Enter a high number if the reproducibility is low to ensure best results.  

The next panel is for _Peak Selection_ settings. The _Minimum Peak Intensity_ values depends on the instrumentation. _Minimum peak S/N ratio_ is the minimum signal to noise ratio of your experiment and _Minimum Peak Width_ is the least number of scans to be considered to evaluate the width of any peak. In this tutorial we are performing targeted feature detection, so choose the _Compound Database Search_ algorithm and then choose an appropriate database from the next drop-down menu.

In the _Alignment Algorithm_ panel, fill in the number of times ElMaven should fit a model to the data in order to align it. The polynomial degree is the degree of the non-linear model. Recommended settings are entered by default. Click the _Align_ button at the bottom.  

#### Alignment Analysis  
![](https://cloud.githubusercontent.com/assets/28699913/26784246/3f4e70aa-4a1a-11e7-813d-b5147fd0d8eb.PNG "Alignment analysis")  

An alignment graph is created after the process is complete that plots the deviation in retention time across samples against the retention time. You can also see the extracted ion chromatogram for all samples at a particular retention time. To make sure the alignment has been done properly, enter an m/z value in the top-right text box and look for peaks in the EIC. If no peak is visible, zoom out by clicking on the magnifying glass icon above the EIC panel. The ppm(parts per million) window beside the m/z text box reflects the mass accuracy of the instrument. Increase the value in the ppm window if there are still no peaks visible. Contrary to this, if there is too much noise in the data, decrease the value in the ppm window and check again.  

The circles on top of the EIC indicate the quality of the peak. Greater the size, higher the peak quality.  

You can also see a bar graph above the EIC. By default, it shows the Area Top or average intensity of the top three points of a peak. You can also depict the Peak Area, retention time, quality etc of the peak by setting the appropriate option in the drop-down menu in the top-right corner.  

Repeat the process for a few m/z values and look how well the peaks have been aligned. Failing which, you are suggested to change the alignment settings, in particular the grouping window size and peak intensity, and perform the alignment again. After successful alignment of the samples you may save your workspace as a .mzroll file from the File menu for future use.  

### 4. Peak Detection  

Peak detection is performed after alignment to find more peaks/features. The algorithm groups identical peaks across samples and calculates the quality score by a machine learning algorithm. Click on the _Peaks_ icon on the top toolbar and it will open a Peak Detection settings window.  

#### EIC Processing and Filtering  

![](http://i65.tinypic.com/k3yme.png "EIC Processing and Filtering")  

By default, the _EIC Processing and Filtering_ tab is open. Fill in the user settings in the _EIC Processing_ panel. There are three algorithms provided for EIC smoothing: 1)Savitzky-Golay- low-pass filter performs a least square fit for a small set of data to a polynomial and center of the fitted curve as a smoothed data point. It preserves the original shape and features of the signal better than most other filters ([Learn more](https://www.researchgate.net/publication/270819321_Smoothing_and_Differentiation_of_Data_by_Simplified_Least_Squares_Procedures)), 2)Gaussian- reduces noise and detail by averaging over neighborhood with the central pixel having higher weight. 
([Learn more](https://people.csail.mit.edu/asolar/papers/pldi276-chaudhuri.pdf)), 3)Moving Average- takes the simple average of all points over time therefore only used when there are no trends in the data. Least preferred method for smoothing ([Learn more](https://www.wavemetrics.com/products/igorpro/dataanalysis/signalprocessing/smoothing.htm))  

Specify the _EIC Smoothing Window_ size where larger values lead to greater smoothing. _Peak Grouping_ is used to define the rt window that should be used when grouping the peaks. The value would depend on the reproducibility of your experiment. Use a larger window size if there is more variability between samples.  

Fill in the settings for _Baseline Calculation_. ElMaven calculates a baseline for each EIC for signal/noise ratio and peak area calculations. For this it removes the top x% of data points in the original EIC and then smooths it based on the value of _Baseline Smoothing_. The value of x is input by the user in the _Drop top x% intensities from chromatogram_ text box.  

Fill in the settings for _Peak Scoring_. As mentioned earlier, a machine learning algorithm in ElMaven assigns a quality score to every peak based on the probability that it represents a genuine analyte. The parameters can be redefined to allow the user to modify the scoring without retraining the algorithm. If there is a training model file available for the data, you can load it as a _Peak Classifier Model File_. Enter the _Min Peak Intensity_ below which the peaks cannot be quantified reliably. For _Peak Width_, enter the desired scanning rate to distinguish peak from baseline and noise. Higher value leads to broader peaks. _Min Signal/Blank Ratio_ helps reduce noise by eliminating peaks that are also present in the blank. Similarly, _Min Signal/Baseline Ratio_ is to eliminate noise in the signal itself. For _Min Good Peak/Group_, enter a value less than or equal to the number of samples being analyzed. It defines the minimum number of samples in a group that have a peak at a particular m/z and rt combination.  

#### Feature Detection Selection  

![](https://cloud.githubusercontent.com/assets/28699913/26775008/9502403c-49f0-11e7-9c1b-b5a64d6faa7b.PNG)  

Open the _Feature Detection Selection_ tab and check the box next to _Compound Database Search_. Choose the appropriate file from the _Select Database_ drop-down list to be used for identification of compounds. Use the _EIC Extraction Window +/- PPM_ and _Match Retention Times_ options to set the allowed deviation from m/z and rt values provided in the compounds file. The EIC Extraction value should be set according to the instrument's resolving power.The Rt value should be set to adjust for day to day variability in the chromatography. You can provide a higher limit to the number of groups identified for a particular compound using the _Limit Number of Reported Groups per Compound_ option. Make sure to keep the number less than the number of samples files.  

The _Match Fragmentation_ panel is currently under work for LC/MS/MS data processing.  

Check the _Report Isotopic Peaks_ box if you have labeled data. We will cover Isotope detection in a future tutorial. Click on _Find Peaks_ to perform Peak Detection.  

#### Manual verification  

![](http://i66.tinypic.com/10yi7bl.png)  
*Peak table generated has compound names with their observed and expected m/z and retention time values. Values in the rt delta column depend on _Match Retention Time_ value (2 min in this example) provided in the settings. The dashed red line depicts the expected retention time for that compound*  

Multiple peak groups are frequently reported for one compound. These groups vary in their m/z and rt values from the compound database. The peaks need to be manually scored as 'good' or 'bad' after inspection of their EIC.  

Sort the table by compound name and view the EIC for every compound. ElMaven will automatically zoom into close to the expected retention time (marked by a dashed red line). You can zoom out by clicking on the magnifying glass icon above the EIC window. For every low-quality peak group, select the group and click on the orange X above the peak table to mark the group as 'bad' to avoid using it for subsequent analysis. Conversely, click on the blue check mark above the peak table to mark high-quality peak groups as 'good'. The control will automatically fall onto the next row and the corresponding EIC will be displayed to make the scoring process faster.  

There are multiple export options available for storing peak data as shown above. You can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in .csv format, or export the EICs to a Json file. Another option is to export the peak data in .mzroll format that can be directly loaded into ElMaven by clicking on the _Load Samples|Projects|Peaks_ option in the _File_ menu. The _Export Groups to CSV_ option lets you save the 'good'/'bad' labels along with the peak table. You also have the option to filter out rows that have a certain label while exporting the table.