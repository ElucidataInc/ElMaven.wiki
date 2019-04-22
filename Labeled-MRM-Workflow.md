This is a tutorial for processing LC/MSMS data files through ElMaven.

### Convert files to mzml/mzxml format using msConvert

msConvert is a command-line/ GUI tool that is used to convert between various mass spectroscopy data formats, developed and maintained by proteoWizard.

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

NOTE: It is important that Zlib compression is enabled by default in msConvert. ElMAVEN in its current form does not support Zlib compression. Make sure to uncheck "Use Zlib compression" box.

**Output**

msConvert can convert to an array of different formats but ElMaven primarily uses .mzXML and .mzML formats.

### Launch Maven
![](https://user-images.githubusercontent.com/31105033/29807145-1c7de60a-8c82-11e7-86c1-f53d8c6f308c.JPG)

### Set Global Settings

Global Settings can be changed from the Options dialog ![](). User will find different tabs like Instrumentation, File Import, Peak Detection, Isotope Detection etc.
![](https://user-images.githubusercontent.com/31105033/29807196-5be60dd6-8c82-11e7-8280-dd0071ddc5e8.JPG)

To know more about the functionality of different tabs and their settings, user can see the [Widgets page](https://github.com/ElucidataInc/ElMaven/wiki/Different-widgets-in-El-Maven-and-their-uses). Please be sure to set the desired settings before processing an input file.

### Load Samples

User can go to File in the Menu, click on _Load Samples|Projects|Peaks_ option in the File menu. Then navigate to the folder containing the sample data, select all .mzXML or .mzml files and click Open. A loading bar displays the progress at the bottom.
![](https://user-images.githubusercontent.com/31105033/29779454-3b31519c-8c30-11e7-9a5f-4f2c35380c4a.JPG)

When the samples have loaded, user should see a sample panel on the left side. If it is not displayed automatically, click on the Show Samples Widget button on the toolbar. ElMaven automatically assigns a color to every sample. User can select/deselect any sample by clicking the checkbox on the left of the sample name.
![](https://user-images.githubusercontent.com/31105033/29779455-3b3d85c0-8c30-11e7-89ef-027a7b36bf32.png)

### Compound Database

User can click on _Compounds_ option in the leftmost menu, navigate to the folder containing the standard database file, select the appropriate .csv file and click _Open_.
![](https://user-images.githubusercontent.com/31105033/29807262-b271e616-8c82-11e7-9136-43020c18a2fa.JPG)

This is a sample Compound Database:
![](https://user-images.githubusercontent.com/31105033/30161732-77842f36-93ef-11e7-8782-54c75d520d3b.PNG)
It lists polarity/ionization mode, metabolite & fragment information, m/z of precursor ion, m/z of product ion, and expected Retention Time of compounds.

**Marking Blanks**

The user can mark the blanks by selecting the blank samples from the list on screen, and clicking on the _Petri Dish_ icon in Samples menu.
![](https://user-images.githubusercontent.com/31105033/29875739-667383f6-8d8a-11e7-9dc7-763864e629eb.png)

Multiple blanks can be marked together. The blanks will appear black as shown in the image below:
![](https://user-images.githubusercontent.com/31105033/29875534-dadc4bc0-8d89-11e7-83b0-c02e2dbb5a74.JPG)


### Alignment

(missing)



### Exporting data files out of ElMaven

There are multiple export options available for storing marked peak data. User can either generate a PDF report to save the EIC for every metabolite, export data for a particular group in .csv format, or export the EICs to a Json file as shown below.
![](https://user-images.githubusercontent.com/31105033/29780575-e9373970-8c33-11e7-9807-31d4a06306f3.png)

User can select _All, Good, Bad or Selected peaks_ to export.
![](https://user-images.githubusercontent.com/31105033/29779468-3bc6e28e-8c30-11e7-9489-2dfca3ef8cae.png)

The _Export Groups to CSV_ option lets the user save the 'good'/'bad' labels along with the peak table. User also has the option to filter out rows that have a certain label while exporting the table.
Another option is to export the peak data in .mzroll format that can be directly loaded into ElMaven by clicking on the Load _Samples|Projects|Peaksoption_ in the File menu. For this, user go the File option in the menu bar, and click on _'Save Project'_.

![](https://user-images.githubusercontent.com/31105033/29780576-e93d083c-8c33-11e7-9c44-db900946a36c.png)

