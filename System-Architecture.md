SMT-RAT consists of a collection of SMT compliant implementations for formulas of the supported logics, we refer to as modules. These modules can be combined to an SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_smt_solver.png)

or a theory solver in order to extend the supported logics of an existing SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_theory_solver.png)

A [module](https://github.com/smtrat/smtrat/wiki/System-Architecture#module) fixes a common interface for the SMT compliant implementations of procedures to tackle the satisfiability question of the supported logics of SMT-RAT. They can then be composed to a solver according to a user defined [strategy](https://github.com/smtrat/smtrat/wiki/System-Architecture#strategy). A [manager](https://github.com/smtrat/smtrat/wiki/System-Architecture#manager) maintains their allocation to _solving tasks_ according to the strategy and provides the API, including the parsing of an [SMT-LIB](http://smtlib.cs.uiowa.edu/language.shtml) input file.


***

### Module

A module m holds a set of formulas, called its _set of received formulas_ and denoted by rcv(m). The main function of a module is **check(bool full)**, which either decides whether rcv(m) is satisfiable or not, returning SAT or UNSAT, respectively, or returns UNKNOWN. A set of formulas is semantically defined by their conjunction. If the function's argument **full** is set to **false**, the underlying procedure of m is allowed to omit hard obstacles during solving at the cost of returning UNKNOWN in more cases. We can manipulate rcv(m) by adding (removing) formulas f to (from) it with **add(f)** (**remove(f)**). Usually, rcv(m) is only slightly changed between two consecutive **check** calls, hence, the solver's performance can be significantly improved if a module works incrementally and supports backtracking. In case m determines the unsatisfiability of rcv(m), it has to compute at least one preferably small _infeasible subset_ inf(m) being a subset of rcv(m). Moreover, a module can specify [lemmas](https://github.com/smtrat/smtrat/wiki/System-Architecture#infeasible-subsets-and-lemmas), which are valid formulas. They encapsulate information which can be extracted from a module's internal state and propagated among other modules. Furthermore, a module itself can ask other modules for the satisfiability of its _set of passed formulas_ denoted by pas(m), if it invokes the procedure **runBackends(bool full)** (controlled by the manager). It thereby delegates work to modules that may be more suitable for the problem at hand. 

***

### Strategy
SMT-RAT allows a user to decide how to compose the modules. For this purpose we provide a graphical user interface, where the user can create a strategy specifying this composition. A strategy is a directed tree T:=(V,E) with a set V of modules as nodes and E being a subset of VxOxSxV, with O being the set of _conditions_ and S being the set of _priority values_. A condition is an arbitrary Boolean combination of formula properties, such as propositions about the Boolean structure of the formula, e.g., whether it is in conjunctive normal form (CNF), about the constraints, e.g., whether it contains equations, or about the polynomials, e.g., whether they are linear. Furthermore, each edge carries a unique priority value from S={1,..,|E|}.

***

### Manager

***

### Procedures implemented as modules
(this might be outdated)

***

### Infeasible subsets and lemmas