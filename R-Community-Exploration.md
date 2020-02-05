# Background

The R language boasts of a very active, diverse and large global community that is the central hub of its
ecosystem. Many aspects of the R ecosystem are continuously expanding in popularity, while some others may not be.
For example, it may be that there is a rise in the popularity of Twitter, or the RStudio Community website
for #rstats users over StackOverflow for asking and answering #rstats questions. No one knows yet. But some
data analysis has shown a continuous drop in the Page Views of #rstats questions on StackOverflow.

As more sub-communities and diverse members are added to the community, and newer tools are developed, it seems 
important to monitor several important developments around the R ecosystem in a data-driven manner.
Some of these developments are around the kind of packages that are most frequently downloaded from CRAN over the 
years. Another development is around the trending R topics of interest on Twitter for #rstats users. 
GitHub being very popular for hosting open source projects could help provide insights to what R users are more 
interested in over time.

# Related work

[R Community Explorer](https://github.com/benubah/r-community-explorer) began in 2019 as a GSoC project that focused on aggregating information regarding R User Groups, R-Ladies Chapters and R-GSoC projects and building static dashboards that
render these information via interactive visualization and data-widgets. However, R Community Explorer is still far from being a complete exploration of the R community. Many aspects of the R ecosystem like Twitter, GitHub, CRAN, GCI, R Events, etc still require data-driven exploration to give a larger picture of the growth and popularity of the R language.

# Details of your coding project

1. CRAN Exploration - Develop R scripts that extract CRAN logs and R package metadata, tidy and analyze the data, store them and produce visualizations. Track information like: total number of packages on CRAN, daily downloads, monthly downloads, yearly downloads, most depended-upon packages, top 50 downloaded packages in a time span, popular package keywords, popular package authors, most active authors (based on package update frequency), etc
Some Visualizations: Frequency of Updated R Package daily/monthly, Frequency of New R Packages daily/monthly, wordcloud of package keywords, etc

2. Twitter exploration


3. GitHub Exploration


# Expected impact

The importance of this project lies in the fact that several key players in the R ecosystem would function better
if they have insights on what R users are more interested over time as things evolve.
Players like the R Foundation, R Consortium, organizations that build their portfolio around R services could be better 
informed on key areas of most interest to R users.

Almost every user or organization interested in the R language would most likely be interested to understand the popularity of the R language over time. The same applies to R Consortium members and R Foundation sponsors. This project hopes to build the framework for monitoring the popularity of R from several views by tracking CRAN activity, global R events, R user group growth, Twitter, StackOverflow, etc


# Mentors

Ben Ubah (ubah.ben22@gmail.com) is the primary maintainer of R Community Explorer and has prior GSoC experience.

Rick Pack (rickeyhp@gmail.com) is a contributor to R Community Explorer, past mentor for this project and a data scientist at LabCorp


# Tests


# Solutions of tests

Students, please post a link to your test results here.