Collections Package in Florest provides the implementation of the most commonly used data structures that's missing in go. 

Collections are either ordered or unordered. All ordered collections provide stateful iterators, they are [iterable](#iterable).  Similarly, collections are either sorted or unsorted. All sorted collections are [comparable](#comparable). A valid comparator must be provided to sorted collections, when initializing. [Iterators](#iterator) and [comparators](#comparators) are described in detail below. 

All Collections implements the `Collection` interface with the below methods

```go
// Collection is base interface that all data structures implement.
type Collection interface {
	// IsEmpty returns true if the collection does not contain any elements
	IsEmpty() bool
	// Size returns number of elements in the collection.
	Size() int
	// Clear removes all elements from the collection.
	Clear()
	// Values returns all values either in
	// random order or
	// insertion order if the collection is iterable or
	// Sorted order if the collection is comparable
	Values() []interface{}
	// Returns true if the given keys are found in the collection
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
// Map interface that all maps implement
type Map interface {
	// Put inserts an element into the map.
	Put(key interface{}, value interface{})
	// Get searches the element in the map by key and returns its value or nil if key doesn't exists.
	// Second return parameter is true if key was found, otherwise false.
	Get(key interface{}) (value interface{}, found bool)
	// Remove removes the element from the map by key.
	Remove(key interface{})
	// Keys returns all keys of the map
	// random order or
	// insertion order if the map is iterable or
	// Sorted order if the map is comparable
	Keys() []interface{}

	// extends Collection interface
	collections.Collection
}
```

#### HashMap

Hashmap implements a structure that can map keys to values. Internally uses go's map. Elements are unordered and the structure is not thread safe. Refer [Hashtable](https://en.wikipedia.org/wiki/Hash_table)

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
##### LinkedHashMap is [iterable](#iterable). To iterate over all the entries of the map,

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
TreeMap is a Red-Black tree based NavigableMap implementation. It is sorted according to the natural ordering of its keys, or by a [Comparator](#comparators) provided at the map creation time. It is not thread safe.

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
import (
   "github.com/jabong/florest-core/src/common/collections/maps/sortedmap/treemap"
   "github.com/jabong/florest-core/src/common/collections/utils"
)
// Let's say, the elements inserted into this map is `String`, then we should use `StringComparator`
// Please refer [Comparator](#comparators) section for more details.
map := treemap.New(utils.GetStringComparator())
```
##### Then call the methods defined in `Map` interface. 

```go
map.Put("SomeKey", "SomeValue")
map.Get("SomeKey")
map.Clear()
map.IsEmpty()
map.First()
map.Last()
```
##### TreeMap is ordered and sorted. Below code iterates over all entries in map `in-order`

```go
iterator := map.Iterator()
for iterator.HasNext() {
   entry := iterator.Next()
   key := entry.GetKey()
   value := entry.GetValue()
}
```
##### Examples
Refer [treemap testcases](../blob/master/src/common/collections/maps/sortedmap/treemap/treemap_test.go) for it's usage and examples

#### ConcurrentHashMap

ConcurrentHashMap implements a structure that can map keys to values, supporting concurrent access to all keys. It holds the elements in go's native map and uses `sync.RWMutex` to guard concurrent access to them. Elements are not ordered and not sorted.

ConcurrentHashMap implements ConcurrentMap interface with the below methods

```go
type ConcurrentMap interface {
	// PutIfAbsent inserts an entry into the map, if the key doesn't exists
	PutIfAbsent(key interface{}, value interface{})

	// extends Map Interface
	maps.Map
}
```
##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/maps/concurrentmap/concurrenthashmap"
map := concurrenthashmap.New()
```
##### Then call the methods defined in `Map` interface. 

```go
map.Put("SomeKey", "SomeValue")
map.PutIfAbsent("SK", "SV")
map.Get("SomeKey")
map.Clear()
map.IsEmpty()
```
##### Examples
Refer [concurrent hashmap testcases](../blob/master/src/common/collections/maps/concurrentmap/concurrenthashmap/concurrenthashmap_test.go) for it's usage and examples

### Sets

Set is a collection of distinct objects. All Sets implements the `Set` interface with the below methods

```go
type Set interface {
	// Add adds one or more items to the set.
	Add(items ...interface{})
	// Remove removes one or more items from the set.
	Remove(items ...interface{})

	// extends Collection interface
	collections.Collection
}
```

#### HashSet

HashSet internally uses go's `map` <element, emptyStruct{}>

##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/sets/hashset"
set := hashset.New()
```
##### Then call the methods defined in `Set` interface. 

```go
set.Add("Element1", "Element2")
set.Remove("Element1")
set.Clear()
set.IsEmpty()
```
##### Examples
Refer [hashset testcases](../blob/master/src/common/collections/sets/hashset/hashset_test.go) for it's usage and examples

#### LinkedHashSet

Hash table and linked list implementation of the Set interface, with predictable iteration order. This implementation differs from HashSet in that it maintains a doubly-linked list running through all of its entries. This linked list defines the iteration ordering, which is the order in which elements were inserted into the set (insertion-order).

Note that insertion order is not affected if an element is re-inserted into the set and it's not thread safe.

##### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/sets/linkedhashset"
set := linkedhashset.New()
```
##### Then call the methods defined in `Set` interface. 

```go
set.Add("Element1", "Element2")
set.Remove("Element1")
set.Clear()
set.IsEmpty()
```
##### LinkedHashSet is [iterable](#iterable). To iterate over all the elements of the set,

```go
iterator := set.Iterator()
for iterator.HasNext() {
   entry := iterator.Next()
   index := entry.GetKey()
   element := entry.GetValue()
}
```
##### Examples
Refer [linkedhashset testcases](../blob/master/src/common/collections/sets/linkedhashset/linkedhashset_test.go) for it's usage and examples

#### TreeSet

TreeSet is a NavigableSet implementation based on a [TreeMap](#treemap). The elements are ordered using their natural ordering, or by a Comparator provided at the treeset creation time. It's not thread safe.

TreeSet implements SortedSet with the below methods

```go
type SortedSet interface {
	// First returns the first(min) entry in the set
	First() interface{}
	// Last returns the last(max) element in the set
	Last() interface{}
	// extends Set, Iterable and Comparable interfaces
	sets.Set
	collections.Iterable
	collections.Comparable
}
```
##### To create a new instance

```go
import (
   "github.com/jabong/florest-core/src/common/collections/sets/sortedset/treeset"
   "github.com/jabong/florest-core/src/common/collections/utils"
)
// Let's say, the elements inserted into this set is `String`, then we should use `StringComparator`
// Please refer [Comparator](#compaarators) section for more details.
set := treeset.New(utils.GetStringComparator())
```
##### Then call the methods defined in `Set` interface. 

```go
set.Add("Element1", "Element2")
set.Remove("Element1")
set.Clear()
set.IsEmpty()
set.First()
set.Last()
```
##### TreeSet is ordered and sorted. Below code iterates over all entries in set `in-order`

```go
iterator := set.Iterator()
for iterator.HasNext() {
   entry := iterator.Next()
   index := entry.GetKey()
   element := entry.GetValue()
}
```
##### Examples
Refer [treeset testcases](../blob/master/src/common/collections/sets/sortedset/treeset/treeset_test.go) for it's usage and examples

### Comparators

Comparator is used for comparing the elements of the collection. All sorted collections (TreeMap, TreeSet, etc.,) should have a comparator, that implements `Comparator` interface with the below methods. This comparator is necessary during the initalization of the sorted collection.

```go
type Comparator interface {
	// Compare compares the elements and returns
	// 0 if they are equal
	// -1 if a < b
	// 1 if a > b
	Compare(a, b interface{}) int
}
```

Comparators for all built-in types are included in [collections/utils](../blob/master/src/common/collections/utils/comparator_utils.go) package.

####  User-defined Comparator

User-defined comparators can be built using the built-in type comparators. For Eg, consider a struct

```go
type item struct {
    Name string
}
```

Now, to create a treeset/treemap of items sorted using item name, we need to create a ItemNameComparator implementing the above `Comparator` interface like below.

```go
type ItemNameComparator struct {
    func (comparator *ItemNameComparator) Compare(a, b interface{}) int {
        aItem := a.(Item)
        bItem := b.(Item)
        return utils.GetStringComparator().Compare(aItem.Name, bItem.Name)
    } 
}
```

Now, treeset/treemap can be initialized with the ItemNameComparator as follows.

```go
import "github.com/jabong/florest-core/src/common/collections/sets/sortedset/treeset"
treeset.New(&ItemNameComparator{})
```

### Comparable
Defines the elements in the collection are comparable. To be implemented by all sortable collections.

```go
type Comparable interface {
	// GetComparator returns the comparator associated with the collection
	GetComparator() *Comparator
}
```
As you would have noticed, both [SortedMap](#treemap) and [SortedSet](#treeset) interfaces extends `Comparable` interface

### Iterable
Defines the elements in the collection are iterable. To be implemented by all ordered collections.

```go
type Iterable interface {
	// GetIterator returns the stateful iterator defined for the collection
	Iterator() *Iterator
}
```
As you would have noticed, [LinkedHashSet](#linkedhashset), [LinkedHashMap](#linkedhashmap), [TreeMap](#treemap) and [TreeSet](#treeset) implements `Iterable` interface

### Iterator
Iterator is stateful iterator for ordered collections.

```go
type Iterator interface {
	// HasNext method moves the iterator to the next element and returns true if there was a next
	// element in the collection.
	//
	// If HasNext() returns true, then next element's entry can be retrieved by Next().
	//
	// If Next() was called for the first time, then it will point the iterator to the first
	// element if it exists.
	//
	// Modifies the state of the iterator.
	HasNext() bool

	// Next method returns the next element entry if it exists
	Next() *Entry

	// Reset method resets the iterator to its initial state. Call Next() to fetch the first
	// element if any.
	Reset()
}
```
### Stack
Stack package provides the implementation of [stack data structure](https://en.wikipedia.org/wiki/Stack_(abstract_data_type))

It implements [collection](#collection) interface and has the following methods

```go
Push(v interface{})
Pop() (v interface{})
Clone() (r *Stack)
```
#### To create a new instance

```go
import "github.com/jabong/florest-core/src/common/collections/stack"
stck := &stack.Stack{}
```
#### Then call the methods defined in `Stack` interface. 

```go
stck.Push("SomeKey")
stck.Pop()
stck.Clone()
stck.Clear()
stck.IsEmpty()
```
##### Examples
Refer [stack testcases](../blob/master/src/common/collections/stack/stack_test.go) for it's usage and examples