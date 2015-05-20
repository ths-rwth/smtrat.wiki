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
SMT-RAT allows a user to decide how to compose the modules. For this purpose we provide a graphical user interface, where the user can create a strategy specifying this composition. A strategy is a directed tree T:=(V, E) with a set V of modules as nodes and E being a subset of VxOxSxV, with O being the set of _conditions_ and S being the set of _priority values_. A condition is an arbitrary Boolean combination of formula properties, such as propositions about the Boolean structure of the formula, e.g., whether it is in conjunctive normal form (CNF), about the constraints, e.g., whether it contains equations, or about the polynomials, e.g., whether they are linear. Furthermore, each edge carries a unique priority value from S={1, .., |E|}.

***

### Manager
The manager holds the strategy and the SMT solver's input formula f_in. Initially, the manager calls the method **check** of the module m_r given by the root of the strategy with rcv(m_r) = f_in. Whenever a module m in V calls **runBackends** (for its passed formula pas(m)), the manager adds a _solving task_ (s, m, m') to its priority queue Q of solving tasks (ordered by the priority value), if there exists an edge (m, o, s, m') in E in the strategy such that o holds for pas(m). If a processor p on the machine where SMT-RAT is executed on is available, the first solving task of Q is assigned to p and popped from Q. The manager thereby starts the method **check** of m' with rcv(m') = pas(m) and passes the result (including infeasible subsets and lemmas) back to m. The module m can now benefit in its solving and reasoning process from this shared information. Note that a strategy-based composition of modules works incrementally and supports backtracking not just within one module but as a whole. This is realized by a mapping in each module m of its passed formulas f in pas(m) to sets R_1, .., R_n being subsets of rcv(m) such that each R_i forms a reason why m included f in pas(m) to ask for its satisfiability. In order to exploit the incrementality of the modules, all parallel executed backends terminate in a consistent state (instead of just being killed), if one of them finds an answer.

***

### Procedures implemented as modules
(this might be outdated)
The heart of an SMT solver usually forms a SAT solver. In SMT-RAT, the module SATModule abstracts rcv(SATModule) to propositional logic and uses the efficient SAT solver [minisat](http://minisat.se/MiniSat.html) to find a Boolean assignment of the abstraction. It invokes **runBackends** where pas(SATModule) contains the constraints abstracted by the assigned Boolean variables in a less-lazy fashion~\cite{sebastiani2007lazy}. The LRAModule implements the Simplex method equipped with branch-and-bound and cutting-plane procedures as presented in \cite{DM06}. We apply it on the linear constraints of any conjunction of \supportedLogics constraints. For a conjunction of nonlinear constraints \smtrat provides the modules GBModule, VSModule and CADModule, implementing Gröbner bases~\cite{JLCA_CAI13}, virtual substitution~\cite{Article_Corzilius_FCT2011} and cylindrical algebraic decomposition~\cite{Article_Loup_TubeCAD} procedures, respectively. Moreover, the module ICPModule uses ICP similar as presented in~\cite{GGIGSC10}, lifting splitting decisions and contraction lemmas to a preceding SATModule and harnessing other modules for nonlinear conjunctions of constraints as backends. The exact procedure is going to be published. The module \cnfModule invokes **runBackends** on pas(CNFerModule) being the CNF of rcv(CNFerModule), and the module PreprocessingModule performs some preprocessing based on factorizations and sum-of-square decompositions of polynomials.

***

### Infeasible subsets and lemmas