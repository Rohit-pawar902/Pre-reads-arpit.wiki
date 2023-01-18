### Definition :
Rate limiting is a defensive technique that limits the number of requests that can reach your API in order to protect it from unintended or malicious overuse. Without rate limiting, you risk resource starvation from load-based denial of service attacks, security failures and increased operational costs. 

Rate limiting protects your APIs from unintended or malicious overuse by limiting the number of requests that can reach your API in a given period of time. Without rate limiting, any user can bombard your server with requests leading to spikes that starve other users.

### Problem : 

Intentional DoS-attacks and web-scraping cause the Api/Server to overwhelm ,and It doesn't matter how much scaled and available your API/Server It will let you in degraded state ,so that problem lead to Rate limiting over requests .  

### Origin : 

### Introduction :
** Types **
* Leaky bucket.
* Token bucket.
* Fixed window counter.
* Sliding Window

### Features and Properties : 

*  PREVENTING RESOURCE STARVATION : 
*  SECURITY : 
*  PREVENTING OPERATIONAL COSTS : large users requests no limit then we have to scale for processing all requests.

### Constraints and Limitations :
* User - dissatisfaction

### Outcome : 
* unwanted load-reduces
* Speed/consistency maintained
* Dos(Distributed denial of system)/web-scraping problem resolved

### References : 
* https://blog.logrocket.com/rate-limiting-node-js/
* https://builtin.com/software-engineering-perspectives/rate-limiter
