SMT-RAT contributes a toolbox for composing an SMT compliant solver for its supported logics, that means it is incremental, supports backtracking and provides reasons for inconsistency. The resulting solver is either a fully operative SMT solver, which can be applied directly on SMT-LIB files, or a theory solver, which can be embedded into an SMT solver in order to extend its supported logics by those provided by SMT-RAT.

We are talking about composition and toolbox, as SMT-RAT contains implementations of many different procedures to tackle, e.g, QF_LRA, QF_LIA, QF_NRA, or QF_NIA, each of them embedded in a module with uniform interfaces. These modules form the tools in the toolbox and it is dedicated to a user how to use them for solving an SMT formula. We provide a self-explanatory graphical user interface (GUI), which we call SMT-XRAT, for the definition of a [graph-based strategy](https://github.com/smtrat/smtrat/wiki/1---System-Architecture#strategy) specifying which module(s) should be applied on which formula, taking into account the modules which were already involved.

## Concept
The underlying concept of SMT-XRAT is the user-guided, visual 
modeling of module compositions in form of graphs and their 
mapping onto their corresponding source code for SMT-RAT. A 
modeled graph expresses an intended strategy graph of the user. 
Both can easily be projected on each other, because the data 
structure of a strategy graph also describes a graph structure, 
as explained in the previous chapter. A mapping considers not 
only the modeled hierarchy of the SMT-RAT modules, but also 
their attributes. Furthermore the GUI complies the constraints 
of these attributes during the modeling process, for example 
priority values are required to be unique.

The GUI does not only support the visual creation of strategy 
graphs and their translation into source code, but also enables 
the user to integrate the translated source code into SMT-RAT or, 
if necessary, delete it subsequently. The conclusive work only 
involves a recompilation of SMT-RAT with the desired strategy 
graph instance to obtain a customized SMT solver.

### Main window structure
The main window structure of the SMT-XRAT application can be seen 
in Figure \ref{fig:smt-xrat_main_window}. It principally consists 
only of one large pane, which is called _strategy graph pane_. 
This pane embodies the workspace of the user and visualizes the 
composition of SMT-RAT modules, which are currently modeled. Only a
comparatively small area is occupied by a compact menu bar, which 
offers for instance the exportation of a strategy graph into SMT-RAT.
\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_main_window.png}
  \end{center}
  \caption{The main window of the \smtxrat application in its initial state.}
  \label{fig:smt-xrat_main_window}
\end{figure}

### Strategy graph pane
The graphs, which can be modeled in the strategy pane, must be acyclic, directed and weakly 
connected. Nodes represent SMT-RAT modules and edges represent the call 
hierarchy of them. Both of the element types are labeled to display all 
necessary and editable module attributes within the visualization.
Modeling strategy graphs on the pane implies the interactive operations 
of adding, editing and deleting modules and also aligning elements, 
if desired by the user.

\subsubsection{Adding backends}
\label{sec:adding_backends}
\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_condition_ttt.png}
  \end{center}
  \caption{The small rectangles alongside the edges reveal the hidden condition of a backend.}
  \label{fig:smt-xrat_condition_ttt}
\end{figure}

An initial visualization of the pane contains the inevitable _Start_ 
module of an SMT solver, which displays no attributes, but marks the 
starting point for the user to create the desired strategy graph. 
The user can simply consider the _Start_ module as the front-end of an 
SMT solver where, e.g., formulas of the supported logics are passed to. Building up a composition of 
modules occurs by appending backends to the _Start_ module and then to 
the newly appended backends and so forth. When appending a backend to a 
selected module, a dialog window requests the operating user to input a 
condition and to choose the type of SMT-RAT module for the new backend. 
The GUI provides a special input interface to enter conditions, which is 
explained later. For each appended backend a new node as well as a directed 
edge from the originating module to this new node is drawn in the visualization. 
In this way, the graph gradually arises on the pane.  A node is labeled with its 
type of SMT-RAT module whereas an edge holds its condition and an automatically 
assigned priority value. Initially this priority value is always the total number 
of currently existing modules minus 1, as the _Start_ module is not 
counted. As the user-defined conditions might get quite long, they cannot be directly 
seen on the strategy graph pane. Instead, a small rectangle alongside the 
edge reveals them quickly on request. The user needs to point the mouse cursor 
over a rectangle to obtain its corresponding tool tip text, which shows the 
hidden condition, as can be seen in Figure \ref{fig:smt-xrat_condition_ttt}.
This leaves the graph compact and helps to concentrate on the more essential 
aspect of modeling an execution hierarchy. The user can choose to input an 
own condition or leave it by the default value of ```TRUE```, which, as 
described before, means that given a formula the condition is always satisfied and,
hence, the backends will always be used. 
To point out better which modules contain default conditions and which do not,
the color of a rectangle containing a default condition is green and otherwise 
orange.

