

\usepackage[left]{lineno}

\linenumbers

\modulolinenumbers

\usepackage{helvet}

\renewcommand*\familydefault{\sfdefault}

\usepackage[T1]{fontenc}

The line numbers referred to below are from the track changes version of
the manuscript.

**Reviewer \#1 (Comments for the Author (Required)):**

**This submission describes an R package to identify chimeras.**

**I suggest that the authors provide benchmarks if they are to state
that the speed and memory performance are similar to rchime. Along with
this, please provide specs of the computer used for the runs (processor,
memory, storage, OS and specific dataset used for testing). You can
provide statistics in text or in a table accordingly.**

Thank you for this suggestion. We have moved the text from L25-27 and
added a paragraph at L42-49 describing the benchmarks for the *de novo*
chimera detection approach.

**Reviewer \#2 (Comments for the Author (Required)):**

**Thank you for your submission. The rchime package provides a useful
implementation of chimera detection within R. The software is
accompanied by extensive documentation, example data, automated tests,
and a public issue tracker. I was able to install the package and run
the included example data without difficulty. The analysis completed
successfully and produced the expected output. The package represents
substantial effort and should be useful to the microbial community.**

**I have only two comments:**

**1. Please identify the version of rchime described in the manuscript.
The repository provided for review identifies the current version as
v0.1.3.**

We have yet to release a v0.1.3. Rather, v0.1.2 is what is released on
the GitHub repository and CRAN. The version number has been included at
L54.

**2. The manuscript states that the speed and memory performance of
rchime are similar to those of VSEARCH. Please provide a reference or
link to benchmarking results supporting this comparison. If this
comparison has not been formally evaluated, please remove or qualify the
statement.**

This has been updated as described above in our response to Reviewer 1’s
suggestion.

**Otherwise, the manuscript and associated software satisfy the MRA
requirements for software announcements.**

We’re grateful for the positive feedback from the two reviewers
including their ability to use rchime and the contributions they expect
it will have in the field.
