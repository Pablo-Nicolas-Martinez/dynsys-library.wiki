### Relations and rules for the classes
This page aims to provide an exhaustive list of all the classes and their relations, as well as to serve as an introduction for each individual class. Next is shown a diagram of the whole set of classes. Arrows between them mean a certain sort of relation among classes, whether it is direct dependence or action of a class over another one.

%%% Introduce picture with mermaid

We can also explain some rules of thumb which have been taken into account for the declaration of the classes.
* Rule of threee
* The data that *defines* the class has been declared always as private within the class. It can be specified by means of appropriate constructors of the class, but it cannot be changed after declaration. All of the private data can be accessed by regular or friend functions of the class.
* Algebraic operations inherited from the type that the class contains are extended naturally. Naturally here means, in most cases, component-wise. This is because we are regularly dealing with vectors or 
* There have also been declared versions of each function/operator acting on constant instances of the class. This is so that actions can be performed regularly when the class is passed by reference as constant inside of a function.

### Individual classes
Below is provided a list of the different classes/routines implemented in the libraries. Particular information over each implementation can be found in each individual page. Each page is broken down to collections of functions which share a conceptual meaning inside the class. This partition follows the one shown in figure ... 