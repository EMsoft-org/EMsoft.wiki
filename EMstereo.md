## Program: EMstereo
This program can be used to make a simple direct or reciprocal space stereographic projection of plane normals up to a given maximum value of (hkl).  The output is a PostScript file that can be viewed with any program that is capable of opening and displaying this format.


```fortran
...
  Enter xtal file name : SrTiO3.xtal
ReadDataHDF: There is no Source data set in this structure file
 Real Space (d) or reciprocal space (r) : r
 Enter viewing direction indices [uvw] : 1,1,1
  Enter Postscript file name : test.ps

  Enter the maximum index for h,k and l, or for
  u,v, and w. For a hexagonal system, please use
  4-index notation [uv.w] or (hk.l) to determine
  the largest index.

  Enter maximum indices (h,k,l) : 2,2,2
```

![Stereographic projection of SrTiO3 plane normals with [111] zone axis](images/EMstereo.jpeg)