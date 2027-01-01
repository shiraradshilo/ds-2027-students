# Unit 2: Introduction

<!-- class-kit:start -->
<!-- Written by Class Kit at each update: edit outside these two marks. -->

## Home Session Companion

- [Home Session Companion](https://shiraradshilo.github.io/ds-2027-students/companion/unit2/)

## Home sessions

- [U02 study guide](home-sessions/U02-study-guide.pdf)

## Bring to class

- [U02 bring to class](bring-to-class/U02-bring-to-class.pdf)

## Guiding questions

What you should be able to answer after the home sessions.

### Home session 1: Why insertion sort is correct

- `U02-S01-G1` What is the loop invariant of INSERTION-SORT? Why is "A[1:i−1] is sorted" not enough to prove that the algorithm is correct?
- `U02-S01-G4` Follow Figure 2.2. At the start of each iteration, which elements does A[1:i−1] hold? Are they sorted?
- `U02-S01-G2` How do initialization, maintenance and termination prove that INSERTION-SORT is correct? Why does the termination step use the value i = n + 1?

### Home session 2: Reading pseudocode line by line: the RAM model and the cost of each line

- `U02-S02-G1` What are the conventions of the course's pseudocode? Where does INSERTION-SORT rely on them?
- `U02-S02-G2` What is the RAM model, and why do we analyse algorithms in it rather than by timing a program? Which instructions take constant time in this model?
- `U02-S02-G3` What is the running time T(n) of insertion sort, and how is it computed? How many times does line 1 run? How many times does line 5 run?
- `U02-S02-G4` Which inputs of size n give insertion sort its best and its worst running time, and why is the first a linear function of n and the second a quadratic one?

### Home session 3: From order of growth to divide and conquer

- `U02-S03-G1` Why do we usually describe an algorithm by its worst-case running time, and why is it right to say that insertion sort is Θ(n²) in the worst case but Θ(n) in the best case?
- `U02-S03-G4` Is insertion sort's average case closer to its best case or to its worst case? Why?
- `U02-S03-G2` What are the divide, conquer and combine steps of divide and conquer? How does MERGE-SORT carry out each one? Follow Figure 2.4: in what order are the calls and the merges made?
- `U02-S03-G3` How does MERGE combine two sorted subarrays through the arrays L and R — what do i, j and k index, and what happens once one of L and R has been used up?

### Home session 4: How fast is merge sort?

- `U02-S04-G1` Why does MERGE run in Θ(n) time, even though it has five loops?
- `U02-S04-G2` What could be a loop invariant for MERGE's first while loop (lines 12–18)? What does it say about A[p:k−1] at the start of each iteration? How do the last two while loops complete the proof that MERGE is correct?
- `U02-S04-G3` How do merge sort's divide, conquer and combine steps give its recurrence T(n) = 2T(n/2) + Θ(n)?
- `U02-S04-G4` Why does each level of merge sort's recursion tree cost c₂n in total? How does this give Θ(n lg n)?
- `U02-S04-G5` How do you prove by induction that the recursion tree of T(n) = 2T(n/2) + c₂n has lg n + 1 levels?
- `U02-S04-G6` Why is Θ(n lg n) better than insertion sort's worst case, Θ(n²), for large n?

<!-- class-kit:end -->
