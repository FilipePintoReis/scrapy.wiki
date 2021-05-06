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
![scrapy/resolver.py](https://github.com/FilipePintoReis/ces-feup/blob/master/img/datatypes.png)

Changes to scrapy/utils/datatypes.py: 
![scrapy/utils/datatypes.py](https://github.com/FilipePintoReis/ces-feup/blob/master/img/datatypes_test.png)

Changes to tests/test_utils_datatypes.py:
![tests/test_utils_datatypes.pt](https://github.com/FilipePintoReis/ces-feup/blob/master/img/resolver.png)  

## Design of the fix
The pull request for the fix of this issue is still under review and it has gotten 2 reviews so far (3, if you count reviews from our team that lead to code changes) one from the issue creator, who pointed out some errors and bad python coding practices, and another from a maintainer who wants to see tests cases aside from ours. The pull request will undergo a few changes before being accepted, so a few things might become outdated, but the general fix idea is here.

The class that implements the DNS resolver cache is called `LocalCache`.  
This class extends OrderedDict, which in turn extends the normal python dictionary, `dict`.  
OrderedDicts are normal dictionaries that maintain the order of inserted entries upon being iterated over.  
In order to override the operations `dict[key] = val` and `dict[key]` this class overrides the internal methods `__setitem__` and `__getitem__`, respectively.  
Since the objective is to have values that are not used for a certain amount of time to expire, we came up with the following idea; Whenever an object is inserted into this dictionary, it saves the current timestamp. Whenever an object is accessed in the dictionary, the entry is deleted and reinserted again with the new timestamp.  
Whenever any of these two operations are performed, we iterate over the dictionary, from oldest entry to newest, and removing all expired entries until we find a valid one.  
Entry validity is checked by comparing the difference between an entry's latest access and the current time with a predefined threshold.

 