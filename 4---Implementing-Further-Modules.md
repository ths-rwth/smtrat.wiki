Any module is a derivation of the class ```Module``` and we give an introduction to its members, interfaces and auxiliary methods in the following of this chapter. A new module and, hence, the corresponding C++ source and header files can be easily created when using the script ```writeModule.py```. Its single argument is the module's name and the script creates a new folder in ```src/lib/modules/``` containing the source and header file with the interfaces yet to implement. Furthermore, it is optional to create the module having a template parameter forming a settings object as explained [later](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#auxilliary-functions). A new module should be created only this way, as the script takes care of a correct integration of the corresponding code into SMT-RAT. A module can be deleted belatedly by just removing the complete folder it is implemented in.

### Main members of a module

### Interfaces to implement

### Running backend modules

### Auxilliary functions