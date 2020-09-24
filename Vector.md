The objective of the Vec class is that of the vector class as defined in the standard c++ library. It rather seeks to represent points of affine spaces (once a reference system has been chosen) and the vectors in the underlying vector space. These vectors can act on points of the space by translation and have their algebraic operations already defined between members of the class and other data types. The objective of representing these mathematical properties affects the implementation of the class and the data structures chosen. For example, under these circumstances the length of the vector, which corresponds with the dimension of the vector spaces, is fixed and most likely known at compile time. 

### Private members

As stated in the introduction, the private members of the class are the information that completely defines it. In this case, a vector is only specified by its dimension and the data structure which contains the parameters that characterize the vector. In this case, this data structure is an array of doubles.

### Access operators

This section defines the operators which provide access to the private data of the class. We only need to provide a function that returns the length of the vector and two operators to access the data stored inside the vector: one of them allows to change the contents inside of it, while the other one only allows to see them.

### Algebraic operations