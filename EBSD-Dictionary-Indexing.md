## EBSD Dictionary Indexing

**This help file is in progress (May 10, 2018)**

Dictionary Indexing, or DI for short, is a recently developed technique for diffraction pattern indexing that employs the complete pattern instead of extracting features from the pattern.  In the traditional Hough-based indexing for EBSD patterns, individual Kikuchi band orientations and locations are extracted from the pattern and then processed to extract interplanar or interzonal angles that are then compared against a lookup table.  In the DI approach, no feature extraction is performed and complete patterns are compared to simulated patterns; hence the need for a good forward model to predict patterns.

In the sections below, we attempt to describe the complete process of taking experimental patterns and indexing them using the **EMEBSDDI** program.  This process is somewhat involved since there are a lot of input parameters needed to make things work.

### Acquiring and preparing the data
This is the most crucial step for the whole DI approach. As you prepare to acquire your experimental data, you should add one step to your usual procedure, namely the acquisition of a single full size high quality pattern taken from near the center of your region of interest (ROI).  This means no binning, and likely a longer exposure time.  **It is important that you do not change any microscope settings after you acquire this reference pattern; if you do change things, then the detector parameters determined by the fitting routine will be incorrect.** 

So, the suggested experimental procedure is as follows:
- locate your ROI;
- set up all the parameters for your data acquisition;
- record a full high quality reference pattern (and store it in a separate file);
- set the proper binning and exposure time for your indexing run;
- and execute the run.  You can let the acquisition software index the patterns and generate an .ang or .ctf file, as usual; that way you can compare the DI results with the Hough-based indexing.

