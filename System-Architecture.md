SMT-RAT consists of a collection of SMT compliant implementations for formulas of the supported logics, we refer to as modules. These modules can be combined to an SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_smt_solver.png)

or a theory solver in order to extend the supported logics of an existing SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_theory_solver.png)

A module fixes a common interface for the SMT compliant implementations of procedures to tackle the satisfiability question of the supported logics of SMT-RAT. They can then be composed to a solver according to a user defined strategy. A manager maintains their allocation to _solving tasks_ according to the strategy and provides the API, including the parsing of an [SMT-LIB](http://smtlib.cs.uiowa.edu/language.shtml) input file.