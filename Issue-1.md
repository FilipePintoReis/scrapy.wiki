# [DNS Resolver should have an expire time for cache (#5125)](https://github.com/scrapy/scrapy/issues/5125)

## Issue Description & Requirements 
- DNS cache should have expire time. 

Problem: 
A Scrapy user was using K8S to deploy to post some data to an API concurrently.  
Scrapy's resolver only uses OrderedDict to store the DNS cache with size but without expiration time.  
Since the IP address of the API is dynamic, Scrapy would try to reconnect to the old IP to perform a request and fail miserably with a Connection refused exception.


## Changes to the source code files

## Design of the fix 