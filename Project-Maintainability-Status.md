# Project Maintainability Status
This page evaluates the maintainability status of [Scrapy](https://github.com/scrapy/scrapy).  
We chose 3 categories related to maintainability and scored each from 1 to 5.

## Documentation Source-code 5/5✰
Scrapy contains extensive [online documentation](https://docs.scrapy.org/en/latest/) that covers the topics ranging from first steps, such as installation and basic examples, to solving very specific problems, like memory leaks. Besides this, it also has a section dedicated to extending scrapy where the whole system architecture is explained and a whole page related to contributing. These, and more, are all explained for each major release of Scrapy.


## Source-code 4/5✰

We ranked the source code's maintainability using 4 factors from IEEE 1219-1998, Standard for Software Maintenance, namely completeness, comprehensibility, consistency, and safety. 

### Completeness
Although new epics are being developed, such as HTTP/2 support, the main functionalities are complete and the code is deployed.

### Comprehensibility
The maintainers of scrapy are skillful python programmers, so they seem to do some unintuitive things sometimes, an example of this was a bit of code that went like this:  

_a = randint(0,10)_  
_if a:_  
_#......Do Action_

This won't make any sense to you unless you know that python casts numbers different from 0 to True and equal to 0 to False, while in other programming languages this sort of cast is only possible between 0 and 1. Besides that, quite a few external libraries are used, alongside advanced python concepts. All of this takes a toll on the comprehensibility of the code (at least for non-experts in python).  

### Consistency 
This project uses a linter (pylint) to maintain style consistency across the project.  
In addition, PEP8 and PEP257 code practices are adopted.  
As seen in the documentation:  
  
_A universal convention supplies all of maintainability, clarity, consistency, and a foundation for good programming habits too.  
What it doesn't do is insist that you follow it against your will. That's Python!_  
—Tim Peters on comp.lang.python, 2001-06-16
  
### Safety
This project runs a series of [workflows](https://github.com/scrapy/scrapy/tree/master/.github/workflows) which makes certain tests run and ensures that no catastrophe happens.

## Community support 4/5✰
There's an active set of maintainers from [Zyte](https://www.zyte.com/) as well as several users who submit and work on issues. 
From our experience, most users reply with a couple of days delay, and the maintainers helped us out with some beginner questions.
Our only complaint is a lack of empathy from non-maintainer users towards beginners who wish to contribute but don't know all the good practices.
