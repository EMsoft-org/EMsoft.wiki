## Program: EMgetEulers
This is a basic utility program that extracts Euler angles from a dot product (dictionary indexing) output file and generates a simple text file with all the angles. Optionally, the program also generates an input file for the EMEBSD program, so that the patterns can be computed for all the Euler angle triplets in the angle file.

This program works in the same way as most other programs and uses a name list input file obtained as follows:

```fortran
EMgetEulers -t
```
Rename the resulting *EMgetEulers.template* file to *EMgetEulers.nml* and edit the parameter fields as needed:

```fortran
 &Eulerslist
! crystal structure filename
 xtalname = 'undefined'
! which Euler angle data set do you want to use? 'original' or 'refined'
 angledataset = 'original',
! name of orientations text output file (relative to EMdatapathname)
 txtfile = 'undefined',
! name of EMEBSD input namelist file to be generated (relative to EMdatapathname)
 EMEBSDnmlfile = 'undefined', 
! name of EMEBSD h5 output file; path relative to EMdatapathname
 datafile = 'undefined',
! name of input dot product file (relative to EMdatapathname)
 dotproductfile = 'undefined',
 /
```
Running the *EMgetEulers* program then generates a text file with all the original or refined Euler angles, and optionally, if *EMEBSDnmlfile* is set to a file name, the input namelist file for the EMEBSD program.  Depending on where all the input files are located, the user may need to edit this file before executing the program.  This will generate an HDF5 file with all the simulated patterns for the list of orientations, so that direct comparison with the experimental patterns becomes possible.