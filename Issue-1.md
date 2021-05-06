# [DNS Resolver should have an expire time for cache (#5125)](https://github.com/scrapy/scrapy/issues/5125)

## Issue Description & Requirements 

**Requirement**  
DNS cache should have an expiration time.  

**Issue**  
A Scrapy user was using K8S to deploy to post some data to an API concurrently.  
Scrapy's resolver only uses OrderedDict to store the DNS cache with size but without expiration time.  
Since the IP address of the API is dynamic, Scrapy would try to reconnect to the old IP to perform a request and fail miserably with a Connection refused exception.


## Changes to the source code files

To fix this problem we changed 3 files:
* scrapy/resolver.py
* scrapy/utils/datatypes.py
* tests/test_utils_datatypes.py

The majority of the changes happened in scrapy/utils/datatypes.py as it contained the class to be changed, while scrapy/resolver.py was changed because it calls an instance of the changed class, and tests/test_utils_datatypes.py contains a unit test for the newly added feature.

Changes to scrapy/resolver.py:  
![[datatype](https://github.com/scrapy/scrapy/blob/master/scrapy/resolver.py)](https://github.com/FilipePintoReis/ces-feup/blob/master/img/datatypes.png)

Changes to scrapy/utils/datatypes.py: 
![](https://github.com/FilipePintoReis/ces-feup/blob/master/img/datatypes_test.png)

Changes to tests/test_utils_datatypes.py:
![](https://github.com/FilipePintoReis/ces-feup/blob/master/img/resolver.png)  

## Design of the fix
The class that implements the DNS resolver cache is called `LocalCache`.
This class extends OrderedDict, which in turn extends the normal python dictionary, dict