SMT-RAT consists of a collection of SMT compliant implementations for formulas of the supported logics, we refer to as modules. These modules can be combined to an SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_smt_solver.png)

or a theory solver in order to extend the supported logics of an existing SMT solver:
![](https://github.com/smtrat/smtrat/blob/master/manual/graphics/framework_theory_solver.png)

A [module](https://github.com/smtrat/smtrat/wiki/System-Architecture#module) fixes a common interface for the SMT compliant implementations of procedures to tackle the satisfiability question of the supported logics of SMT-RAT. They can then be composed to a solver according to a user defined [strategy](https://github.com/smtrat/smtrat/wiki/System-Architecture#strategy). A [manager](https://github.com/smtrat/smtrat/wiki/System-Architecture#manager) maintains their allocation to _solving tasks_ according to the strategy and provides the API, including the parsing of an [SMT-LIB](http://smtlib.cs.uiowa.edu/language.shtml) input file.


***

### Module

A module m holds a set of formulas, called its _set of received formulas_ and denoted by rcv(m). The main function of a module is ```check(bool full)```, which either decides whether rcv(m) is satisfiable or not, returning ```True``` or ```False```, respectively, or returns ```Unknown```. A set of formulas is semantically defined by their conjunction. If the function's argument ```full``` is set to ```false```, the underlying procedure of m is allowed to omit hard obstacles during solving at the cost of returning ```Unknown``` in more cases. We can manipulate rcv(m) by adding (removing) formulas f to (from) it with ```add(f)``` (```remove(f)```). Usually, rcv(m) is only slightly changed between two consecutive ```check``` calls, hence, the solver's performance can be significantly improved if a module works incrementally and supports backtracking. In case m determines the unsatisfiability of rcv(m), it has to compute at least one preferably small [infeasible subset](https://github.com/smtrat/smtrat/wiki/System-Architecture#infeasible-subsets-and-lemmas) inf(m) being a subset of rcv(m). Moreover, a module can specify [lemmas](https://github.com/smtrat/smtrat/wiki/System-Architecture#infeasible-subsets-and-lemmas), which are valid formulas. They encapsulate information which can be extracted from a module's internal state and propagated among other modules. Furthermore, a module itself can ask other modules for the satisfiability of its _set of passed formulas_ denoted by pas(m), if it invokes the procedure ```runBackends(bool full)``` (controlled by the manager). It thereby delegates work to modules that may be more suitable for the problem at hand. 

***

### Strategy
SMT-RAT allows a user to decide how to compose the modules. For this purpose we provide a graphical user interface, where the user can create a strategy specifying this composition. A strategy is a directed tree T:=(V, E) with a set V of modules as nodes and E being a subset of VxOxSxV, with O being the set of _conditions_ and S being the set of _priority values_. A condition is an arbitrary Boolean combination of formula properties, such as propositions about the Boolean structure of the formula, e.g., whether it is in conjunctive normal form (CNF), about the constraints, e.g., whether it contains equations, or about the polynomials, e.g., whether they are linear. Furthermore, each edge carries a unique priority value from S={1, .., |E|}.

***

### Manager
The manager holds the strategy and the SMT solver's input formula f_in. Initially, the manager calls the method ```check``` of the module m_r given by the root of the strategy with rcv(m_r) = f_in. Whenever a module m in V calls ```runBackends``` (for its passed formula pas(m)), the manager adds a _solving task_ (s, m, m') to its priority queue Q of solving tasks (ordered by the priority value), if there exists an edge (m, o, s, m') in E in the strategy such that o holds for pas(m). If a processor p on the machine where SMT-RAT is executed on is available, the first solving task of Q is assigned to p and popped from Q. The manager thereby starts the method ```check``` of m' with rcv(m') = pas(m) and passes the result (including infeasible subsets and lemmas) back to m. The module m can now benefit in its solving and reasoning process from this shared information. Note that a strategy-based composition of modules works incrementally and supports backtracking not just within one module but as a whole. This is realized by a mapping in each module m of its passed formulas f in pas(m) to sets R_1, .., R_n being subsets of rcv(m) such that each R_i forms a reason why m included f in pas(m) to ask for its satisfiability. In order to exploit the incrementality of the modules, all parallel executed backends terminate in a consistent state (instead of just being killed), if one of them finds an answer.

***

### Procedures implemented as modules
(this might be outdated)
The heart of an SMT solver usually forms a SAT solver. In SMT-RAT, the module ```SATModule``` abstracts rcv(```SATModule```) to propositional logic and uses the efficient SAT solver [minisat](http://minisat.se/MiniSat.html) [\[3\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography) to find a Boolean assignment of the abstraction. It invokes ```runBackends``` where pas(```SATModule```) contains the constraints abstracted by the assigned Boolean variables in a less-lazy fashion [\[7\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography). The ```LRAModule``` implements the _Simplex method_ equipped with branch-and-bound and cutting-plane procedures as presented in [\[2\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography). We apply it on the linear constraints of any conjunction of QF_LRA/QF_LIA/QF_NRA/QF_NIA constraints. For a conjunction of QF_NRA/QF_NIA constraints SMT-RAT provides the modules ```GBModule```, ```VSModule``` and ```CADModule```, implementing _Gröbner bases_ (GB) [\[5\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography), _virtual substitution_ (VS) [\[1\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography) and _cylindrical algebraic decomposition_ (CAD) [\[6\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography) procedures, respectively. Moreover, the module ```ICPModule``` uses _interval constraint propagation_ (ICP) similar as presented in [\[4\]](https://github.com/smtrat/smtrat/wiki/System-Architecture#bibliography), lifting splitting decisions and contraction lemmas to a preceding ```SATModule``` and harnessing other modules for nonlinear conjunctions of constraints as backends. The exact procedure is going to be published. The module ```CNFerModule``` invokes ```runBackends``` on pas(```CNFerModule```) being the CNF of rcv(```CNFerModule```), and the module ```PreprocessingModule``` performs some preprocessing based on factorizations and sum-of-square decompositions of polynomials.

***

### Infeasible subsets and lemmas

Infeasible subsets and lemmas, which contain only formulas from
pas(```SATModule```) of a preceding ```SATModule```, prune its Boolean search space and hence the number of theory calls. Smaller infeasible subsets are usually more advantageous, because they make larger cuts in the search space. We call lemmas containing new constraints _inventive lemmas_ (_non-inventive_ otherwise). They might enlarge the Boolean search space, but they can reduce the complexity of later theory calls. When using inventive lemmas, it is important to ensure that the set possible constraints introduced in such lemmas is finite for a given module and a given input formula. Otherwise, the termination of this procedure cannot be guaranteed. In general, any module might contribute lemmas and all preceding modules in the solving hierarchy can directly involve them in their search for satisfiability.

***

### Bibliography

[1] F. Corzilius and E. Ábrahám. Virtual substitution for SMT solving. In Proc. of FCT’11, volume 6914 of LNCS, pages 360–371. Springer, 2011.

[2] B. Dutertre and L. de Moura. A fast linear-arithmetic solver for DPLL(T). In Proc. of CAV’06, volume 4144 of LNCS, pages 81–94. Springer, 2006.

[3] N. Eén and N. Sörensson. An extensible sat-solver. In Proc. of SAT’03, volume 2919 of LNCS, pages 502–518. Springer, 2004.

[4] S. Gao, M. K. Ganai, F. Ivancic, A. Gupta, S. Sankaranarayanan, and E. M. Clarke. Integrating ICP and LRA solvers for deciding nonlinear real arithmetic problems. In Proc. of FMCAD’10, pages 81–89. IEEE, 2010.

[5] S. Junges, U. Loup, F. Corzilius, and E. Ábrahám. On Gröbner bases in the context of satisfiability-modulo-theories solving over the real numbers. Technical Report AIB-2013-08, RWTH Aachen University, 2013.

[6] U. Loup, K. Scheibler, F. Corzilius, E. Ábrahám, and B. Becker. A symbiosis of interval constraint propagation and cylindrical algebraic decomposition. In Proc. of CADE-24, volume 7898 of LNCS, pages 193–207. Springer, 2013.

[7] R. Sebastiani. Lazy Satisfiability Modulo Theories. Journal on Satisfiability, Boolean Modeling and Computation, 3:141–224, 2007.