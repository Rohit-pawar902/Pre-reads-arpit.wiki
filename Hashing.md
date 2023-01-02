# HASH-FUNCTION

* Problem Statement
* Variety of Use Cases
* Features and Properties
* Versions and Improvements
* Constraints and Limitations
* Outcome

**Problem Statement :** 

Mapping a large size of data to some value ,and then searching on big set of data and by comparing each single data is much complexes ,so for solving this problem we intuit with a solution of Hash-function(data-compression-strategy).

**Variety of Use Cases** 
1. Compression of large size data , easy in searching.
2. Reducing the search space by mapping a related patterned data in same cluster/set.
3. Generating a value from a text or a list of numbers using a mathematical function
4. Rolling hash ,Rabin-karp .
5. consistent hashing . 
6. MD5, SHA-1, SHA-2 cryptography algorithms
7. Detection of data compromise

**Features and Properties**

* Efficiently commutable.
* Should uniformly distribute the keys (Each table position equally likely for each key)


**Versions and Improvements**
1. K mod n : simple modulo on k under n ,n is the size of hash-table 
2. Squaring hash-function : h(k) = sqart(k)%n;
3. Folding hash-function : for dealing with large-size of key and map in hash-table-index example 1234567 -> 123+456 = 579 % n

**Constraints and Limitations**
* Collision
* Higher the hash-function complex technique for less collision , you would increase time-complexity.
  
**Outcome**
* Faster search.
* fast comparison because of numeric data.






