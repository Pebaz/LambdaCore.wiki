### Description

Index any collection using a value. These collections can be indexed by other values:

* Array
* Dict
* String

```clojure
(set 'arr [1 2 3])
(print (get arr -5))  :: 2 

(get (dict 'name "Pebaz") 'name)  :: "Pebaz"
(get "Hi" 0)  :: "H"
```