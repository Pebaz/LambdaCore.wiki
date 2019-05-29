### Description

Compares two values and returns a Boolean value with the result (True or False).

### Usage

```clojure
(!= 1 1)  :: False
(!= 2 1)  :: True
(!= "a" "b")  :: True
(!= 'a 'a)  :: False
(!= [4] [4])  :: False
```