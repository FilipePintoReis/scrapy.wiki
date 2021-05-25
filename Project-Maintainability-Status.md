# Project Maintainability Status
This page evaluates the maintainability status of [Scrapy](https://github.com/scrapy/scrapy).  
We chose 3 categories related to maintainability and scored each from 1 to 5.

## Documentation 

## Source-code 4/5✰

We ranked the source code's maintainability using 4 factors from IEEE 1219-1998, Standard for Software Maintenance, namely completeness, comprehensibility, consistency, and safety. 
* Completeness: Although new epics are being developed, such as HTTP/2 support, the main functionalities are complete and the code is deployed.
* Comprehensibility: The maintainers of scrapy are skillful python programmers, so they seem to do some unintuitive things sometimes, an example of this was a bit of code that went like this:
```
a = randint(0,10)
if a:
    # Do Action
```
This won't make any sense to you unless you know that python casts numbers different from 0 to True and equal to 0 to False, while in other programming languages this sort of cast is only possible between 0 and 1. Besides that, quite a few external libraries are used, alongside advanced python concepts. All of this takes a toll on the comprehensibility of the code (at least for non-experts in python).
* Consistency: This project uses a linter (pylint) to maintain style consistency across the project. In addition, PEP8 code practices are adopted.
* Safety: This project runs a series of [workflows](https://github.com/scrapy/scrapy/tree/master/.github/workflows) which makes certain tests run and ensures that no catastrophe happens.

## Community support



To be deleted
```
Provide a brief insight into your assessment of the "maintainability" status (cost/effort to add/fix features/faults) of the project, based on your experience while tackling the issues. You can use a 6-scaled rating (A to F) or a Likert-scale (1 to 5) to score the quality level of knowledge artifacts (documentation, source-code, community support, etc.), detailing and explaining why you gave it that rating and suggesting concrete improvements on each artifact. 

Deadline: May 31st.
```