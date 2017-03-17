In the code directory is a directory called demo. The directory contains a working example.
This working example includes all data required to run a single assessment and can be used for the purpose of training. It includes an example QGis project file, which if loaded in QGis loads all required files from the provided data set as layers into QGis. 
Open the file demo.qgs in your QGis installation. You will find a project with the layers:
* roi
* training_set
* Landsat8_B4
* Landsat8_B3
* Landsat8_B2

This is an example for Cologne using a Landsat 8 scene from 2015. Since usually a single band of a Landsat 8 scene has 100MB in size they have been spatially cropped to a total size of about 10MB. You can find the individual bands
in a subdirectory called satellite_images in form of three raster files with the file extension *.TIF corresponding to the spectral bands red, green and blue.
If you copied the code directory of SatEx to your QGIS plugin directory the SatEx Plugin should have been loaded
on start up of QGIS. Check for error messages in yellow in the canvas in case their was a problem loading the plugin it should be displayed there. If everything went fine you should notice to symbols in your toolbar with the SatEx in Red and Blue and named "Preprocessing" and "Classification".

Click on the "Preprocessing" icon, it should open the Preprocessing dialog which has three white text fields which can be edited. In the first text field Directory Landsat bands you have to specify the path to the Band directory. You can use the button with the three dots next to the text field to open a file browser to search for the directory.
Specify the satellite_images directory in the demo directory of the plugin. Please note that this directory should
always contain only satellite images and if you use multiple scenes they should have the same bands.
In the second textfield "Input ROI (shp)" you have to provide the location of the ROI vector, i.e. the region of interest this corresponds to the region in which the classification will take place. Specify here the roi.shp file in
the demo directory. 
In the last text field "Output (vrt)" you can specify the location and filename of the virtual raster tile the module will produce. If you tick the checkbox "Add result to canvas" the resulting output will be added to your QGIS layers. Finally run the module by clicking the OK Button. Close the dialog without running it via the Close Button.

Note: Depending on the machine you are using and the size of your ROI, the processing might take some time and during that time QGIS might be non-responsive. But for this small example should be rather quick.

You should end up with a virtual raster that contains all scenes and bands.

Click on the "Classification" icon and the Classification dialog should appear it contains four input fields.
In the first text field "Input raster" (*.TIF or .vrt) the location of the file to be classified has to be defined, i.e., the virtual raster tile resulting from the "Preprocessing" module, use the button with the three dots next to the text field to open a file browser to search for the file. In the second textfield "Training/Testing vector" (*.shp) you have to provide the location of the Training/Testing vector there is one in the demo directory called "training_set.shp". In the fourth text field "Class label column name" you have to specify the name of the column in your Training/Testing vector that holds the labels (numbers) of your classes in the case of this demo it is 'id'. The location and file name of the resulting raster file containing the class labels has to be specified. In case you want to remove small classification regions, e.g., consisting of only 4 pixels and merge these with the largest neighboring regions tick the option Sieve result for regions with pixels less than and specify the minimum number of pixels to remain in the output in the text field next to it. If you tick the checkbox Add result to canvas the resulting output will be added to your QGIS layers.

After the process has completed you should have a classified scene of Cologne.