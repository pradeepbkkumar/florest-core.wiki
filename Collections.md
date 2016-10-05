Collections Package in Florest provides the implementation of the most commonly used data structures that's missing in go. 

Collections are either ordered or unordered. All ordered collections provide stateful iterators, they are iterable.  Similarly, collections are either sorted or unsorted. All sorted collections are comparable. A valid comparator must be provided to sorted collections, when initializing. 

Collection                | 	Ordered | 	Sorted | 	Thread Safe | 	Implementation
------------------------- | ------- | ------ | ----------- | ------------------------------------------------
Arraylist	                 | Yes     | 	No     | 	No          | 	Implemented in golang. Use go's slice.
Double Linked List        | 	Yes	     | No     | 	No	          | Implemented in golang. Refer - https://golang.org/pkg/container/list/
