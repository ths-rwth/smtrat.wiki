Any module is a derivation of the class ```Module``` and we give an introduction to its members, interfaces and auxiliary methods in the following of this chapter. A new module and, hence, the corresponding C++ source and header files can be easily created when using the script ```writeModule.py```. Its single argument is the module's name and the script creates a new folder in ```src/lib/modules/``` containing the source and header file with the interfaces yet to implement. Furthermore, it is optional to create the module having a template parameter forming a settings object as explained [later](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#auxilliary-functions). A new module should be created only this way, as the script takes care of a correct integration of the corresponding code into SMT-RAT. A module can be deleted belatedly by just removing the complete folder it is implemented in.

## Main members of a module
Here is an overview of the most important members of the class ```Module```.
* ```vector<FormulasT> mInfeasibleSubsets``` Stores the infeasible subsets of the so far received formulas, if the module determined that their conjunction is not satisfiable.

* ```Manager* const mpManager``` A pointer to the manager which maintains the allocation of modules (including this one) to other modules, when they call a backend for a certain formula. For further details see [here](https://github.com/smtrat/smtrat/wiki/5---Composing-A-Solver).

* ```const ModuleInput* mpReceivedFormula``` The received formula stores the conjunction of the so far received formulas, which this module considers for a satisfiability check. These formulas are of the type ```Formula``` and the ```ModuleInput``` is basically a list of such formulas, which never contains a formula more than once.

* ```ModuleInput* mpPassedFormula``` The passed formula stores the conjunction of the formulas which this module passes to a backend to be solved for satisfiability. There are dedicated methods to change this member, which are explained in the following.

The received formula of a module is the passed formula of the preceding module. The owner is the preceding module, hence, a module has only read access to its received formula. The ```ModuleInput``` also stores a mapping of a sub-formula in the passed formula of a module to its origins in the received formula of the same module. Why this mapping is essential and how we can construct it is explained in [later](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#running-backend-modules).

## Interfaces to implement
In the following we explain which methods must be implemented in order to fill the module's interfaces with life. All these methods are the core implementation and wrapped by the actual interfaces. This way the developer of a new module needs only to take care about the implementation of the actual procedure for the satisfiability check. All infrastructure-related actions are performed by the actual interface.

### Informing about a constraint
```
 bool MyModule::informCore( const Formula& _constraint )
 {
     // Write the implementation here.
 }
```
Informs the module about the existence of the given constraint (actually it is a formula wrapping a constraint) usually before it is actually added to this module for consideration of a later satisfiability check. At least it can be expected, that this method is called, before a formula containing the given constraint is added to this module for consideration of a later satisfiability check. This information might be useful for the module, e.g., for the initialization of the data structures it uses. If the module can already decide whether the given constraint is not satisfiable itself, it returns ```false``` otherwise true.

### Adding a received formula
```
 bool MyModule::addCore( const ModuleInput::const_iterator )
 {
     // Write the implementation here.
 }
```
Adds the formula at the given position in the conjunction of received formulas, meaning that this module has to include this formula in the next satisfiability check. If the module can already decide (with very low effort) whether the given formula is not satisfiable in combination with the already received formulas, it returns ```false``` otherwise ```true```. This is usually determined using the solving results this module has stored after the last consistency checks. In the most cases the implementation of a new module needs some initialization in this method.

### Removing a received formula
```
 void MyModule::removeCore( const ModuleInput::iterator )
 {
     // Write the implementation here.
 }
```
Removes the formula at the given position from the received formula. Everything, which has been stored in this module and depends on this formula must be removed.

### Checking for satisfiability
```
 Answer MyModule::checkCore( bool )
 {
     // Write the implementation here.
 }
```
Implements the actual satisfiability check of the conjunction of formulas, which are in the received formula.
There are three options how this module can answer: it either determines that the received formula is satisfiable and returns ```True```, it determines unsatisfiability and returns ```False```, or it cannot give a conclusive answer and returns ```Unknown```. A module has also the opportunity to reason about the conflicts occurred, if it determines unsatisfiability. For this purpose it has store at least one infeasible subsets of the set of so far received formulas. If the method ```check``` is called with its argument being ```false```, this module is allowed to omit hard obstacles during solving at the cost of returning ```Unknown``` in more cases, we refer to as a _lightweight check_.

### Updating the model/satisfying assignment
```
 void MyModule::updateModel()
 {
     // Write the implementation here.
 }
```
If this method is called, the last result of a satisfiability check was ```True``` and no further formulas have been added to the received formula, this module needs to fill its member ```mModel``` with a model. This model must be complete, that is all variables and uninterpreted functions occurring in the received formula must be assigned to a value of their corresponding domain. It might be necessary to involve the backends using the method ```getBackendsModel()``` (if they have been asked for the satisfiability of a sub-problem). It stores the model of one backend into the model of this module.

### Running backend modules
Modules can always call a backend in order to check the satisfiability of any conjunction of formulas. Fortunately, there is no need to manage the assertion of formulas to or removing of formulas from the backend. This would be even more involved as we do allow changing the backend if it is appropriate (more details to this are explained in [here](https://github.com/smtrat/smtrat/wiki/5---Composing-A-Solver)).

Running the backend is done in two steps:

* Change the passed formula to the formula which should be solved by the backend. Keep in mind, that the passed formula could still contain formulas of the previous backend call. 

* Call ```runBackends( full )```, where ```full``` being ```false``` means that the backends have to perform a lightweight check.

The first step is a bit more tricky, as we need to know which received formulas led to a passed formula. For this purpose the ```ModuleInput``` maintains a mapping from a passed sub-formula to one or more conjunctions of received sub-formulas. We give a small example. Let us assume that a module has so far received the following constraints (wrapped in formulas) _c_0: x<=0, c_1: x>=0, c_2: x=0_ and combines the first two constraints _c_0_ and _c_1_ to _c_2_. Afterwards it calls its backend on the only remaining constraint, that means the passed formula contains only _c_2: x=0_. The mapping of _c_2_ in the passed formula to the received sub-formulas it stems from then is _c_2  -> (c_0 and c_1, c_2)_.

The mapping is maintained automatically and offers two methods to add formulas to the passed formulas:

* Method the add a received sub-formula directly to the passed formula:
```
 std::pair<ModuleInput::iterator,bool> addReceivedSubformulaToPassedFormula
 (
     ModuleInput::const_iterator
 )
```
Adds the formula at the given positition in the received formula to the passed formulas. The mapping to its _original formulas_ contains only the set consisting of the formula at the given position in the received formula.

* Further methods to add sub-formulas to the passed formula:
```
std::pair<ModuleInput::iterator,bool> addSubformulaToPassedFormula
(
    const Formula&
)		

std::pair<ModuleInput::iterator,bool> addSubformulaToPassedFormula
(
    const Formula&,
    const Formula&
)
		
std::pair<ModuleInput::iterator,bool> addSubformulaToPassedFormula
(
    const Formula&,
    std::shared_ptr<std::vector<FormulaT>>&
)
```
Adds the given formula to the passed formulas. It is mapped to the given conjunctions of origins in the received formula. The second argument (if it exists) must only consist of formulas in the received formula. It returns a pair of a position in the passed formula and a ```bool```. The ```bool``` is ```true```, if the formula at the given position in the received formula has been added to the passed formula, which is only the case, if this formula was not yet part of the passed formula. Otherwise, the ```bool``` is ```false```. The returned position in the passed formula points to the just added formula. The vector of conjunctions of origins can be passed as a shared pointer, which is due to a more efficient manipulation of these origins. Some of the current module implementations directly change this vector and thereby achieve directly a change in the origins of a passed formula.

If, by reason of a later removing of received formulas, there is no conjunction of original formulas of a passed formula left (empty conjunction are removed), this passed formula will be automatically removed from the backends and the passed formula. That does also mean, that if we add a formula to the passed formula without giving any origin (which is done by the first version of ```addSubformulaToPassedFormula```), the next call of ```removeSubformula``` of this module removes this formula from the passed formula. Specifying received formulas being the origins of a passed formula highly improves the incremental solving performance, so we recommend to do so. 

The second step is really just calling ```runBackends``` and processing its return value, which can be
```True```, ```False```, or ```Unknown```.

### Auxilliary functions