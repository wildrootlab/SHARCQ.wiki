### All of the following will be necessary to run the program:
* MATLAB (R2020 or more recent version is recommended)
* MATLAB Image Processing Toolbox
* This repository (download all code and data, add all folders and subfolders to your MATLAB path)
* The Allen Mouse Brain Atlas volume and annotations
  * (http://data.cortexlab.net/allenCCF/) Download all files from this link and add them to 'SHARCC-master'->'Atlas'->'Allen' folder
* Histology images of mouse brain slices with labeled cells
  * 'Images' Folder will contain 2 example sections for practice using GUI
  * Know the resolution (microns per pixel) of these images
  * TIFF format (either 1 compressed or 3 RGB channels)
  * Coronal, sagittal, or transverse section planes

![](https://user-images.githubusercontent.com/84092983/120025925-9a5e0600-bfae-11eb-8148-0d53945d2838.png)

*example coronal section image

* Cell Count (ROI coordinate) files
  * 'ROI Coordinates' Folder will already contain 2 example cell count data files for practice using GUI
  * .csv files generated from either hand or automatic cell counting of labeled cells
  * Must contain X,Y data (coordinates or point ROI) for each counted cell 
  * In FIJI (ImageJ) this can be accomplished by the "Multi-point" tool and then the "Analyze" -> "measure"

![](https://user-images.githubusercontent.com/84092983/120036617-a69d8f80-bfbd-11eb-910d-a47dfd0d10c3.png)

*FIJI cell count performed on section image using "Multi-point" tool

![](https://user-images.githubusercontent.com/84092983/120037026-33e0e400-bfbe-11eb-9a9e-34b25e94065d.png)

*Analyze->measure tool to obtain X,Y data for all cells counted in .csv format

**This program was tested with cell counts performed by hand but could accommodate automatic cell count functionality that is able to return the X,Y position on the image of each of the cells**

