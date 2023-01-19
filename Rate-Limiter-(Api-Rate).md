### Definition :
Rate limiting would save us from reaching an degraded state by restricting requests and preventing DDos, high cost problem , security outburst.
 
Rate limiting is a defensive technique that limits the number of requests that can reach your API in order to protect it from unintended or malicious overuse. Without rate limiting, you risk resource starvation from load-based denial of service attacks, security failures and increased operational costs. 

Rate limiting protects your APIs from unintended or malicious overuse by limiting the number of requests that can reach your API in a given period of time. Without rate limiting, any user can bombard your server with requests leading to spikes that starve other users.

### Problem : 

Intentional DoS-attacks and web-scraping cause the Api/Server to overwhelm ,and It doesn't matter how much scaled and available your API/Server It will let you in degraded state ,so that problem lead to Rate limiting over requests .  

### Origin : 

The Word Rate Limiting come from Chemical-kinetics in which they are  interested in knowing the rate at which it generate product  and co-coordinating with chemical product to slow down its rate of generation(rate limiting) and 

And this concepts is already there in CN the form of Rate-limiting in routing-packet-level.

Nimble introduces 

Computer network packet overload on a server it limit by rate limiting
IP specific packet blocking on routing packets

Tcp level queues 

after that CN it comes on API level ,Public exposing of Api is the reason behind the thinking of Rate Limiter in API.

And then this term introduced in Api by facing problem of overload of user-request and called in Api rate limiting


### Introduction :
** Types **
* Leaky bucket : Leaky bucket is a simple, intuitive algorithm. It creates a queue with a finite capacity. All requests in a given time frame beyond the capacity of the queue are spilled off.

The advantage of this algorithm is that it smooths out bursts of requests and processes them at a constant rate. It’s also easy to implement on a load-balance and is memory efficient for each user. A constant, near-uniform flow is applied to the server irrespective of the number of requests.

The downside of this algorithm is that a burst of requests can fill up the bucket leading to the **starvation** of new requests. 
It also provides no guarantee that requests get completed in a given amount of time.

* Token bucket :

* user specific token 
* limit is not on bucket level its on the no of request from same user level

The token bucket algorithm is similar to leaky bucket, but instead, we assign tokens on a user level. For a given time duration d, the number of request r packets that a user can receive is defined. Every time a new request arrives at a server, there are two operations that happen:
Fetch token
Update token

Fetch token : The current number of tokens for that user is fetched. If it is greater than the limit defined, then the request is dropped.
Update token : If the fetched token is less than the limit for the time duration d, then the request is accepted and the token is appended.
This algorithm is memory efficient because we are saving less data per user for our application. The problem is that it can cause race conditions in a distributed environment. This happens when there are two requests from two different application servers trying to fetch the token at the same time. 

* Fixed window counter :
Fixed-window rate limiting algorithms are used to restrict the number of requests allowed during a specific timeframe, also known as a "window." For example, a server might implement an algorithm that allows up to 300 API requests per minute. This means that the server will not serve more than 300 requests between 8:00 and 8:01, and the window will reset at 8:01, allowing another 300 requests until 8:02.

Fixed window is one of the most basic rate limiting mechanisms. We keep a counter for a given duration of time and continue incrementing it for every request we get. Once the limit is reached, we drop all further requests until the time duration is reset.

The advantage is that it ensures that the most recent requests are served without being starved by old requests. However, a single burst of traffic right at the edge of the limit might hoard all the available slots for both the current and next time slot. Consumers might bombard the server at the edge in an attempt to maximize the number of requests served.
 
* Sliding Window :
Fixed Window + user Specific counter

this is similar to the sliding log algorithm, but it’s more memory efficient. It combines the fixed window algorithm’s low processing cost and the sliding log’s improved boundary conditions.

With this algorithm, we keep a list/table of time sorted entries, each being a hybrid and containing the timestamp and the number of requests at that point. We keep a sliding window of our time duration and only service requests in our window for the given rate. If the sum of counters is more than the given rate of the limiter, then we take only the first sum of entries equal to the rate limit.

The sliding window approach is the best because it gives you the flexibility to scale rate limiting while still maintaining good performance. The rate windows are an intuitive way to present rate limit data to API consumers. It also avoids the starvation problem of the leaky bucket and the bursting problems of fixed window implementations.

### Features and Properties : 

*  PREVENTING RESOURCE STARVATION : avoid [resource starvation](https://csrc.nist.gov/glossary/term/resource_starvation) and improve the availability of API-based services ,Dos,no biased nature. 
*  SECURITY : security intensive functionalities like login, promo codes, etc. 
*  PREVENTING OPERATIONAL COSTS : large users requests no limit then we have to scale for processing all requests.

### Constraints and Limitations :
* User - dissatisfaction
* additional decision making 

### Outcome : 
* unwanted load-reduces
* Speed/consistency maintained
* Dos(Distributed denial of system)/web-scraping problem resolved

### References : 
* https://blog.logrocket.com/rate-limiting-node-js/
* https://builtin.com/software-engineering-perspectives/rate-limiter
* https://www.enjoyalgorithms.com/blog/throttling-and-rate-limiting
* https://www.cs.utah.edu/~brent/docs/nimble.sosr21.pdf
