This project is far from finished, as there is a lot of work to be done. The objective of this page is to enumerate the main objectives of this project, as well as other implementations which may improve the readibility of the code and provide a .... 

### Future objectives and landmarks
* Implementation and support of netCDF files is a big priority for the future. The implementation needs to be done by a constructor in the DynSys class from netCDF data. The idea is to be able to select the interpolation method for the data, which will lead us to a library of different methods.
* Testing more cases 
* A great objective is even compiling the code. At the moment, the code is not functional due to the main classes not being absolutely functional. This goal is prioritary and should be done as quick as possible.
* The grid class needs support for different special geometries which are widely used.

### Possible changes
* The grid class is completely independent of the vector class, even though they share the very fundamental properties. In the end, a grid is a vector of points, which may ....