Dictionary indexing relies on the availability of experimental patterns, stored in some convenient format (so you **must** store **all** the patterns; make sure you have plenty of disk space to do so.  *EMsoft* supports the following data formats:
- *Binary:* this format was originally implemented to convert individual pattern files (jpeg, tiff or bmp) into a single file with extension .data. We do not recommend that this format be used, but if you really have no other way to convert thousands of pattern files to any of the formats below, then this will be your only remaining option.  Contact us to get a MatLab script that will generate the binary file for you.
- *TSLup1* and *TSLup2:* The EDAX/TSL pattern acquisition software allows you to export patterns in .up1 (1-byte per pattern pixel) or .up2 (2-bytes per pattern pixel) formats; *EMsoft* can read both file formats.
- *TSLHDF:* Recent versions of the EDAX/TSL acquisition software allow you to export the pattern to an HDF5 formatted file; this is really the preferred way of transporting pattern data, and *EMsoft* can readily read this format.
- *EMEBSD:* When the **EMEBSD** program is used with the *makedictionary* parameter set to 'y', then the output file will be an HDF5 file that can subsequently be read by the indexing program.
- *BrukerHDF:* Recent versions of the Bruker acquisition program can export HDF5 files that can be read by EMsoft.

At the time of writing of this document (May 2018), there is no option to read any of the Oxford/Aztec output formats, except for the individual pattern files after they have been assembled in the *Binary* format described above. 

### Computing the master pattern 
For each of the phases present in your sample, you need to compute a master pattern using the **EMMCOpenCL** program (with the correct sample tilt , microscope voltage, and crystal structure) followed by the **EMEBSDmaster** program for the actual master pattern.  You will use these files as input to the indexing program.  Details of these programs can be found in other help pages; there is also a worked out example available.

### Fitting the detector parameters
This step is very important and makes use of the reference pattern that you recorded earlier.  Details of the process are described on a separate help page.

### Set up the DI parameters
The **EMEBSDDI** program takes a lot of parameters via the usual name list mechanism; execute the following command:
```fortran
EMEBSDDI -t
```
to generate the template file, which will have the following content (broken up into blocks with explanations for clarity):
```fortran
 &EBSDIndexingdata
! The line above must not be changed
!
! The values below are the default values for this program
!
!###################################################################
! INDEXING MODE
!###################################################################
!
! 'dynamic' for on the fly indexing or 'static' for pre calculated dictionary
 indexingmode = 'dynamic',
!
```
The *indexingmode* can take two values: *dynamic* or *static*; in static mode, the program will use an existing dictionary file created by the **EMEBSD** program. This mode is only recommended if you have a lot of data sets to index and they all have the same detector parameters (for instance, multiple slices from a FIB experiment).  This requires a computer with a lot of memory (many tens of Gb of RAM, and lots of disk space).  In the dynamic indexing mode, the dictionary patterns will be generated on-the-fly during the indexing process.
```fortran
!###################################################################
! DICTIONARY PARAMETERS: COMMON TO 'STATIC' AND 'DYNAMIC'
!###################################################################
!
! do you want Email or Slack notification when the run has completed?
 Notify = 'Off',
! height of data set in pattern input file
 ipf_ht = 100,
! width of data set in pattern input file
 ipf_wd = 100,
! define the region of interest as x0 y0 w h;  leave all at 0 for full field of view
! region of interest has the point (x0,y0) as its lower left corner and is w x h patterns
 ROI = 0 0 0 0,
! X and Y sampling step sizes
 stepX = 1.0,
 stepY = 1.0,
! number of top matches to keep from the dot product results
 nnk = 50,
! number of top matches to use for orientation averaging
 nnav =  20,
! number of top matches to use for Orientation Similarity Map computation
 nosm = 20,
! to use a custom mask, enter the mask filename here; leave undefined for standard mask option
 maskfile = 'undefined',
! mask or not
 maskpattern = 'n',
! mask radius (in pixels, AFTER application of the binning operation)
 maskradius = 240,
! hi pass filter w parameter; 0.05 is a reasonable value
 hipassw = 0.05,
! number of regions for adaptive histogram equalization
 nregions = 10,
```
The parameters in this block are common to dynamic and static indexing modes.  Since the final output of indexing is usually an inverse pole figure (ipf) map, you must specify the ipf width and height (in pixels) for the complete data set; let's say that our data region is 600x400 pixels.  You can then select a sub-region via the *ROI* parameter, which has four integers; if all integers are set to 0, then the complete 600x400 ipf is indexed. If the integers are 60 100 200 200, then a square area of 200x200 pixels is selected with one corner located at the point (60,100).  The sampling step size is next and is specified in microns.  The next three integers (*nnk*, *nnav*, and *nosm*) define, respectively, how many of the top matches should be kept in the output file (typically 30-50 would be ok); how many of the top matches should be used to generate an IPF with orientations averaged over the top *nnav* matches; and how many top matches should be used to generate the orientation similarity map (OSM).  Then the user can specify the filename for an optional mask file; this is an experimental option in which one can define an arbitrary mask to be applied to the patterns before indexing.  For details of the file format, see at the bottom of this help page.  If *maskpattern* is set to 'y', then a circular mask of radius *maskradius* will be applied before indexing; this can be used to exclude the outer portion of the patterns.  Finally, the *hipassw* and *nregions* parameters define the preprocessing parameters for the high pass filtering and adaptive histogram equalization steps that all patterns (both experimental and simulated) undergo before indexing.  See the manual page for the **EMEBSDDIpreview** program for an explanation on how to determine these parameters.
```fortran
!###################################################################
! ONLY SPECIFY WHEN INDEXINGMODE IS 'DYNAMIC'
!###################################################################
!
! number of cubochoric points to generate list of orientations
 ncubochoric = 100,
! distance between scintillator and illumination point [microns]
 L = 15000.0,
! tilt angle of the camera (positive below horizontal, [degrees])
 thetac = 10.0,
! CCD pixel size on the scintillator surface [microns]
 delta = 50.0,
! number of CCD pixels along x and y
 numsx = 640,
 numsy = 480,
! pattern center coordinates in units of pixels
 xpc = 0.0,
 ypc = 0.0,
! angle between normal of sample and detector
 omega = 0.0,
! minimum and maximum energy to use for interpolation [keV]
 energymin = 10.0,
 energymax = 20.0,
! energy averaging method (0 for exact, 1 for approximate)
 energyaverage = 0,
! spatial averaging method ('y' or 'n' ;can't be used with approximate energy average)
 spatialaverage = 'n',
! incident beam current [nA]
 beamcurrent = 150.0,
! beam dwell time [micro s]
 dwelltime = 100.0,
! binning mode (1, 2, 4, or 8)
 binning = 1,
! intensity scaling mode 'not' = no scaling, 'lin' = linear, 'gam' = gamma correction
 scalingmode = 'not',
! gamma correction factor
 gammavalue = 1.0,
!
```

```fortran
!###################################################################
! INPUT FILE PARAMETERS: COMMON TO 'STATIC' AND 'DYNAMIC'
!###################################################################
!
! name of datafile where the patterns are stored; path relative to EMdatapathname
 exptfile = 'undefined',
! input file type parameter: Binary, EMEBSD, TSLHDF, TSLup1, TSLup2, OxfordHDF, OxfordBinary, BrukerHDF
 inputtype = 'Binary',
! here we enter the HDF group names and data set names as individual strings (up to 10)
! enter the full path of a data set in individual strings for each group, in the correct order,
! and with the data set name as the last name; leave the remaining strings empty (they should all
! be empty for the Binary and TSLup1/2 formats)
 HDFstrings = '' '' '' '' '' '' '' '' '' '',
!
```

```fortran
!###################################################################
! OTHER FILE PARAMETERS: COMMON TO 'STATIC' AND 'DYNAMIC'
!###################################################################
!
! temporary data storage file name ; will be stored in $HOME/.config/EMsoft/tmp
 tmpfile = 'EMEBSDDict_tmp.data',
 keeptmpfile = 'n',
! output file ; path relative to EMdatapathname
 datafile = 'undefined',
! ctf output file ; path relative to EMdatapathname
 ctffile = 'undefined',
! average ctf output file ; path relative to EMdatapathname
 avctffile = 'undefined',
! ang output file ; path relative to EMdatapathname [NOT AVAILABLE UNTIL RELEASE 3.2!!!]
! angfile = 'undefined',
! euler angle input file
 eulerfile = 'undefined'
```
```fortran
!###################################################################
! ONLY IF INDEXINGMODE IS STATIC
!###################################################################
!
 dictfile = 'undefined',
!
```

```fortran
!###################################################################
! ONLY IF INDEXINGMODE IS DYNAMIC
!###################################################################
!
! master pattern input file; path relative to EMdatapathname
 masterfile = 'undefined',
!
```
```fortran
!###################################################################
! SYSTEM PARAMETERS: COMMON TO 'STATIC' AND 'DYNAMIC'
!###################################################################
!
! number of dictionary files arranged in column for dot product on GPU (multiples of 16 perform better)
 numdictsingle = 1024,
! number of experimental files arranged in column for dot product on GPU (multiples of 16 perform better)
 numexptsingle = 1024,
! number of threads for parallel execution
 nthreads = 1,
! platform ID for OpenCL portion of program
 platid = 1,
! if you are running EMEBSDDI, EMECPDI, EMTKDDI, then define the device you wish to use 
 devid = 1,
! if you are running EMEBSDDImem on multiple GPUs, enter their device ids (up to eight) here; leave others at zero
 multidevid = 0 0 0 0 0 0 0 0,
! how many GPU devices do you want to use?
 usenumd = 0,
 /
```



## Format for optional mask file





