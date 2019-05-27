### Description

Returns the length of any compatible LambdaCore value.

Compatible Values:
* Array: returns length of array.
* Dict: returns the number of elements in the dict.
* String: returns the number of characters in the string.
* Quote: always returns 1.

### Usage

```clojure
(len [1 2 3])
(len (dict 'name "Pebaz" 'age 24))
(len "Hello World!")
(len 'hello-there)
```