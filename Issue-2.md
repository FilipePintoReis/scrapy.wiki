# [Development Dockerfile and Setup Documentation (#5138)](https://github.com/scrapy/scrapy/issues/5138)

## Issue Description & Requirements 

**Requirement**  
There's a file that allows a contributor to run scrapy in a dockerized environment.

**Issue**  
`As a contributor to Scrapy, I'd like to have a dockerized environment to make changes to Scrapy without needing to set up what I need locally. Besides that, I'd also like to have detailed information on how to install all dependencies that Scrapy requires, in case I want to develop locally.`  

`I started trying to contribute to Scrapy, but I didn't find any tutorial or explanation on how to make changes to the source code and testing them afterward. I expect this issue results in a docker file and a documentation page to help new wanna-be contributors to start their journey.`

## Changes to the source code files

To fix this problem we added:
* Dockerfile

The docker file is based on an ubuntu image, where we installed Anaconda, followed by each one of the dependencies needed to run the code.  
Finally, the docker file copies scrapy's source code to the container.

Snippet of Dockerfile:

![Dockerfile](https://github.com/FilipePintoReis/ces-feup/blob/master/img/dockerfile.PNG)


## Design of the fix
The initial PR included not only the Docker file but also:
* A mock project generated running the command "scrapy startproject \<name of the project\>".
* A file that calls scrapy's cmdline to run the command "scrapy crawl \<name of the spider\>".  
After discussing with one of the maintainers in the [pull request](https://github.com/scrapy/scrapy/pull/5139), we agreed that it didn't make sense to add a scrapy project to the repository just for the sake of showing the docker file worked, and we reduced the changes to just the docker file.
Although we found the missing dependencies by running the scrapy crawl command and fixing each subsequent error, we learned by transversing the repository that we could have checked all the dependencies inside the repository's _Insights_ > _Dependency Graph_. Moreover, while discussing with one of the maintainers we learned a cleaner and faster way to install all the dependencies would be to just run `pip install <path to scrapy>`, as scrapy already contains a setup.py file.

## Aftermath
The main argument for the development of this feature was that it's complicated to install Scrapy on Windows because it requires Anaconda for package management, but recently a new way to install this library using pip has been developed and this issue has been closed.
 