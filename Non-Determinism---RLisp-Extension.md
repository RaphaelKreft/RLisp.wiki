# Project Documentation for the Implementation of Non-Determinism in RLisp

## Properties and Goals

- support for non-determinism in RLisp via amb-evaluator and special driver loop
- 1st version has seperate driver-loops and evaluators for non-determinism and plain RLisp
- 2nd version: desired to have both styles combined in one system(Rlisp normally usable without need to choose between plain RLisp or Non-Determionism)

- Implementation via amb with chronological backtracking
- Inspired by chapter 4.3.3 in the Book "Structure and Interpretation of Computer Programs"