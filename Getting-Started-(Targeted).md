Here is a quick guide to help you get started on ElMaven:  

### 1. Installation

ElMaven is available for Windows and Linux users. Follow the instruction manual linked below to download and set up ElMaven on your machine.  
Install on [Windows](https://elucidatainc.github.io/ElMaven/main/2016/02/12/windows-installation.html)  
Install on [Ubuntu](https://elucidatainc.github.io/ElMaven/main/2016/02/12/ubuntu-installation.html)  

### 2. Launch Application  
  
Double-click the ElMaven icon on your Desktop or select it from the Start menu. This will open two windows:  

![](http://i63.tinypic.com/s488z6.png "The application window")  
*Application window*  

![](http://i66.tinypic.com/dc3q5c.png "The log window")  
*Log window*  

You will work with the application window which has five main components- a menu bar, a toolbar on the top, a toolbar on the right (also called the widget bar), loading window on the left and workspace in the middle. Tables and plots will be displayed at the bottom when generated.  

### 3. Load sample files  

We will use a test dataset through the course of this guide. [Download](http://genomics-pubs.princeton.edu/mzroll/datasets/exampleProject.zip) the data and unzip the folder.  

![](http://i63.tinypic.com/v8k3nq.png "Load sample")  

Click on _Load Samples|Projects|Peaks_ option in the File menu. Navigate to the folder containing test data, select all .mzXML files and click _Open_. A loading bar displays the progress in the right hand corner.  

![](http://i65.tinypic.com/9rofbp.png "Sample Panel")  

When the samples have been loaded, you should see a sample panel on the left side. If it is not displayed automatically, click on the _Show Samples Widget_ button on the toolbar. ElMaven automatically assigns a color to every sample. You can select/deselect any sample(s) by clicking the checkbox on the left of the sample file name.  

### 4. Load reference file  

Reference file contains a list of metabolites with known mass/charge ratio and retention time. You can download a test file [here](http://s000.tinyupload.com/?file_id=71102501015852986613)  

![](http://i65.tinypic.com/14lloht.png "Load reference")  

Click on _Load Compound List_ option in the File menu. You should be taken to the ElMaven folder in _Program Files_ or you can navigate to the folder. Select the downloaded file and click _Open_.  

![](http://i64.tinypic.com/1zldws3.png "Compounds Panel")  

When the list has been loaded, you should see a compounds tab beside the samples panel on the left side. Clicking the tab will display the compounds and their corresponding values for mass/charge and retention time.  

### 5. Feature Detection  

Peak-feature detection can be performed by clicking on the _Peaks_ button in the top tool bar which will open the settings dialog.  

![](http://i64.tinypic.com/2ypivmc.png "User settings")  

Fill in the User settings for peak detection like shown. Select the checkbox beside _Compound Database Search_ and select the current reference file name from the drop down menu. The other options will be explained in detail in future tutorials. Finally, click on _Find Peaks_ button.  

![](http://i64.tinypic.com/1q4y0l.png "Chromatogram and peak data table")  

This will display the extracted ion chromatogram (EIC) with peaks marked by empty circles and a table at the bottom with expected and observed mass/charge (m/z) values, number of peaks etc for different compounds present in the samples.  

### 6. Peak grouping  

![](http://i68.tinypic.com/2qmg45i.png "Peak grouping")  

You can go through the compounds in the peak data table and mark the correctly annotated peaks as 'good' peaks and all misannotated peaks into 'bad' peaks using the options above the table header.  

### 7. Exporting the data  

![](http://i67.tinypic.com/2q0owlz.png)  

There are multiple options for exporting the data. The first highlighted button is _Generate PDF report_ to export the EICs of selected components. The second button is _Export Groups to Spreadsheet(.csv)_ to export the table in Comma Separated Value (CSV) format. This feature provides you the option to export all the data, only the selected data or to export a certain group of data (good/bad) like shown below.  

![](http://i64.tinypic.com/21ewzz9.png "Export to CSV")  

The last button is the _Export EICs to Json(.json)_ button to export the EICs in Json format.

Now that you are familiar with the basic features of the software, we suggest you go through the more detailed tutorials on processing [labeled]() and [unlabeled]() LCMS data. 