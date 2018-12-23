## Program: EMshowxtal
This is a simple utility program to print the contents of a crystal structure description file.  The program lists lattice parameters, symmetry information, and all the atom coordinates in the unit cell.  Optionally, the symmetry matrices can also be listed.


```fortran
  Enter xtal file name : SrTiO3.xtal


-->Crystal Structure Information<--
  a [nm]             :  0.39070
  b [nm]             :  0.39070
  c [nm]             :  0.39070
  alpha [deg]        : 90.00000
  beta  [deg]        : 90.00000
  gamma [deg]        : 90.00000
  Volume [nm^3]      :  0.05963898
  Space group #      : 221
  Space group symbol : P m 3 m
  Generator String   :14bOOOcOOOdOOOeOOO0
   Structure is centrosymmetric
  # generators       :   6
  # symmetry matrices:  48
  # point sym. matr. :  48


  Number of asymmetric atom positions           3
  General position / atomic number / multiplicity :   1/38/  1 (Sr)
   Equivalent positions  (x y z  occ  DWF)
         >    0.00000,  0.00000,  0.00000,  1.00000,  0.00500
  General position / atomic number / multiplicity :   2/22/  1 (Ti)
   Equivalent positions  (x y z  occ  DWF)
         >    0.50000,  0.50000,  0.50000,  1.00000,  0.00500
  General position / atomic number / multiplicity :   3/ 8/  3 ( O)
   Equivalent positions  (x y z  occ  DWF)
         >    0.50000,  0.50000,  0.00000,  1.00000,  0.00500
         >    0.00000,  0.50000,  0.50000,  1.00000,  0.00500
         >    0.50000,  0.00000,  0.50000,  1.00000,  0.00500
```