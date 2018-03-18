## What is Solver Based PCG?
Procedural content generation (PCG) that is programmed to take into account game rules or constraints is referred to as the solver - based method PCG[1]. Programmers use constraint solvers to input the rules/ constraints either logically or mathematically. Using PCG without the use of constraint solvers could result in game content that is impossible to use or a level that is impossible to complete[2].

## SAT Solvers
Boolean satisfiability problem/ propositional satisfiability problem (shortened to SATISFIABILITY or SAT) can be implemented with any programming language[5] which is unlike ASP or any high level language solver, which is a tool with its own language. SAT solvers are expensive processes, though engines specially for SAT solver - method PCG have improved[4]. Writing your own in C/ C++/ Python etc would need to be written with optimisation in mind.

## ASP Solvers
Answer set programming (ASP) also called disjunctive logic programming (DLP) is a high level language that is praised for being simple to use[3]. An ASP solver uses normal logic and easy mathematics with its own detailed language. Most importantly it has in built optimisation options, as the solver-based method of PCG is an expensive process optimisation must be considered. The ASP uses a grounding phase first which translates the easy to use language into something the solver understands. Then the second phase is the actual search for the design solution that takes into account all the constraints mentioned by the programmer[4].

## Tanagra
Tanagras platform level design tool algorithm created by Smith and Whitehead takes into account character constraints such as how far or high a character can jump when generating the platform level design[1][6].

## References
[1] Georgios N.Yannakakis and Julian Togelius - Artificial Intelligence and Games

[2] Smith, A.M. and Mateas, M., 2011. Answer set programming for procedural content generation: A design space approach. IEEE Transactions on Computational Intelligence and AI in Games, 3(3), pp.187-200.

[3] Bonatti, P., Calimeri, F., Leone, N. and Ricca, F., 2010, January. Answer set programming. In A 25-year perspective on logic programming (pp. 159-182). Springer-Verlag.

[4] Heule, M. and Schaub, T., 2015, January. What's Hot in the SAT and ASP Competitions. In AAAI (pp. 4322-4323)

[5] http://sahandsaba.com/understanding-sat-by-implementing-a-simple-sat-solver-in-python.html Accessed - 17/03/2018

[6] Smith, G., Whitehead, J. and Mateas, M., 2011. Tanagra: Reactive planning and constraint solving for mixed-initiative level design. IEEE Transactions on Computational Intelligence and AI in Games, 3(3), pp.201-215.