### Specifying conditions
When adding a module to the strategy graph pane, the user has to input a valid
condition for its intended use as backend. A valid condition is a propositional 
formula of [properties of an SMT formula](https://github.com/smtrat/smtrat/wiki/1---System-Architecture#strategy) allowing negation, equivalence, exclusive or, implication,
conjunction and disjunction. The set of propositions is dynamically 
loaded from the SMT-RAT source code each time the GUI is started.

In order to ease the input process of a condition and to improve the usability, 
a specialized text area is used. Initially, it contains
the default proposition value ```TRUE```. The window also contains a combo box, 
where the user has the possibility to choose a proposition value from. A chosen 
proposition value can then be copied to the current caret position of the text area. 
Should the occasion arise that the user selects a part of an entered condition 
beforehand, it is simply overwritten by the chosen proposition value. The user can
only input proposition values by using this combo box. Proposition values cannot
be typed into the text area directly. On the one side, this simply prevents mistyping
and, on the other side, the list of propositions might be changed between releases
of SMT-RAT, as stated before. In many cases it will not be sufficient to use conditions,
which contain just one single proposition. When requiring a Boolean combination of 
conditions, the above stated logical operators are needed. Although, the 
characters of the operators are generally not present on a keyboard, they can just
be typed into the specialized text area of the dialog window. To type in the 
conjunction operator ```and```, for instance, the user simply needs to hit the 
key `c' on the keyboard.

In order to increase the user experience even further, the text area treats the
single characters of an inserted proposition value as a block, which cannot be
entered by the caret of the text area. This means, that if the caret is positioned
directly left of an inputted proposition value and the user navigates the caret to
the right, it will jump to the position directly right of the proposition. The
caret will never appear between the characters of a single proposition value. This
is the analogous case for selecting and deleting proposition values. All characters
of a proposition value are always selected, deselected or deleted at once.

The text area allows to copy and paste conditions or parts of it. Text, which should
be pasted into the text area, is checked to guarantee, that it only contains allowed
values. Otherwise it will be refused. Allowed values cover proposition values, the
characters used to express logical operators and parenthesis.

When the user confirms the dialog window, the implemented recursive descent parser of
SMT-XRAT checks, whether the inputted condition is valid or not. In case it is not, the user will be returned to the dialog window to re-edit the condition, as can be seen in Figure~\ref{fig:smt-xrat_condition_wrong}.
Otherwise the inputted condition is adopted for the backend.

\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_condition_wrong.png}
  \end{center}
  \caption{A wrong condition has been inputted by the user.}
  \label{fig:smt-xrat_condition_wrong}
\end{figure}

### Manipulating the strategy graph
Besides the capability of adding modules, the strategy graph pane gives the user
also the possibility to remove and edit them subsequently.

The deletion of a single module implicates that all of its succeeding modules in
the composition hierarchy will be removed as well. The strategy graph pane is only
allowed to contain one weakly connected graph. Furthermore, when deleting
one or implicitly more modules, the priority values of all remaining modules might
automatically be adjusted to comply the constraints of the priority values (the priority
value of an edge is always greater than the priority values of its preceding edges).
However, the logical priority order remains untouched.

When editing modules, the same dialog window is displayed as for adding modules.
The window components are already filled in with the attributes of the corresponding
module. However, priority values are not manipulated via this dialog window. As said before,
priority values are automatically assigned, when a module is created, and they are 
displayed alongside the edges. The user can manually change the priority order by 
pushing the priority value of a lower prioritized module in front of the priority
value of a higher prioritized one. The user achieves this by using the mouse pointer
to draw a dashed arrow from the edge label of that lower prioritized module to the
edge label of the higher prioritized module, as it is illustrated by Figure~\ref{fig:smt-xrat_priority_a}. Afterwards the lower prioritized module will have a higher
priority than the other one. The priority values of the modules might just be swapped.
If this is not possible, the priority values of the modules and of their preceding modules
are adjusted automatically, so that as a result, the newly prioritized module will be
ordered logically before the other one. The adaptation of the priority values is
emphasized by Figure~\ref{fig:smt-xrat_priority_b}.
\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_priority_a.png}
  \end{center}
  \caption{Priority values before changes are set.}
  \label{fig:smt-xrat_priority_a}
\end{figure}

\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_priority_b.png}
  \end{center}
  \caption{Intentionally changed and automatically adapted priority values.}
  \label{fig:smt-xrat_priority_b}
\end{figure}

### Further functionalities
Further features of the GUI are reached through the menu bar. The most important
and also necessary functionality is the management of strategy graphs inside
the SMT-RAT source code, e.g., the translation of a strategy in the GUI into source code
of SMT-RAT. To export a currently modeled strategy graph, the user simply needs 
to open the corresponding dialog window and choose a name. Figure~\ref{fig:managing_smt_solvers}
shows an example for exporting the current strategy graph and naming it 
SMT-XRAT. The GUI will then fulfill the translation and integration process. 
The same dialog window also lists all existing strategy graphs, which are currently 
integrated in the source code, and gives the opportunity to delete them separately.
This can be seen for the existing strategy graph ```NRATSolver``` of the example.

The remaining features hold by the menu bar are not mandatory, but improve the creation 
process and usability. For example, the GUI allows the user to save the current strategy
graph into an XML file. This file can then be opened again for later editing or it can be
exchanged with another user. Another practical feature is the ability to save a screen shot
of the strategy graph pane into an image file. Such image files can be used to discuss
strategy graphs, when it is not desired to run the GUI.
\begin{figure}[ht]
  \begin{center}
    \includegraphics[width=0.9\textwidth]{graphics/smt-xrat_manage_solvers.png}
  \end{center}
  \caption{Managing SMT solvers in the SMT-RAT source code.}
  \label{fig:managing_smt_solvers}
\end{figure}