## Background

Package [**hyperSpec**](https://github.com/cbeleites/hyperSpec) provides "infrastructure" for working with [spectroscopic](https://en.wikipedia.org/wiki/Spectroscopy) data in R, e.g.

 - import functions for various proprietary file formats
 - plotting functions
 - functions that allow seamless or almost seamless use of **hyperSpec** objects with models as `pls::plsr()`, `MASS::lda()` etc.
 - arithmetic functions that allow typical preprocessing done with spectra such as intensity normalization.

Over the years, some parts of **hyperSpec** have seen a steady growth, in particular the file import functions. Unfortunately, this has lead to **hyperSpec** having many dependencies as well as a large base of test data (i.e. spectra files in a wide variety of proprietary [often binary] file formats), making **hyperSpec** not as easy to maintain as it could and should be:

- we had to switch to `git-lfs` for the test files as the git repo became too large - this causes a steep learning curve for potential contributors.
- File import tests and related vignettes are built offline, and not checked on CRAN. 
- Having a large number of dependencies makes **hyperSpec** vulnerable:  
We recently had a situation where a test on CRAN failed and as we were fixing this and getting ready to submit an update to CRAN, a dependency for a file import function became orphaned. We could not submit a fix for the first issue as long as the second was not fixed. Checking with our users that the proposed change in the dependency would not break their code took a while, so **hyperSpec** was archived on CRAN (thrown out) for some weeks. It would have been easily possible to deal with each of the two issues separately within the time frame granted by CRAN - but the combination caused a "lock down".

The aim of this GSoC proposal is three-fold:

1. Making **hyperSpec** easier to maintain by outsourcing e.g. file import functionality into specialized small packages.
2. Shielding **hyperSpec** against breaking due to changes in a dependency.
2. Provide better integration with other relevant existing packages with "bridging" packages.


## Related work

We'd like to better integrate some of the following packages with **hyperSpec**:

- Packages providing preprocessing for spectra: [**baseline**](https://CRAN.R-project.org/package=baseline) and [**EMSC**](https://CRAN.R-project.org/package=EMSC)  
  Claudia has contact to their creator/maintainer Kristian.
- **ggplot2** and **tidyverse**: **hyperSpec** has rudimentary `qplot()` functionality, and we recently started a
 [hyperSpec.tidyverse](https://github.com/cbeleites/hyperSpec.tidyverse) package to fortify **hyperSpec** for use with **dplyr** and **magrittr** functions.   

- File import: [**readJDX**](https://CRAN.R-project.org/package=readJDX)(maintained by Bryan)

There are a few packages that one may use instead of hyperSpec, but they are less extensive and instead specialized on particular applications or particular types of spectroscopy. Bryan maintains a long list of [FOSS packages for spectroscopy](https://bryanhanson.github.io/FOSS4Spectroscopy/).

## Details of your coding project

There are several possibilities from which the student can choose:

- Move file import functions out of **hyperSpec** into new packages
  and possibly implement import filters for new file formats.
- Fortify hyperSpec so that it integrates well with **tidyverse** (**dplyr**, **magrittr**).
- Provide spectroscopy-related functionality, i.e. integration with **baseline** and **EMSC** packages
- Provide integration with **matrixStats**

As this is quite modular, different parts can also be combined.

## Expected impact

This project should produce several *small* packages which provide two enhancements to the spectroscopy community:

- Small packages are easier to install, use and maintain than one big **hyperSpec** with lots of dependencies: they "shield" hyperSpec from dependency changes.
- Enhanced functionality for packages that "bridge" **hyperSpec** with other packages such as **baseline** or **EMSC**.

## Mentors

Students, please [contact us in the **hyperSpec** GSoC 2020 issue](https://github.com/cbeleites/hyperSpec/issues/99) after completing at least one of the tests below. 

- [Claudia Beleites](https://github.com/cbeleites) (<claudia.beleites@chemometrix.gmbh>) - creator of **hyperSpec**, chemist/spectroscopist, mentored with R/GSoC several times 
- [Bryan Hanson](https://github.com/bryanhanson), EVALUATING, creator of **readJDX** and **Chemospec**, mentored with R/GSoC several times  (incl. together with Claudia)
- [Roman Kiselev](https://github.com/ximeg) (<roman.kiselev@stjude.org>) - contributor to **hyperSpec**, engineer/spectroscopist, also Python expert.

## Tests

**Please contact us if you are stuck with your task. These tests are unlike an exam in that there is no penalty to communicating with us mentors: on the contrary, good communication is one of the key aspects of a good Google Summer of Code.**

### Easy

- Install **hyperSpec**, **covr** and **lintr** from CRAN and **[hyperSpec.tidyverse](https://github.com/cbeleites/hyperSpec.tidyverse)** from github.  

### Medium

- Fork **hyperSpec** from github, use **lintr** to standardize code formatting, and submit a pull request with the improved code.

### Hard

- **[hyperSpec.tidyverse](https://github.com/cbeleites/hyperSpec.tidyverse)** has some issues marked as good first issue. Note in the issue thread that you'll tackle this, fork the repo and write code, documentation, unit test and a brief explanation how to use this in the vignette and submit a pull request. 

- Fork **hyperSpec** from github, use **covr** to find some function that does not yet have unit tests and write a unit test for one of these functions. Both **hyperSpec** and **hyperSpec.tidyverse** have their unittests in the `.R` files after the respective function definition, using a custom function `test<-` to attach them to the function in question. Unit tests for file import functions count as very hard, see below - but for other functions the testing can be done without the need to set up `make` etc.

### Very hard

- Set up a github repo and a package skeleton and copy a hyperspec `qplot` function into the new package. Write one unit test.
- Set up a github repo and a package skeleton and copy file import code, test files and if available also unit test code for one particular file format into the new package. Write one (additional) unit test.

## Solutions of tests

Students, please post a link to your test results here.
- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.
### 1. Massina Eloundou, [Github profile](https://github.com/mtek-zeus/gsoc2020), [Solution](https://github.com/mtek-zeus/gsoc2020)
### 2. Vishesh Tripathi,[Github Profile](https://github.com/12VISHESH), [Solution](https://github.com/12VISHESH/hperSpec_task)
### 3. ERICK ODUNIYI, [GITHUB PROFILE](https://github.com/eoduniyi), [SOLUTION](https://github.com/eoduniyi/hyperSpec.gsoc2020)