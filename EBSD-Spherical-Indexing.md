## EBSD Spherical Indexing [new in 4.3]

***Please note that an extensive tutorial for dictionary indexing can be obtained in the Complete Examples section ([item 7](https://github.com/EMsoft-org/EMsoft/wiki/Dictionary-Indexing-Example)) of this wiki collection. Except for the very last step, Spherical Indexing and Dictionary Indexing use the same workflow.***

Spherical Indexing, or *SphInx* for short, is a new technique for diffraction pattern indexing that employs the complete pattern instead of extracting features from the pattern.  In the traditional Hough-based indexing for EBSD patterns, individual Kikuchi band orientations and locations are extracted from the pattern and then processed to extract interplanar or interzonal angles that are then compared against a lookup table.  In the SphInx approach, no feature extraction is performed and complete patterns are compared to simulated patterns; hence the need for a good forward model to predict patterns.

In the sections below, we describe how SphInx differs from the Dictionary Indexing (DI) technique.  There are many similarities between the two but also important differences.  To the extent possible, we have kept the input namelist files for both programs identical, with only a few extra parameters for SphInx.  There is also a standalone C++ version of EMSphInx that does not require the complete EMsoft machinery (although you will still need to compute an EBSD master pattern in order to index patterns).  The present wiki page deals only with the f90 version of the *EMSphInx* program.


### Spherical Indexing
The EBSD master pattern represents the BSE intensity on a spherical surface, commonly known as the Kikuchi sphere.  The indexing process makes use of the Spherical Harmonic Transform (SHT), which decomposes a function on the 2-sphere into a sum of spherical harmonic functions.  These functions depend on two spherical angles (lattitude <img src="https://latex.codecogs.com/svg.latex?\theta"> and longitude <img src="https://latex.codecogs.com/svg.latex?\phi">) as well as the <img src="https://latex.codecogs.com/svg.latex?\ell"> and <img src="https://latex.codecogs.com/svg.latex?m"> indices that label the order of the harmonics.  The maximum order <img src="https://latex.codecogs.com/svg.latex?\ell"> used for the SHT is known as the *bandwidth* of the transform; we represent this value by <img src="https://latex.codecogs.com/svg.latex?b">.

The SHT can also be used to compute the cross-correlation of two functions on the 2-sphere, in the same way that the regular Fourier transform can cross-correlate two functions in a Cartesian 2D or 3D frame. While the regular cross-correlation results in the translation vector that maximizes the correlation value, for the SHT-based cross-correlation the outcome is the 3D rotation (typically in the form of Euler angles) that maximizes the correlation value. In other words, the rotation that must be carried out to one function to maximize the similarity with a second function.  In spherical indexing, the reference function is the SHT of the EBSD master pattern, and the second function is the SHT of an experimental EBSD pattern after back-projection onto the 2-sphere.  The result of the cross-correlation is a 3D grid of values in Euler space; the Euler triplet corresponding to the maximum cross-correlation value is then the rotation that brings the master pattern into coincidence with the experimental pattern, i.e., the orientation of the experimental pattern.

To maintain the integration with the other *EMsoft* programs, the *EMSphInx* program takes almost the same name list input file as the dictionary indexing program *EMEBSDDI*; the name list file for the C++ implementation is also very similar.  We refer to the wiki page for the dictionary indexing program as well as the dictionary indexing tutorial paper for a complete description of most of the input parameters.  Below, we only discuss in detail the additional parameters needed for spherical indexing.

### Set up the DI parameters
The **EMSphInx** program takes a lot of parameters via the usual name list mechanism; execute the following command:

```fortran
EMSphInx -t
```
to generate the template file. This file has the following parameters:

```fortran
 &SphInxNameList
! The line above must not be changed
!
! The values below are the default values for this program
!
!###################################################################
! INDEXING PARAMETERS
!###################################################################
!
! spherical harmonic bandwidth [of the form (1 + 3^p * 5^q * 7^r * 11^s)/2, with p,q,r,s >= 0 integers]
! some reasonable values are: 53, 63, 68, 74, 88, 95, 113, 122, 123, 158, 172, 188, 203, 221, 263, 284, 313
! a nice range for parameter studies is 53, 68, 88, 113, 158, 203, 263, 338 (a factor of 1.3 between each)
 bw = 53, 
! normalization flag [.TRUE., .FALSE.]
 normed = .TRUE.,
! refinement flag [.TRUE., .FALSE.]
 refine = .TRUE.,
! flip patterns vertically flag [.TRUE., .FALSE.]
 pflip = .FALSE.
! define the region of interest as x0 y0 w h;  leave all at 0 for full field of view
! region of interest has the point (x0,y0) as its upper left corner and is w x h patterns
 ROImask = 0 0 0 0,
! or
! define a file name containing a mask with 1's and 0's [not implemented in Release 4.3]
 ROIfile = 'undefined',
! number of regions for adaptive histogram equalization
 nregions = 10,
! parallel threads to be used [if 0, then use maximum available number returned by omp_get_max_threads()]
 nthread = 0, 
! number of patterns to dispatch to a thread at once [when 0, automatically estimated 
! [indexer.hpp, BatchEstimate]
 batchsize = 0,

!###################################################################
! SCAN PARAMETERS AND CAMERA CALIBRATION
!###################################################################
! scan dimensions [ipf_width (pixels), ipf_height (pixels), stepx (micron), stepy (micron)]
 scandims = 0.0 0.0 0.1 0.1,
! [numsx, numsy] pattern dimensions (pixels)
 patdims = 640 480,
! detector pixel size [microns]
 delta = 55.0,
! [x*, y*, z*] pattern center (any vendor convention) or [xpc, ypc, L] in EMsoft units
 pctr = 0.0 0.0 15000.0,
! vendor string ['EMsoft', 'EDAX/TSL', 'Oxford', 'Bruker']
 vendor = 'EMsoft', 
! detector tilt angle from vertical [degrees]
 thetac = 10.0,
! pattern binning factor
 binning = 1,
! apply a circular mask ? [.TRUE., .FALSE.]
 circmask = .FALSE.,

!###################################################################
! Input Data
!###################################################################
! master pattern file [relative to EMdatpathname]
 masterfile = 'undefined',
! experimental patter file name [relative to EMdatapathname]
 patfile = 'undefined',
! input file type parameter: Binary, EMEBSD, TSLHDF, TSLup2, OxfordHDF, OxfordBinary, BrukerHDF
 inputtype = 'Binary',
! here we enter the HDF group names and data set names as individual strings (up to 10)
! enter the full path of a data set in individual strings for each group, in the correct order,
! and with the data set name as the last name; leave the remaining strings empty (they should all
! be empty for the Binary and TSLup2 formats)
 HDFstrings = '' '' '' '' '' '' '' '' '' '',

!###################################################################
! Output Data
!###################################################################
! HDF5 output file, must be defined [relative to EMdatapathname]
 datafile = 'undefined',
! output ctf file name, optional [relative to EMdatapathname]
 ctffile = 'undefined', 
! output ang file name, optional [relative to EMdatapathname]
 angfile = 'undefined',
 /
```
The main differences with the DI template file are the following:

* the *bw* parameter represents the band width (maximum value of the spherical harmonic order); to achieve the highest program execution speed, this parameter must be of the form specified in the name list file.
* the *batchsize* parameter specifies how many patterns are provided to the indexing module in each cycle. Setting this parameter to 0 will prompt the program to compute and use an optimal value.
* the detector parameters are now entered as arrays instead of individual parameters; in particular *scandims* and *pctr* contain the scan dimensions and scan step sizes, and the three pattern center coordinates, either in vendor format or in *EMsoft* units (the *vendor* string should be used to indicate which convention is to be followed).  
* *ROImask* can be used to select a rectangular subregion from the larger field of view; in release 4.4, we will also allow for an arbitrary shape for the area to be indexed.
* There are three flags (*normed*, *refine* and *pflip*) that can be set by the user.  *normed* indicates that the  cross-correlations must be normalized; *refine* indicates that an additional Newton refinement step should be carried out, and with *pflip* the user can force the program to vertically flip the input EBSD patterns (this parameter should normally remain .FALSE.).

All other parameters have the same meaning as for the dictionary indexing program.


## Executing the indexing program
Once you have set up the name list file, you can run the program in the usual way (both the *EMsoft* integrated f90 version and the stand-alone C++ version):

```fortran
EMSphInx inputfile.nml
```
Spherical Indexing runs generally do not need as much time as Dictionary Indexing runs because there is no need to pre-compute the dictionary patterns. However, for large bandwidth values *bw*, the computation time can become comparable to that of a dictionary indexing run.

In its original version, *EMSphInx* uses only CPU threads, but the next version, in *EMsoft* release 4.4, will make use of one or more GPUs, thereby increasing the execution speed even further.

The program will update the user on the indexing progress, and will produce an HDF5 output file with a structure that is similar to that of the DI program (and also to the EDAX/TSL HDF5 format).  In addition, the user may request .ctf and/or .ang output files as well; those can be read by the commercial vendor programs as well as by DREAM.3D and similar programs.