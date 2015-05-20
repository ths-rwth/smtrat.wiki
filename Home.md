SMT-RAT is an open source C++ toolbox for strategic and parallel [SMT solving](http://en.wikipedia.org/wiki/Satisfiability_modulo_theories) consisting of a collection of
SMT compliant implementations of methods for solving quantifier-free (non)linear real and integer arithmetic ([QF_LRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_LIA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_NRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_NIA](http://smtlib.cs.uiowa.edu/logics.shtml)) formulas, we refer to as modules. These modules can be combined to (1) an SMT solver or (2) a theory solver in order to extend the supported logics of an existing SMT solver by the supported logics of SMT-RAT. Further modules for closed quantifier-free formulas over the theory of fixed-size bitvectors ([QF_BV](http://smtlib.cs.uiowa.edu/logics.shtml)) and quantifier-free formulas built over a signature of uninterpreted sort and function symbols ([QF_UF](http://smtlib.cs.uiowa.edu/logics.shtml)) as well as combinations of these logics with already supported logics ([QF_UFLRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_UFLIA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_UFNRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_UFNIA](http://smtlib.cs.uiowa.edu/logics.shtml)) are in progress.

We want to encourage developer of SMT compliant implementations of further procedures (for the supported or other logics) to use SMT-RAT as an SMT solving environment. We have tailored everything exactly towards this goal, for instance:

* the creation, integration and usage of a new module can be achieved automatically
* the developer only fills the core methods of a module and can make use of, e.g., the existing modules and a rich set of methods on polynomials and formulas 
* we provide many useful features for the improvement of the implemented procedure:
 * [logging of assumptions](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#logging-and-validating-assumptions) of the satisfiability of occurring formulas to check their correctness later with other SMT solvers
 * [quality-check of generated infeasible subsets](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#qualityminimality-check-for-infeasible-subsets) (how small is it?)
 * [statistics collection](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#collection-of-statistics)
 * [generic infrastructure for settings](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules#module-settings)
 * [built-in delta debugging](https://github.com/smtrat/smtrat/wiki/6---Further-Features#delta-debugging)

SMT-RAT provides a graphical user interface (GUI) for the creation of a strategy specifying how to combine modules to a theory or SMT solver. The strategy specifies dynamically which modules have to solve a given formula, involving the formula's properties and the solving history.

## Documentation

* You can either follow this wiki,
 1. [System Architecture](https://github.com/smtrat/smtrat/wiki/1---System-Architecture)
 2. [Constructing Formulas](https://github.com/smtrat/smtrat/wiki/2---Constructing-Formulas)
 3. [Embedding of an SMT-RAT Solver Composition](https://github.com/smtrat/smtrat/wiki/3---Embedding-Of-An-SMT-RAT-Solver-Composition)
 4. [Implementing Further Modules](https://github.com/smtrat/smtrat/wiki/4---Implementing-Further-Modules)
 5. [Composing a Solver](https://github.com/smtrat/smtrat/wiki/5---Composing-A-Solver)
 6. [Further Features](https://github.com/smtrat/smtrat/wiki/6---Further-Features)

* read our [manual](https://github.com/smtrat/smtrat/blob/master/manual/manual_smtrat-2.0.0.pdf) or

* use the doxygen-generated [documentation](http://smtrat.github.io/).

## Installation

Look either into the [README](https://github.com/smtrat/smtrat/blob/master/README), the [manual](https://github.com/smtrat/smtrat/blob/master/manual/manual_smtrat-2.0.0.pdf) or [here](http://smtrat.github.io/getting_started.html).
