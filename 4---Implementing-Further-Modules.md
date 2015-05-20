Any module is a derivation of the class ```Module``` and we give an introduction to its members, interfaces and auxiliary methods in the following of this chapter. A new module and, hence, the corresponding C++ source and header files can be easily created when using the script ```writeModule.py```. Its single argument is the module's name and the script creates a new folder in ```src/lib/modules/``` containing the source and header file with the interfaces yet to implement. Furthermore, it is optional to create the module having a template parameter forming a settings object as explained [later](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#auxilliary-functions). A new module should be created only this way, as the script takes care of a correct integration of the corresponding code into SMT-RAT. A module can be deleted belatedly by just removing the complete folder it is implemented in.

### Main members of a module
Here is an overview of the most important members of the class ```Module```.
* ```vector<FormulasT> mInfeasibleSubsets``` Stores the infeasible subsets of the so far received formulas, if the module determined that their conjunction is not satisfiable.

* ```Manager* const mpManager``` A pointer to the manager which maintains the allocation of modules (including this one) to other modules, when they call a backend for a certain formula. For further details see [here](https://github.com/smtrat/smtrat/wiki/5---Composing-A-Solver).

* ```const ModuleInput* mpReceivedFormula``` The received formula stores the conjunction of the so far received formulas, which this module considers for a satisfiability check. These formulas are of the type ```Formula``` and the ```ModuleInput``` is basically a list of such formulas, which never contains a formula more than once.

* ```ModuleInput* mpPassedFormula``` The passed formula stores the conjunction of the formulas which this module passes to a backend to be solved for satisfiability. There are dedicated methods to change this member, which are explained in the following.

The received formula of a module is the passed formula of the preceding module. The owner is the preceding module, hence, a module has only read access to its received formula. The ```ModuleInput``` also stores a mapping of a sub-formula in the passed formula of a module to its origins in the received formula of the same module. Why this mapping is essential and how we can construct it is explained in [later](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#running-backend-modules).

### Interfaces to implement

### Running backend modules

### Auxilliary functions