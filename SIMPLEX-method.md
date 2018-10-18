# **CONTENT**
<ol>
<li> <a href ="#simplex-method">SIMPLEX METHOD</a></li>
<ol>
<li><a href ="#what-is-it">What is it?</a></li>
</ol>
<li><a href ="#objectives">OBJECTIVES</a></li>
<ol>
<li><a href ="#objective-of-the-group">Objective of the group</a></li>
<li><a href ="objective-of-the-method">Objective of the method</a></li>
</ol>
<li><a href ="#theoretical-framework">THEORETICAL FRAMEWORK</a></li>
<ol>
<li><a href ="#feasible-solution">Feasible Solution</a></li>
<li><a href ="#optimal-solution">Optimal Solution</a></li>
<li><a href ="#multiple-optimal-solution">Multiple Optimal Solution</a></li>
<li><a href ="#unbounded-solution">Unbounded Solution</a></li>
<li><a href ="#infeasible-solution">Infeasible Solution</a></li>
<li><a href ="#basic-variable">Basic Variable</a></li>
<li><a href ="#non-basic-variable">Non-basic Variable</a></li>
<li><a href ="#slack-variable">Slack Variable</a></li>
<li><a href ="#surplus-variable">Surplus Variable</a></li>
<li><a href ="#artificial-variable">Artificial Variable</a></li>
<li><a href ="#big-m-method">Big-M Method</a></li>
</ol>
<li><a href ="#process">PROCESS</a></li>
<li><a href ="#examples">EXAMPLES</a></li>
<li><a href ="#bibliography">BIBLIOGRAPHY</a></li>
</ol>

# **SIMPLEX METHOD**

![https://en.wikipedia.org/wiki/Simplex_algorithm](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/240px-Simplex-method-3-dimensions.png)
  
### *What is it?*

It is an analytic method for solving problems of linear programming using algebraic operations. This method provides a  strategy for evaluating the feasible results finding the optimal value of the objective function.

# **OBJECTIVES**

### *Objective of the group:*

Due to the lack of free technological tools that work as a support for teaching industrial engineering's subjects, the objective of the SIMPLEX method group of ALIEN is to design and develop a module that can be used for solving linear programming problems with more than two variables. This module is meant to be part of a program with different engineering techniques, which is hoped to be applied in education, for students to be aware of the scope of the engineering tools, understanding their importance in the industry and in real life situations. 

![https://codeburst.io/optimizing-compilation-time-for-swift-code-e692376085a6](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/process.jpeg)

### *Objective of the method:*

The iterative procedure followed in the Simplex method improves step by step the solution obtained. The purpose of the method is to find the optimal solution that satisfies the constraints of a problem. It is used for maximizing profit, production, minimizing costs, resources, among others. 

# **THEORETICAL FRAMEWORK**

* ###   **Feasible solution**

A solution where all the constraints are satisfied.

* ###  **Optimal Solution**

It is the feasible solution where the objective function reaches the minimum or maximum value depending on the purpose of the problem. The optimal solution can be a globally optimal solution which means that there are no alternative feasible solutions with better values in the objective function.

* ###  **Multiple Optimal Solution**

This special case occurs when the objective function is parallel to one of the constraints. It can be noticed if in the z-row value for one or more non-basic variable is zero. This value indicates that the non-basic variable can be made basic altering the value of the variable without changing the value of z.

* ###  **Unbounded Solution**

This special case occurs if the value of a variable is increased indefinitely and the constraints are not violated. This means that the feasible region is unbounded at least in one direction. Therefore, the objective function value can be increased indefinitely because there is not a limit. This means that the problem has been poorly formulated or conceived. It can be noticed if there is no positive ratio (the value is either negative or infinitive). This indicates that no variable is ready to leave the basis, though a variable is ready to enter.

* ###  **Infeasible Solution**

This special case occurs in the Big-M Method in which artificial variables are used. It can be noticed if at least one artificial variable has a value not equal to zero, the problem would not have a feasible solution because the artificial variables are introduced within an equality and in case of having a value different from 0, it would not be fulfilled.

* ###   **Basic Variable**

Is a variable in the basic solution (also called basis) and whose value is not equal to zero.

* ###   **Non-basic Variable**

Is a variable not in the basic solution (also called basis) and whose value is equal to zero.

* ###   **Slack Variable**

It is added to a less than or equal constraints in order to get a convenient equation for the simplex method, in this case, the convenient equation is an equality constraint.

* ###   **Surplus Variable**

This type of variable is also called ‘Negative Slack Variable’. It is added to greater than or equal constraints in order to get a convenient equation for the simplex method, in this case, the convenient equation is an equality constraint.

* ###   **Artificial Variable**

This type of variable is used in the "Big M Method" and it is added to greater than or equal and equality constraints to get an initial solution to an LP problem.

* ###  **Big M Method**

This method applies to problems with "greater-than" and "equality" constraints. It does so by associating the constraints with large negative constants which would not be part of an optimal solution if it exists.

# **PROCESS**

![](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/Diagrama%20de%20flujo.jpg)

* ###  **PART 1**

![](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/Diagrama%20de%20flujo%20-%20IMAGEN%20(1).jpg)

1. Adapt the model 

2. Identify the nature of constraints

![](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/constraints.PNG)
http://www.phpsimplex.com/en/simplex_method_theory.htm#msimplex

3. Normalize constraints 

* ###   **PART 2**

![](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/Diagrama%20de%20flujo%20-%20IMAGEN2.jpg)

* ###   **PART 3**

![](https://github.com/icesivip/alien/blob/master/MetodoSimplexToPL/Diagrama%20de%20flujo%20-%20IMAGEN%20(3).jpg)

# **EXAMPLES**

[MAXIMIZATION PROBLEM](https://www.youtube.com/watch?v=M8POtpPtQZc)

[DUAL SIMPLEX METHOD PROBLEM](https://www.youtube.com/watch?v=KLHWtBpPbEc)

# **BIBLIOGRAPHY**


> Mirzaei, S., Special Cases of Linear Programming Problem-Part1:Degeneracy Condition, Obtained from: https://www.youtube.com/watch?v=pVWsXZh81IU (minute 3)

> Chinneck, J.W., Practical Optimization: a Gentle introduction, Chapter 4, Obtained from: http://www.sce.carleton.ca/faculty/chinneck/po/Chapter4.pdf

> PHP Simplex., Simplex method theory, Obtained from: http://www.phpsimplex.com/en/simplex_method_theory.htm#msimplex


