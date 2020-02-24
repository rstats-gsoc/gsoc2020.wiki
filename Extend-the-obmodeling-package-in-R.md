## Background

From the `obmodeling` R package README on GitHub: "The obmodeling package is designed to allow for modeling of order book features and dynamics based on L1 and L2 data. It includes analytical methods and graphics drawn from the microstructure literature and aims to be useful both for professional and academic researchers." Extending the package whose last commit was 3 years ago would add value to the industry of practitioners whose business is based on interacting with financial market order books.

## Related work

There are 2 related packages, namely `orderbook` and `obAnalytics`. TODO: add some information about how obmodeling is necessary in addition to or in place of these packages.

## Details of your coding project

Jeff spoke about the package at the R in Finance conference of 2017, presentation here - http://past.rinfinance.com/agenda/2017/talk/JeffreyMazar.html

The type of information the obmodeling project was created to analyze is as follows:

* Depth of the market at a given time
* Volume
* Price movement through the day
* Weighted Midpoint (Cartea 2015)
* Market spread (Jong 2009, 91–96)
* Measures of liquidity (Cartea 2015)
* Measures of volatility (Jong 2009, 92; Cartea 2015)
* PIT/VPIT (O. Easley D. 1996; L. de P. Easley D. 2012)
* Price pressure (Hendershot 2014; Cont 2014)
* Trade imbalance (Cont 2014)

Modeling these features is necessary for further downstream modeling and research, including methods as applied by the IEX to devise and maintain their [Crumbling Quote Signal](https://iextrading.com/docs/The%20Evolution%20of%20the%20Crumbling%20Quote%20Signal.pdf) or this paper which [analyzes the effects of dark trading regulations on the liquidity of the options market in Canada](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3517226). A particularly insightful method was decomposing the effective spread into a realized spread and price impact component.

In summary, the student will be expected to extend any missing functionality in the obmodeling package as relates to the documented intentions of the project (more docs, testing, any missing functionality in the existong functions?), and potentially replicate and generalize some of the methods included in the linked papers above. Any work that the student does will include documentation and testing.

**TODO: document more ideas and tasks.**

## Expected impact

Enabling users to model limit order books in a convenient environment such as R will allow market practitioners from trading desks to regulators and vendors to add value to their businesses by uncovering more insights and feeding that info back into their product strategies, product roadmaps and policy decisions.

## Mentors

Students, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Jasen Mackie (jaymon0703@gmail.com) is a contributor to the blotter package and currently product owner for a team writing execution algorithms for the investment industry. Prior experience includes investment banking and trading arbitrage strategies on a proprietary trading desk.
- Brian Peterson (brian@braverock.com), author of numerous papers and R/Finance packages (including blotter), quantitative developer and strategist, program committee member of the global R/Finance conference and peer reviewer for several book publishers and journals in finance and technology, and co-org-administrator for R's participation in Google Summer of Code.

## Tests

Students, please do one or more of the following tests before
contacting the mentors above.

"basic": clone the `obmodeling` repository and install the `obmodeling` package and its dependencies locally

"intermediate": propose a patch via a pull request for any open issue on the `obmodeling` package, or for a new feature you think would be useful to have in `obmodeling`.

"expert": implement one of the models described in the scope of the GSoC project idea here. Most of these models are expected to take a few hours each to code the function, so a prototype should be achievable.

_For the intermediate or expert tests, please disclose which issue/feature/model you are working on, for transparency and to avoid conflicting pull requests_

## Solutions of tests

Students, please post a link to your test results here.
- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.