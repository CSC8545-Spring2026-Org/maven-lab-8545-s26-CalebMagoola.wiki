# Advanced Maven Lab

## Part 1
* In what section is Checkstyle configured?: Checkstyle is configured in the properties section of the pom
* Where is the configuration file located?: src/main/resources
* checkstyle:checkstyle ran and produced an audit with 3 warnings
* checkstyle:check ran and did the samething as above with 3 warnings, but then took it a step further and reported 3 checkstyle violations (2 empty blocks and 1 empty statement). When I ran this with checkstyle.failOnViolation = false, it gave an additional warning but still passed the build. However, with that condition set to true, it failed the build and explained that I had those 3 violations.

## Part 2
* In the reporting section at the bottom of the pom you can find the customized outputs. There were 4 plugins there.
* 

## Part 3
* 