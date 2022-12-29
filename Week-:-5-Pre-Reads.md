# **Constant Time LFU Strategy For Cache**

**Least Frequently Used (LFU)**
For each get call on the element the number of hits is updated. When a put call is made for a new element (and assuming that the max limit is reached) the element with least number of hits, the Least Frequently Used element, is evicted.

* **Problem Statement**

* **Variety of Use Cases**

* **Features and Properties**

* **Versions and Improvements**

* **Constraints and Limitations**

* **Outcome**

**Problem Statement** 

Cache Limited memory creates problem in reaching the path of efficient response time in getting of data. Mainly we use cache as temporary storage and as well for frequently need of same data , & this makes cache-storage full and now no space for new data but there is some data which can exists from long time but no one used it and also its 'TTL' not expired this leads to go for cache eviction strategy.

**Variety of Use Cases**

1) OS Process Page Replacement
2) Application with huge cache usage
3) Imagine an asset cache on a CDN  where the assets are cached based on the usage patterns. So, when users request some images for the web page they are requesting, this CDN will add it to its cache for other users to get it even faster.

**Features and Properties**
* Resolves the problem of space limitation in cache.
* the probability of cache-hit is high compare to other strategy

**&**
* insertion ,updating ,deletion
* Min-Heap 
* Hash-Table + Linked-List


**Versions and Improvements**

* Instead of using a min-heap which takes O(nlogn) , it uses a combination of [doubly-linked lists](https://en.wikipedia.org/wiki/Doubly_linked_list) and [hash table](https://en.wikipedia.org/wiki/Hash_table) to gain a running time complexity of O(1) time strategy for implementing the characteristics of LFU. 

* For getting the constant time on retrial and updating , We have to make a compromise with memory utilization(trade-off).


**Constraints and Limitations**

* Fails in some case , not 100% efficient because in some case It will flush the data which user/application wants to use .

**Outcome**

* Fast Response time

**References**

* https://arpitbhayani.me/blogs/lfu
* https://ieftimov.com/posts/when-why-least-frequently-used-cache-implementation-golang/


  

          




