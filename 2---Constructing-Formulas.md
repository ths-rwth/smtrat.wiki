A detailed description to the formula, constraint and polynomial data structures can be found in the [manual](https://github.com/smtrat/smtrat/blob/master/manual/manual_smtrat-2.0.0.pdf) and the [CArL documentation](http://smtrat.github.io/carl/). Here are some basic facts and a small example, how to create a formula when using SMT-RAT as a library.

A formula is stored as a directed acyclic graph, where the intermediate nodes represent the Boolean operations on the sub-formulas represented by the successors of this node. The leaves (nodes without successor) contain either a Boolean variable, a constraint or an uninterpreted equality. Note that equal formulas, that is formulas being leaves and containing the same element or formulas representing the same operation on the same sub-formulas are stored once and are therefore physically the same objects.

A formula being a leave wraps the corresponding objects representing a Boolean variable, a constraint or an uninterpreted equality. A Boolean combination of Boolean variables, constraints and uninterpreted equalities consists of a Boolean operator and the sub-formulas it interconnects. For this purpose we either firstly create a set of formulas containing all sub-formulas and then construct the Formula or (if the formula shall not have more than three sub-formulas) construct the formula directly passing the operator and sub-formulas. Formulas, constraints and uninterpreted equalities are non-mutable, once they are constructed.

We give a small example constructing the formula 

with the Boolean variable b and the real-valued variables x and y, for demonstration. Furthermore, we construct the QF_UF formula

with u, v and w being uninterpreted variables of not specified domains S and T, respectively,
and f being a binary uninterpreted function with not specified domain SxS->T.

Firstly, we show how to create real and integer valued, Boolean and uninterpreted variables:

```carl::Variable x = smtrat::newVariable( "x", carl::VariableType::VT_REAL );```

```carl::Variable y = smtrat::newVariable( "y", carl::VariableType::VT_REAL );```

```carl::Variable i = smtrat::newVariable( "i", carl::VariableType::VT_INT );```

```carl::Variable b = smtrat::newVariable( "b", carl::VariableType::VT_BOOL );```

```carl::Variable u = smtrat::newVariable( "u", carl::VariableType::VT_UNINTERPRETED );```

```carl::Variable v = smtrat::newVariable( "v", carl::VariableType::VT_UNINTERPRETED );```

```carl::Variable w = smtrat::newVariable( "w", carl::VariableType::VT_UNINTERPRETED );```

Uninterpreted variables, functions and function instances combined in equations or inequalities comparing them are constructed the following way.

```carl::Sort sortS = smtrat::newSort( "S" );

carl::Sort sortT = smtrat::newSort( "T" );

carl::UVariable uu( u, sortS );

carl::UVariable uv( v, sortT );

carl::UVariable uw( w, sortS );

carl::UninterpretedFunction f = smtrat::newUF( "f", sortS, sortS, sortT );

carl::UFInstance f1 = smtrat::newUFInstance( f, uu, uw );

carl::UEquality ueqA( uv, f1, false );

carl::UEquality ueqB( uw, uu, true );```

Next we see an example how to create polynomials, which form the left-hand sides of the constraints:

```smtrat::Poly px( x );

smtrat::Poly py( y );

smtrat::Poly lhsA = px.pow(2) - py;

smtrat::Poly lhsB = smtrat::Rational(4) * px + py - smtrat::Rational(8) * py.pow(7);```

Constraints can then be constructed as follows:

```smtrat::ConstraintT constraintA( lhsA, carl::Relation::LESS );

smtrat::ConstraintT constraintB( lhsB, carl::Relation::EQ );```

Now, we can construct the atoms of the Boolean formula

```smtrat::FormulaT atomA( constraintA );

smtrat::FormulaT atomB( constraintB );

smtrat::FormulaT atomC( b );

smtrat::FormulaT atomD( ueqA );

smtrat::FormulaT atomE( ueqB );```

and the formulas itself (either with a set of arguments or directly):

```smtrat::FormulasT subformulasA;

subformulasA.insert( smtrat::FormulaT( carl::FormulaType::NOT, atomC ) );

subformulasA.insert( atomA );

subformulasA.insert( atomB );

smtrat::FormulaT phiA( carl::FormulaType::AND, std::move(subformulasA) );

smtrat::FormulaT phiB( carl::FormulaType::NOT, atomA );

smtrat::FormulaT phiC( carl::FormulaType::OR, phiB, atomC );

smtrat::FormulaT phiD( carl::FormulaType::IMPLIES, phiA, phiC );

smtrat::FormulaT phiE( carl::FormulaType::XOR, atomD, atomE );```

Conjunctions and disjunctions n-ary constructors, a negation is a unary constructor and all the other Boolean operators are binary.