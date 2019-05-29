### Description

Swaps a value in a collection with another value. Since [`get`](https://github.com/Pebaz/LambdaCore/wiki/Keyword:-get) always returns the value (and not a reference to) an element in a collection, it is impossible to set elements within a collection. This is where `swap` comes in handy. You can pass it a list of values that are used as sequential keys to the collections that it comes across.

### Usage

```clojure
:: Basic usage
(set 'nums [1 2 3])
(swap 'nums '[1] 72)
(print nums)  :: Prints: [1 72 3]

:: Usage of several keys to swap with an object deeply nested within a
:: collection of collections
(set 'other-nums [2 4 (dict 'six "SIX") 8])
(print other-nums)  :: Prints: [2 4 { six: "SIX" } 8]
(swap 'other-nums '[2 'six] 6)
(print other-nums)  :: Prints: [2 4 { six: 6 } 8]
```