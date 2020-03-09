## Background

The [owl package](https://CRAN.R-project.org/package=owl) provides efficient implementations for Sorted L-One Penalized Estimation (SLOPE): generalized linear models regularized with the sorted L1-norm (Bogdan et al. (2015) <https://doi.org/10/gfgwzt>).

SLOPE is an extension of the lasso that gracefully handles heavily correlated predictors, which makes it a very attractive option for high-dimensional designs with with correlated predictors.

## Related work

The [SLOPE package](https://CRAN.R-project.org/package=SLOPE) also implements SLOPE, but only for OLS and dense input.

## Details of your coding project

The primary goal of this project is to improve the performance of the the owl package by testing and implementing new solvers for logistic regression, poisson regression, and multinomial logistic regression. At the time of writing, the owl package uses FISTA to solve these problems, while an ADMM (alternating direction methods of multipliers) solver has been implemented for ordinary least squares regression (in the development version). FISTA, however, converges slowly when predictors are correlated (which is exactly the problem that SLOPE is intended to solve!), so there is ample motivation for implementing more efficient solvers.

### Main objectives

* setup a test suite for benchmarking numerical solvers for solving SLOPE
  as a stand-alone R package using RcppArmadillo
* implement solvers for logistic regression, poisson regression, and
  multinomial regression, at the minimum including FISTA, ADMM,
  and proximal Newton
* compare solvers using the test suite
* implement the solvers in the owl package
* supplement documentation in the owl package to include information
  regarding the chosen implementation
* prepare and submit an update to CRAN

### Bonus objectives

* extend the functionality of the package to include multivariate gaussian
  regression
* extend the multinomial logistic regression model to allow a group SLOPE
  penalty

## Expected impact

SLOPE is a useful model that is gaining interest in the
statistical community. The owl package features the currently most
efficient implementation for this method, but it is slow when it comes
to handling correlated predictors since several of the models use
FISTA to solve the problem.

## Mentors

* EVALUATING MENTOR: Johan Larsson (<johan.larsson@stat.lu.se>) is a PhD student in statistics at the Department of statistics, Lund University and author of the R package owl (as well as eulerr and qualpalr). Johan was mentor for the R GSOC project sgdnet 2019 and student for the same project 2018.
* Jonas Wallin (<jonas.wallin@stat.lu.se>) is an assistant professor at the department of statistics, Lund University. PhD in mathematical statistics.

Students, please contact mentors below after completing at least one
of the tests below.

## Tests

Students, please do one or more of the following tests before
contacting the mentors above. Please observe that you need to have experience in both R and C++ to participate in this
project.

MENTORS: write several tests that potential students can do to demonstrate their capabilities for this particular project.
Ask some hard questions that will give you insight about how the students write code to solve problems. You'll see that the harder the questions that you ask, the easier it will be for you to choose between the students that apply for your project!
 Please modify the suggestions below to make them specific for your project.

- Easy: download the R package owl. Fit SLOPE and lasso (hint: see the `lambda` argument in `owl()`) models **using the owl package** to the `abalone` data set that comes with owl. Plot the results. What are the similarities and differences?
- Medium: write a function using RcppArmadillo that computes the proximal operator for SLOPE using Algorithm 3 (FastProxSL1) from Bogdan et al 2015 (SLOPE: adaptive variable selection via convex optimization). Compare the result with `SLOPE:::prox_sorted_L1()` (observe that this function uses a different algorithm than the one you are supposed to implement)
- Hard: write an R package using RcppArmadillo (as a backend) that uses FISTA or ADMM to solve ordinary least squares regression using SLOPE. Make use of the function to compute the proximal operator that you implemented in the previous test.

## Solutions of tests

Students, please post a link to your test results here.
- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.
