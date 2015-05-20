SMT-RAT is an open source C++ toolbox for strategic and parallel [SMT solving](http://en.wikipedia.org/wiki/Satisfiability_modulo_theories) consisting of a collection of
SMT-compliant implementations of methods for solving quantifier-free (non)linear real and integer arithmetic ([QF_LRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_LIA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_NRA](http://smtlib.cs.uiowa.edu/logics.shtml), [QF_NIA](http://smtlib.cs.uiowa.edu/logics.shtml)) formulas, we refer to as modules. These modules can be 
combined to (1) an SMT solver or (2) a theory solver in order to extend the supported logics of an
existing SMT solver by the supported logics of SMT-RAT. 

The latter is especially intended to be a testing environment for the development 
of SMT compliant implementations of further methods tackling the supported logics.
SMT-RAT provides a graphical user interface for the creation of a strategy of such
module combinations. It specifies dynamically which modules have to solve a 
given formula, involving the formula's properties and the solving history.

### Documentation

* We provide a comprehensive [manual](https://github.com/smtrat/smtrat/blob/master/manual/manual_smtrat-2.0.0.pdf) for SMT-RAT. It is dedicated to user of SMT-RAT as an SMT solver as well as developer of procedures for SMT.

* The doxygen-generated documentation of SMT-RAT can be found [here](http://smtrat.github.io/).