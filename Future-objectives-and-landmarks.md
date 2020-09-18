This project is far from finished, as there is a lot of work to be done. The objective of this page is to enumerate the main objectives of this project, as well as other implementations which may improve the readability of the code and provide more reliable and reusable code.

### Future objectives and landmarks
* Implementation and support of netCDF files is a big priority for the future. The implementation needs to be done by a constructor in the DynSys class from netCDF data. The idea is to be able to select the interpolation method for the data, which will lead us to a library of different methods.
* Implementation of the library of said methods. A good starting point would be to provide linear and cubic interpolation from netCDF files, but many more routines could be implemented for more specific approaches. Specifically, algorithms using spectral decompositions could be useful in certain problems which admit this formulation.
* The grid class needs support for different special geometries which are widely used in many problems.

### Possible changes
* The grid class is completely independent of the vector class, even though they share the very fundamental properties. In the end, a grid can be understood as a vector of points. This property could be used to define the grid class as an inherited class from the vector class.
* The library could be rebased entirely using the C++ standard library for the vector class. Following the last scheme, only the dynamical system class would be independent of the vector and grid classes, although it would act on them by means of Runge-Kutta methods and numerical integrators.