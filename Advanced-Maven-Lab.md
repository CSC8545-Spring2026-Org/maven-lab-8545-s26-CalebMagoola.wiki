# Advanced Maven Lab

## Part 1
* In what section is Checkstyle configured?: Checkstyle is configured in the properties section of the pom
* Where is the configuration file located?: src/main/resources
* checkstyle:checkstyle ran and produced an audit with 3 warnings
* checkstyle:check ran and did the samething as above with 3 warnings, but then took it a step further and reported 3 checkstyle violations (2 empty blocks and 1 empty statement). When I ran this with checkstyle.failOnViolation = false, it gave an additional warning but still passed the build. However, with that condition set to true, it failed the build and explained that I had those 3 violations.

## Part 2
* In the reporting section at the bottom of the pom you can find the customized outputs. There were 4 plugins there.
* After running site:site and opening index.html, I could see a maven snapshot site with documentation about it such as a dependencies section, about, plugins, and a summary. There is also a maven coordinates page and a plugin management page which I'm not sure what either do. If i had to guess the coordinates is almost like a reference to external resources, and the plugin management I suppose helps you manage/track the versions of plugins.
* The project reports section has 4 tabs: checkstyle, surefire, source xref, and test source xref. The source xref and test source xref reports actually open 2 webpages that let you see the code for the app and the tests. The checkstyle and surefire reports are more standardize reports, showing a count of files, warnings, errors, and broken rules in the checkstyle, and more test specific metrics like the package list or list of test cases in the surfire report. 

## Part 3
* Clean = Build Success
* Compile = Build Success
* Package = Build Success but I'm starting to see a whole host of warnings
* Verify = Build Success and seemed almost faster than the package step somehow (I probably should have been tracking times)
* Install = Build Success in 16.428 seconds

## What I learned
* I learned about how to incorporate clean code practices such as checkstyle into a build to verify that it is constructed in a manner that is maintainable and well written. I learned how to track issues if needed, and reference built in documentation reports to more clearly understand the nature of the project.