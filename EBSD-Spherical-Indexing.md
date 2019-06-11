## EBSD Spherical Indexing

***Please note that a more extensive tutorial for dictionary indexing can be obtained in the Complete Examples section ([item 7](https://github.com/EMsoft-org/EMsoft/wiki/Dictionary-Indexing-Example)) of this wiki collection.***

Spherical Indexing, or *SphInx* for short, is a new technique for diffraction pattern indexing that employs the complete pattern instead of extracting features from the pattern.  In the traditional Hough-based indexing for EBSD patterns, individual Kikuchi band orientations and locations are extracted from the pattern and then processed to extract interplanar or interzonal angles that are then compared against a lookup table.  In the SphInx approach, no feature extraction is performed and complete patterns are compared to simulated patterns; hence the need for a good forward model to predict patterns.

In the sections below, we describe how SphInx differs from the Dictionary Indexing (DI) technique.  There are many similarities between the two but also important differences.  To the extent possible, we have kept the input namelist files for both programs identical, with only a few extra parameters for SphInx.  

The *EMSphInx* program can be executed as a standalone program, completely independent of *EMsoft*, or as an integrated program.  In either case, you will need to compute EBSD master patterns using the EMsoft environment, so there is a lot of overlap between the procedures.  On this page we will focus on the overall process first, and then on the specific parameters needed by the *EMSphInx* program.

### Spherical Indexing
The EBSD master pattern represents the BSE intensity on a spherical surface, commonly known as the Kikuchi sphere.  The indexing process makes use of the Spherical Harmonic Transform (SHT), which decomposes a function on the 2-sphere into a summation of spherical harmonic functions.  These functions depend on two spherical angles (lattitude <img src="https://latex.codecogs.com/svg.latex?\theta"> and longitude <img src="https://latex.codecogs.com/svg.latex?\phi">) as well as the <img src="https://latex.codecogs.com/svg.latex?\ell"> and <img src="https://latex.codecogs.com/svg.latex?m"> indices that label the order of the harmonics.  The maximum order <img src="https://latex.codecogs.com/svg.latex?\ell"> used for the SHT is known as the *bandwidth* of the transform; we represent this value by <img src="https://latex.codecogs.com/svg.latex?b">.

The SHT can also be used to compute the cross-correlation of two functions on the 2-sphere, in the same way that the regular Fourier transform can cross-correlate two functions in a Cartesian 2D or 3D frame. While the regular cross-correlation results in the translation vector that maximizes the correlation value, for the SHT-based cross-correlation the outcome is the 3D rotation (typically in the form of Euler angles) that maximizes the correlation value. In other words, the rotation that must be carried out to one function to maximize the similarity with a second function.  In spherical indexing, the reference function is the SHT of the EBSD master pattern, and the second function is the SHT of an experimental EBSD pattern after back-projection onto the 2-sphere.  The result of the cross-correlation is a 3D grid of values in Euler space; the Euler triplet corresponding to the maximum cross-correlation value is then the rotation that brings the master pattern into coincidence with the experimental pattern, i.e., the orientation of the experimental pattern.

To maintain the integration with the other *EMsoft* programs, the *EMSphInx* program takes basically the same name list input file as the dictionary indexing program *EMEBSDDI*, even in the C++ implementation.  We refer to the wiki page for the dictionary indexing program as well as the dictionary indexing tutorial paper for a complete description of most of the input parameters.  Below, we only discuss the additional parameters needed for spherical indexing.

### Set up the DI parameters
The **EMSphInxI** program takes a lot of parameters via the usual name list mechanism; execute the following command:

```fortran
EMSphInx -t
```
to generate the template file. This file will be mostly identical to the one for the *EMEBSDDI* program, but has an extra section near the top:

```fortran
 &EBSDIndexingdata
! The line above must not be changed
!
! The values below are the default values for this program
!
!###################################################################
! PARAMETERS FOR SPHERICAL INDEXING
!###################################################################
! bandwidth parameter (maximum l value in SHT expansion)
 bandwidth = 63, 
!###################################################################
!
```


## Executing the indexing program
Once you have set up the name list file, you can run the program in the usual way (both the *EMsoft* integrated f90 version and the stand-alone C++ version):
```fortran
EMSphInx inputfile.nml
```
Spherical Indexing runs do not need as much time as Dictionary indesing runs because there is no need to pre-compute the dictionary patterns. 

In its original version, *EMSphInx* uses only CPU threads, but the next version, in *EMsoft* release 4.4, will make use of one or more GPUs, thereby increasing the execution speed even further.

