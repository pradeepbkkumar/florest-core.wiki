Collections Package in Florest provides the implementation of the most commonly used data structures that's missing in go. 

Collections are either ordered or unordered. All ordered collections provide stateful iterators, they are iterable.  Similarly, collections are either sorted or unsorted. All sorted collections are comparable. A valid comparator must be provided to sorted collections, when initializing. Iterators and comparators are described in detail below. 

All Collections implements the `Collection` interface with the below methods

```go
type Collection interface {
    IsEmpty() bool
    Size() int
    Clear()
    Values() []interface{}
    Contains(keys ...interface{}) bool
}
```

Collection                | 	Ordered | 	Sorted | 	Thread Safe | 	Implementation
------------------------- | ------- | ------ | ----------- | ---------------------------------------------------
Arraylist	                 | Yes     | 	No     | 	No          | 	Available in golang. Use go's slice.
Double Linked List        | 	Yes	     | No     | 	No	          | Available in golang. Refer - https://golang.org/pkg/container/list/
Circular Linked List	      | Yes	     | No     | 	No          | 	Available in golang. Refer - https://golang.org/pkg/container/ring/
HashSet	                   | No	      | No     | 	No          | 	Implemented in florest. Internally uses golang's map
LinkedHashSet	             | Yes	     | No     | 	No          | 	Implemented in florest using linked list and hash set
TreeSet	                   | Yes	     | Yes    | 	No	          | Implemented in florest using Red Black Tree data structure
HashMap	                   | No	      | No     | 	No          | 	Implemented in florest. Internally uses golang's map
ConcurrentHashMap         | 	No      | 	No     | 	Yes         | 	Implemented in florest. Internally uses golang's map and RWMutex
LinkedHashMap	             | Yes	     | No	     | No          | 	Implemented in florest using linked list and hash map
TreeMap	                   | Yes	     | Yes    | 	No          | 	Implemented in florest using Red Black Tree data structure
FIFO Queue (Non-Blocking)	 | Yes     | 	No     | 	Yes         | 	Available in golang. Use go's buffered and non-blocking channel
Priority Queue	            | Yes     | 	Yes    | 	Yes         | 	Available in golang. Refer - https://golang.org/pkg/container/heap/
Linked Blocking Queue     | 	Yes	     | No     | 	Yes         | 	Available in golang. Use go's buffered channel
Stack                     | 	Yes	     | No	     | No	          | Implemented in florest using linked list


### Lists and Queues
Lists and Queues are already implemented in `go`. Refer the above table for it's equivalent implementation in `go`

### Maps

All Maps implements the `Map` interface with the below methods

```go
type Map interface {
      	   Collection
    Put(key interface{}, value interface{})
    Get(key interface{}) (value interface{}, found bool)
    Remove(key interface{})
    Keys() []interface{}
}
```

#### HashMap

Hashmap implements a structure that can map keys to values. Internally uses go's map. Elements are unordered and the structure is not thread safe. Refer https://en.wikipedia.org/wiki/Hash_table

##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/maps/hashmap"
map := hashmap.New()
```
##### Then call the methods defined in `Map` interface. 

```go
map.Put("SomeKey", "SomeValue")
map.Get("SomeKey")
map.Clear()
map.IsEmpty()
```
##### Examples
Refer [hashmap testcases](../blob/master/src/common/collections/maps/hashmap/hashmap_test.go) for it's usage and examples

#### LinkedHashMap

Hash table and linked list implementation of the Map interface, with predictable iteration order. This implementation differs from HashMap in that it maintains a doubly-linked list running through all of its entries. This linked list defines the iteration ordering, which is normally the order in which keys were inserted into the map (insertion-order).

Note that insertion order is not affected if a key is re-inserted into the map and it's not thread safe.

##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/maps/linkedhashmap"
map := linkedhashmap.New()
```
##### Then call the methods defined in `Map` interface. 

```go
map.Put("SomeKey", "SomeValue")
map.Get("SomeKey")
map.Clear()
map.IsEmpty()
```
##### LinkedHashMap is iterable. To iterate over all the entries of the map,

```go
iterator := map.Iterator()
for iterator.HasNext() {
   entry := iterator.Next()
   key := entry.GetKey()
   value := entry.GetValue()
}
```
##### Examples
Refer [linked hashmap testcases](../blob/master/src/common/collections/maps/linkedhashmap/linkedhashmap_test.go) for it's usage and examples

#### TreeMap
TreeMap is a Red-Black tree based NavigableMap implementation. It is sorted according to the natural ordering of its keys, or by a Comparator provided at the map creation time. It is not thread safe.

TreeMap implements SortedMap with the below methods

```go
type SortedMap interface {
	// First returns the first(min) entry in the map
	First() *collections.Entry
	// Last returns the last(max) entry in the map
	Last() *collections.Entry
	// extends Map, Iterable and Comparable interfaces
	maps.Map
	collections.Iterable
	collections.Comparable
}
```

##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/maps/sortedmap/treemap"
map := linkedhashmap.New()
```
##### Then call the methods defined in `Map` interface. 

```go
map.Put("SomeKey", "SomeValue")
map.Get("SomeKey")
map.Clear()
map.IsEmpty()
```
##### LinkedHashMap is iterable. To iterate over all the entries of the map,

```go
iterator := map.Iterator()
for iterator.HasNext() {
   entry := iterator.Next()
   key := entry.GetKey()
   value := entry.GetValue()
}
```
##### Examples
Refer [linked hashmap testcases](../blob/master/src/common/collections/maps/linkedhashmap/linkedhashmap_test.go) for it's usage and examples



