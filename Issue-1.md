# [DNS Resolver should have an expire time for cache (#5125)](https://github.com/scrapy/scrapy/issues/5125)

## Issue Description & Requirements 
- DNS should have expire time. 

Problem: 
Before implementing the user of scrapy was using K8S to deploy to post some data to a API concurrently. However, when updated the API, the pod may change to another host machine, therefore, the ip address behind the API's Domain is changed. But now Scrapy's resolver only uses OrderedDict to store the DNS cache with a size but without expire time. So after updated the API, Scrapy will get connection refused because it uses the old IP.

## Changes to the source code files

## Design of the fix 