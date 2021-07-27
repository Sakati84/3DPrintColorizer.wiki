# Hardware setup

## Printing the parts
First print the STL files located in the [Hardware folder](https://github.com/Sakati84/3DPrintColorizer/tree/main/Hardware). Right now only the files for an Ender 3 (or similar Ender 3 clone) are provided. It´s advised to print all the files with a brim so they are perfectly flat and don´t topple over while printing.

For working with 6 colors you need to print 6 pen caps, the pen rack, the pen holder arm and one of the pen holders.

For the pen holder part you can choose between a variant for Sharpies only and one for Sharpies, Amazon Basics Markers and Shuttle Art Markers. The later one is a little bit lose for Sharpies so it´s advised to use the first one if you only want to use Sharpie markers.

![](Images/PartOrientation.PNG)  
*recommended printing orientations*

## Preparing the pens
To prepare the sharpies for printing, place the end cap on the back of the pen. The cap should hold the pen tightly and don´t slip of easily.

![](Images/PenCap.jpg)  
*pen with end cap*

## Mounting the pen holder
You need to mount the pen holder to your extruder head first. To do so you need to unscrew the 2 screws shown in the picture.

![](Images/Setup1.jpg)  
*location of the screws*

Now put the mounting part in place and screw everything back in. After that you can mount the pen holder to the mounting arm with 3 M2 screws.

![](Images/Setup2.jpg)  
*mounted pen arm*

![](Images/Setup3.jpg)  
*mounted pen holder*

Make sure the pen can slide in and out of the holder easily. If not you may need to sand down the piece a bit.

![](Images/Setup4.jpg)  
*pen in  pen holder*

![](Images/Setup5.jpg)  
*pen in  pen holder*

## Mounting the pen rack
The pen rack needs to be mounted to the upper t-slot profile of your printer. If you have an Ender 3 you should have 2 spare screws and corresponding t nuts you can use for that.
To reduce stress on the bowden cable it is advised to place the rack as far left as possible. 

![](Images/PenRack.jpg)  
*monted pen rack*

**Important:** when mounting the racket you need make sure that a pen sitting in the pen holder can be easily sliced in and out of the individual rack holders! If it doesn't fit perfectly just slightly unscrew the rack and reposition it until it fits.

![](Images/penPos1B.jpg)  
*first pen position*

![](Images/penPosLast.jpg)  
*last pen position*

## Tune Z-axis speed
When changing the pens the printhead needs to do a lot of Z-travel. Far more than it would normally do. To greatly speed up the printing/painting process it´s therefore advised to increase your printers Z-axis speed. For an Ender 3 this is done under *Control->Motion->Velocity->Vmax Z*. I did dozens of prints with the speed set to *25*. Higher speeds may very well also be possible but do this at your own risk. 

![](Images/VmaxZ.jpg)  
*Vmax Z set to 25*

> **Please Help:** Right now the parts are designed for an Ender 3 printer but adapting it to other printers should be fairly easy. If you design a different pen arm or rack for your printer please share your design by opening a pull request, contact my via 3dprintcolorizer@gmail.com or do a remix on the [Thingiverse page](https://www.thingiverse.com/thing:4918256).