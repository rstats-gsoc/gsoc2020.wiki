`rco`: The R Code Optimizer
================

## Background

<!-- Explain the motivation for your coding project. What problem would it solve? -->

A brief search on the web suffices to notice that R is slow compared to
other popular programming languages. *“The R interpreter is not fast and
execution of large amounts of R code can be unacceptably slow”* \[1\].
The main reason for this is because *“R was purposely designed to make
data analysis and statistics easier for you to do. It was not designed
to make life easier for your computer”* \[2\]. Currently the most widely
used R interpreter is [GNU-R](https://cran.r-project.org/), although
there are several implementations of R interpreters that attempt to
improve execution speed \[3–8\], *“switching interpreters is something
to consider carefully”* \[9\].

*“Beyond performance limitations due to design and implementation, it
has to be said that a lot of R code is slow simply because it’s poorly
written. Few R users have any formal training in programming or software
development … This means that it’s relatively easy to make most R code
much faster”* \[2\].

*“It is important to pursue efficiency issues, and in particular,
speed”* \[10\]. *“A good deal of work is going into making R more
efficient. Much of this work consists of reimplementing interpreted R
code”* \[1\].

Thanks to the GSoC program, last year, the student [Juan Cruz
Rodriguez](https://jcrodriguez.rbind.io/) developed the [`rco` R
package](https://jcrodriguez1989.github.io/rco/). This package analyzes
R code and, automatically, applies different **optimization strategies**
that return an R code that **runs faster**. Although seven automatic
code optimization strategies were developed in `rco` during this past
GSoC project, dozens of others remain to be developed. That is why in
this new edition of GSoC, it is proposed to continue working on the
`rco` package, the main tasks will be the development of new
optimization strategies, improve its usability and fix
bugs.

## Related work

<!-- What other R packages with similar functionality already exist? Why aren't they good enough? -->

To the best of our knowledge, apart from `rco`, the only existing tool
to automatically optimize R code is the [`compiler`
library](https://stat.ethz.ch/R-manual/R-devel/library/compiler/html/00Index.html).
The high impact of such library was demonstrated as it was added to
GNU-R since version *2.13.0*. Although the `compiler` library manages,
in certain cases, to improve the execution time of the R code, its main
objective is to [compile expressions into byte
code](https://stat.ethz.ch/R-manual/R-devel/library/compiler/html/compile.html).
Since the main goal of the `compiler` package is not optimization, it is
that this library leaves aside several optimization strategies commonly
[known by the
community](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
\[11\]. In addition to this, as the result of applying the functions of
the `compiler` library is byte code, it does not allow the user to
easily understand which modifications make their code more efficient.

Other types of related work include blog posts, web pages, and books
that provide tips and guides to follow in order to omptimize R code
\[2,9,12–16\]. Although intuitive and easy to apply strategies are found
in these texts, none of them provide an automatic way of optimizing the
code.

Automatic code optimization strategies were firstly implemented for
compiled languages, the best known example being the [GNU Compiler
Collection](https://gcc.gnu.org/) (gcc; formerly called GNU C Compiler).
This C code compiler was initially developed more than 30 years ago and
implements more than [100 different code optimization
techniques](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html).
While it is known that R is interpreted and therefore certain
optimization techniques for compiled code cannot be implemented, many of
these ideas can be applied to interpreted languages. As a precedent of
interpreted languages that have tools for code optimization are the case
of [PMD](https://pmd.github.io/) for Java, or
[Vulture](https://github.com/jendrikseipp/vulture) and
[PyCC](https://github.com/kevinconway/pycc) for
Python.

## Details of your coding project

<!-- What exactly do you want your student to code in the 3-month deadline? What functions? What do they do? Docs? Tests? Vignettes? -->

The tasks to be carried out during the present summer of code project
will be:

### Development of new optimization strategies

  - Study several code optimization strategies. Evaluate the
    **complexity of implementing** them in R, and their **efficiency
    gains** (mainly speed).
  - Rank the optimization strategies based on *efficiency gain* against
    *complexity*.
  - Develop (tests, document, etc.), at least, five of these
    optimization strategies.

#### Examples of such optimizations strategies are:

Common optimization strategies:

  - [Jump threading](http://rpubs.com/IACCancu/462499)
  - [Inline expansion](http://rpubs.com/IACCancu/462500)

R-specific optimization strategies:

  - [Data frame single value
    extraction](http://rpubs.com/IACCancu/462501)
  - [Data frame single column
    extraction](http://rpubs.com/IACCancu/462502)

### Improve usability and fix bugs

As can be seen at the [GitHub page of
`rco`](https://github.com/jcrodriguez1989/rco/), there are plenty of
issues and pull requests to work on in order to improve the package’s
usability. The student will have to review all these topics and decide
which one deserves working on, which will be discussed with
mentors.

## Expected impact

<!-- Mentors, please explain how this project will produce a useful package for the R community. -->

  - Since the output of the package functions will be R code, it is
    expected to be used to teach/learn efficient coding practices.
  - The most ambitious impact of this project would be to replicate the
    success generated by the `compiler` package. Even more, a pipeline
    of `R Code Optimizer %>% compiler` would generate great results.
    While this expectation sounds ambitious, by checking the correctness
    of the implementation of each optimization strategy then this
    objective would be a
reality.

## Mentors

<!-- Students, please contact mentors below after completing at least one of the tests below. -->

Students, please contact mentors below after completing at least one of
the tests below.

1.  EVALUATING MENTOR: [Dr. Juan Cruz
    Rodriguez](http://jcrodriguez.rbind.io/) - was the creator of the
    `rco` package during [the GSoC 2019
    project](https://summerofcode.withgoogle.com/archive/2019/projects/6300906386096128/).
    He has a great knowledge of high-performance computing, optimizing
    compilers, low-level programming, etc. He has been working with the
    R language for more than six years, and he has several R packages
    developed, with some of them published on
    [Bioconductor](https://bioconductor.org/packages/MIGSA/) and
    [CRAN](https://CRAN.R-project.org/package=rflights). He has been a
    Google Code-in 2019 mentor.

2.  Mr. Mauricio "Pachá" Vargas Sepúlveda - has industry-class knowledge of R, Shiny and relational databases. He has been working with the R language for more than five years, and he has several R packages developed, with some of them published on rOpenSci <3 and CRAN with R Consortium funding in some of them.

## Tests

Students, please do one or more of the following tests before contacting
the mentors above.

Solutions must be submited via a pull request to the `rco` GitHub
repository.

  - Easy: write a chunk of code that would result automatically
    optimized by applying the `rco::optimize_files` function, and
    compare its execution time (with `microbenchmark::microbenchmark`)
    against the non-optimized code. This should be submited as a
    vignette named “rco-optimization-example-by-STUDENT.Rmd”.
  - Medium: [develop the
    code](https://jcrodriguez1989.github.io/rco/articles/contributing-an-optimizer.html#writing-the-code)
    of one optimization strategy, it can be one present at [the previous
    section](#examples-of-such-optimizations-strategies-are:).
  - Hard: [fully develop (code, tests &
    vignette)](https://jcrodriguez1989.github.io/rco/articles/contributing-an-optimizer.html)
    of one optimization strategy, it can be one present at [the previous
    section](#examples-of-such-optimizations-strategies-are:).

## Solutions of tests

Students, please post a link to your test results here.

  - Rahul Saxena &nbsp; [Github_Profile](https://github.com/hinduBale)  &nbsp; [Solutions](https://github.com/hinduBale/rco_test) &nbsp;[PR_1 for Column extraction *OLD*](https://github.com/jcrodriguez1989/rco/pull/147)  &nbsp;[PR_1 for Column extraction *NEW*](https://github.com/jcrodriguez1989/rco/pull/152) &nbsp; [PR_2 for Value Extraction](https://github.com/jcrodriguez1989/rco/pull/155)

## References

<div id="refs" class="references">

<div id="ref-ihaka2010r">

\[1\] R. Ihaka, R: Lessons learned, directions for the future, in: Joint
Statistical Meetings, The Authors, 2010.
<https://www.stat.auckland.ac.nz/~ihaka/downloads/JSM-2010.pdf>.

</div>

<div id="ref-wickham2014advanced">

\[2\] H. Wickham, Advanced r, Chapman; Hall/CRC, 2014.
<http://adv-r.had.co.nz/>.

</div>

<div id="ref-mran">

\[3\] Microsoft r open, 2018. <https://mran.microsoft.com/open>.

</div>

<div id="ref-pqr">

\[4\] PqR - a pretty quick version of r, 2018.
<http://www.pqr-project.org/>.

</div>

<div id="ref-renjin">

\[5\] Renjin, 2018. <http://www.renjin.org/>.

</div>

<div id="ref-fastr">

\[6\] FastR, 2018. <https://github.com/oracle/fastr>.

</div>

<div id="ref-riposte">

\[7\] Riposte, a fast interpreter and jit for r, 2015.
<https://github.com/jtalbot/riposte/tree/library>.

</div>

<div id="ref-rho">

\[8\] Rho, 2017. <https://github.com/rho-devel/rho>.

</div>

<div id="ref-gillespie2016efficient">

\[9\] C. Gillespie, R. Lovelace, Efficient r programming, O’Reilly
Media, Incorporated, 2016. <https://csgillespie.github.io/efficientR/>.

</div>

<div id="ref-ihaka1998r">

\[10\] R. Ihaka, R: Past and future history, Computing Science and
Statistics. 392396 (1998).
<https://www.stat.auckland.ac.nz/~ihaka/downloads/Interface98.pdf>.

</div>

<div id="ref-cooper2011engineering">

\[11\] K. Cooper, L. Torczon, Engineering a compiler, Elsevier, 2011.
<https://www.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-088478-0>.

</div>

<div id="ref-burns2012r">

\[12\] P. Burns, The r inferno, 2011.
<https://www.burns-stat.com/pages/Tutor/R_inferno.pdf>.

</div>

<div id="ref-fast_r_code">

\[13\] Fast r code, n.d. <http://www.dartistics.com/fast-r-code.html>.

</div>

<div id="ref-strategies_to_speedup_r_code">

\[14\] Strategies to speedup r code, 2016.
<https://datascienceplus.com/strategies-to-speedup-r-code/>.

</div>

<div id="ref-faster">

\[15\] FasteR\! HigheR\! StrongeR\! - a guide to speeding up r code for
busy people, 2013.
<http://www.noamross.net/blog/2013/4/25/faster-talk.html>.

</div>

<div id="ref-making_r_code_faster">

\[16\] Making r code faster : A case study, 2017.
<https://robinsones.github.io/Making-R-Code-Faster-A-Case-Study/>.

</div>

</div>
